# Stellenwerk IT-Job Alert → Discord

An [n8n](https://n8n.io) automation that checks [stellenwerk.de](https://www.stellenwerk.de/duesseldorf) every morning at **09:00** for new **student IT jobs in Düsseldorf** and posts them to a Discord channel. Jobs you've already been told about are never repeated; on days with nothing new it stays silent.

No Code nodes, no LLM costs, no scraping fragility — nine built-in n8n nodes across three small, composable workflows.

```
🖥️ 3 neue(r) IT-Job(s) in Düsseldorf – stellenwerk.de

• Werkstudent Softwareentwicklung (Frontend / Full Stack) (m/w/d)
  https://www.stellenwerk.de/duesseldorf/werkstudent-softwareentwicklung-...
• Werkstudent (m/w/d) IT-Support
  https://www.stellenwerk.de/duesseldorf/werkstudent-mwd-it-support-...
• Werkstudent Cyber Security
  https://www.stellenwerk.de/duesseldorf/werkstudent-cyber-security-...
```

## How it works

```
MAIN: Stellenwerk DUS – IT Job Alert (daily 09:00, Europe/Berlin)
┌─────────────────┐   ┌─────────────────────┐   ┌───────────────┐
│ Schedule Trigger │──▶│ Execute Sub-workflow │──▶│ Filter         │
│ days, 09:00      │   │ → Fetch Jobs (sub)   │   │ "Keep IT jobs" │
└─────────────────┘   └─────────────────────┘   └──────┬────────┘
                                                        ▼
┌─────────────────────┐   ┌──────────────┐   ┌─────────────────────┐
│ Execute Sub-workflow │◀──│ Set           │◀──│ Remove Duplicates    │
│ → Notify – Discord   │   │ build message │   │ seen before ➜ drop   │
└─────────────────────┘   └──────────────┘   └─────────────────────┘

SUB 1: Stellenwerk DUS – Fetch Jobs
  Execute Workflow Trigger (passthrough)
   ─▶ HTTP Request   GET …/api/v1/jobs?filters[…portals][slug][$eq]=duesseldorf
                         &sort=releasedAt:desc&pagination[pageSize]=100
   ─▶ Split Out      field: data
   ─▶ Set            jobId, title, url, releasedAt, description (HTML stripped)

SUB 2: Notify – Discord (reusable from any workflow)
  Execute Workflow Trigger (passthrough)
   ─▶ Discord        authentication: webhook · content: {{ $json.content }}
```

| Workflow | File | Purpose |
|---|---|---|
| Stellenwerk DUS – IT Job Alert | [`workflows/stellenwerk-dus-it-job-alert.json`](workflows/stellenwerk-dus-it-job-alert.json) | Main orchestrator: schedule → fetch → filter → dedupe → message |
| Stellenwerk DUS – Fetch Jobs | [`workflows/stellenwerk-dus-fetch-jobs.json`](workflows/stellenwerk-dus-fetch-jobs.json) | Sub-workflow: queries the stellenwerk API, returns normalized job items |
| Notify – Discord | [`workflows/notify-discord.json`](workflows/notify-discord.json) | Reusable sub-workflow: posts any `{ content }` to a Discord webhook |

## Design decisions

**API instead of HTML scraping.** stellenwerk.de is a server-rendered SvelteKit app backed by a public, unauthenticated Strapi-style JSON API (`api.stellenwerk.production.uhhmg.cloud/api/v1/jobs`). Querying it directly yields structured data (id, title, slug, release date, description) and survives every frontend redesign. The city filter is a Strapi v4 deep filter: `filters[onlineAdProducts][portals][slug][$eq]=duesseldorf`.

**Title-only keyword matching, tuned on real data.** The filter was dry-run against all 113 live Düsseldorf listings before shipping. Matching against title **and** description produced 60 hits — descriptions are full of boilerplate ("EDV-Kenntnisse", "SAP von Vorteil") that has nothing to do with the actual role. Title-only matching produced 10 hits, all genuinely IT. Two regex conditions, OR-combined:

- case-sensitive acronyms: `\b(IT|EDV|KI|AI|ML|SAP|SQL|UX|UI)\b` (case-sensitive so "**IT**-Support" matches but "m**it**" doesn't)
- case-insensitive keywords: `software|informatik|entwickler|developer|programmier|devops|frontend|backend|…`

**Stateful dedupe without a database.** The *Remove Duplicates* node (operation: "Remove Items Processed in Previous Executions") remembers every `jobId` it has passed through. The dedupe key is the stable `jobId`, deliberately **not** `releasedAt` — stellenwerk bumps the release date when an ad is re-promoted, which would cause re-announcements.

**Silent when empty.** If filtering + dedupe leaves zero items, n8n simply doesn't execute the downstream nodes — no "0 new jobs" spam.

**Reusable sub-workflows.** Fetching and notifying are single-purpose workflows with passthrough triggers. `Notify – Discord` in particular can be called from any other workflow that needs to post a message.

## Setup

**Prerequisites:** n8n (2.x), a Discord server where you can create a webhook.

1. **Import** the three JSONs (*Workflows → Import from File*) in this order: `stellenwerk-dus-fetch-jobs.json`, `notify-discord.json`, `stellenwerk-dus-it-job-alert.json`.
2. **Create the Discord credential.** In Discord: *Server Settings → Integrations → Webhooks → New Webhook → Copy URL*. In n8n: create a **Discord Webhook** credential (`discordWebhookApi`, single field `webhookUri`) and attach it to the Discord node in *Notify – Discord*.
3. **Re-link the sub-workflows.** The JSONs ship with `__SUB_FETCH_ID__` / `__SUB_NOTIFY_ID__` / `__DISCORD_CRED_ID__` placeholders (workflow and credential IDs are instance-specific). Open the main workflow's two *Execute Sub-workflow* nodes and pick the imported subs from the dropdown.
4. **Publish the two sub-workflows first, then activate the main workflow.** n8n 2.x refuses to activate a parent whose referenced sub-workflows aren't published (HTTP 400 *"references workflow … which is not published"*).

The first run announces all currently-listed IT jobs once; after that, only new postings.

## Adapting it

- **Another city:** stellenwerk covers many German university cities. Change the slug in two places: the `filters[onlineAdProducts][portals][slug][$eq]` query parameter and the URL prefix in the *Normalize job fields* Set node (`stellenwerk.de/<city-slug>/<job-slug>`). Find your city's slug in the stellenwerk URL, e.g. `hamburg`, `koeln`, `muenchen`.
- **Other keywords:** the regexes live in the *Keep IT jobs* Filter node of the main workflow. Swap in your field's vocabulary (`marketing|social media|…`) — keep the title-only principle.
- **Other channels:** replace *Notify – Discord* with a Slack/Telegram/email equivalent; the main workflow only passes `{ content }`.
- **Schedule:** the trigger runs daily at 09:00 Europe/Berlin; both are plain settings on the Schedule Trigger node and in the workflow settings.

## Testing without waiting for 09:00

Clone the main workflow, swap the Schedule Trigger for a Webhook trigger, activate the clone and `curl` its webhook URL. Dedupe history is stored per workflow + node, so a test clone does **not** mark jobs as "seen" for the real workflow. Delete the clone afterwards.

## Troubleshooting

- **No message at 09:00** — check the main workflow is *Active*, then its execution list. A successful execution where nodes after *Remove Duplicates* show 0 items means "no new jobs today" — by design.
- **Everything re-announced after editing** — recreating the *Remove Duplicates* node (or re-importing the workflow) resets its dedupe memory; the next run re-announces current matches once.
- **Activation fails with HTTP 400** — publish the two sub-workflows first (see Setup, step 4).
- **API stops working** — it's stellenwerk's internal API and could change without notice. The execution will fail visibly (no silent data loss). The Düsseldorf page is server-rendered, so an HTML-extract fallback is possible.

## License

[MIT](LICENSE)
