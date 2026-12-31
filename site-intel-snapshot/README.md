# Site Intel Snapshot — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. Once a day it snapshots one site's key SEO and tech-stack fields, compares them against the previous snapshot stored in workflow static data, and alerts only when a field actually changed — listing each change as old → new.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Runs on a schedule (daily by default).
2. Calls Site Intel `GET /stack` and `GET /seo` for the configured site.
3. Builds a snapshot of key fields only (listed below).
4. Compares it with the previous snapshot in n8n workflow static data.
5. If anything changed, POSTs one alert as `{"text": "..."}` to your alert webhook, listing each changed field as old → new. If nothing changed, the run ends silently.

Only core n8n nodes are used: Schedule Trigger, Set, HTTP Request, Code, IF, NoOp, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Schedule — Daily | Schedule Trigger | Starts the run. Default: every day at 09:00. |
| Config — EDIT ME | Set | Holds `apiKey`, `siteUrl`, and `alertWebhookUrl`. |
| GET /stack | HTTP Request | `GET https://site-intel-api.agentlogic.workers.dev/stack?url=<siteUrl>` — tech stack detection. |
| GET /seo | HTTP Request | `GET https://site-intel-api.agentlogic.workers.dev/seo?url=<siteUrl>` — SEO and meta audit. |
| Build Snapshot & Compare | Code | Builds the key-field snapshot from both responses, compares it with the stored snapshot, updates the store, and sets `changesFound` / `alertText`. |
| Changes Found? | IF | True → Send Alert. False → No Change. |
| Send Alert | HTTP Request | POSTs `{"text": "<alertText>"}` to `alertWebhookUrl`. |
| No Change | NoOp | Ends the run silently. |

## Import and set up

1. In n8n, import `site-intel-snapshot.json`.
2. Open the **Config — EDIT ME** node and set the three settings below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The first run stores a silent baseline (see "First-run baseline behaviour").

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on both API calls as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `siteUrl` | `https://example.com` | The site to snapshot. Sent as the `url` query parameter to both routes. Replace with the real site. |
| `alertWebhookUrl` | `https://REPLACE_ME/alert-webhook` | Full URL of your incoming alert webhook. Replace it. See the next section. |

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord accepts a `content` field rather than `text`; either rename the body field in the Send Alert node from `text` to `content`, or use a Slack-compatible webhook bridge. The alert text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of the **Build Snapshot & Compare** node. Keep the **Changes Found?** IF in front of it so you only get notified on changes.

## Route choice: why /stack + /seo

The Site Intel API offers five paid routes: `/seo` (US$0.05), `/links` (US$0.01), `/stack` (US$0.02), `/mailcheck` (US$0.005, keyed by `domain`, not `url`), and `/ai-visibility` (US$0.05). This template uses **`/stack` + `/seo`**, because together they cover the fields that meaningfully change on a site and are worth an alert:

- `/seo` returns the page's `title`, meta `description`, `canonical`, heading structure, and a `score` — the fields a site owner edits and can break.
- `/stack` returns the detected `platform`, `analytics`, `libraries` (with versions), and `server` / hosting signals — the fields that change when a site is rebuilt, migrated, or re-instrumented.

The alternatives were rejected on the source: `/links` reports transient per-link status codes (a single flaky probe would fire change alerts), `/mailcheck` is keyed by `domain` rather than the `url` this workflow is built around and its DNS records change rarely, and `/ai-visibility` costs as much as `/seo` alone while scoring a rubric whose inputs largely overlap the `/seo` fields already snapshotted.

## Snapshot fields

Built by the **Build Snapshot & Compare** Code node from the real response fields in the API source (`src/intel.js`):

From `/seo`: `title`, `description`, `canonical`, `headings.h1Texts`, `headings.h1Count`, `score` (stored as `seoScore`).

From `/stack`: `platform`, the `name` of each entry in `platforms`, the `name` of each entry in `analytics`, each entry in `libraries` as `name@version`, `server.server`, `server.poweredBy`, and `server.hosting`.

Alert example:

```text
Site Intel snapshot changed for https://example.com:
- title: "Old Title" -> "New Title"
- libraries: ["jQuery@3.6.0"] -> ["jQuery@3.7.1"]
```

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid AgentLogic API key bypasses the x402 payment challenge on the Site Intel API, and calls count against that key's monthly quota instead of being paid per call at call time. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://site-intel-api.agentlogic.workers.dev`

Endpoints used:

- `GET /stack?url=<url>` — tech stack: `{ok, url, finalUrl, httpStatus, platform, platforms, analytics, libraries, server, durationMs}`.
- `GET /seo?url=<url>` — SEO audit: `{ok, url, finalUrl, httpStatus, title, description, canonical, robotsMeta, viewport, openGraph, twitterCard, headings, images, sitemap, robotsTxt, issues, score, durationMs}`.

## Cost per run

| Call | Price |
|---|---|
| `GET /stack` | US$0.02 |
| `GET /seo` | US$0.05 |
| **Per run** | **US$0.07** |

At the default daily schedule: US$0.07 × 30 = **US$2.10 per 30 days** (US$0.07 per day). The first (baseline) run costs the same US$0.07 — the API calls still happen; only the alert is suppressed.

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

The first run sends **no alert**. It stores the snapshot in workflow static data (`$getWorkflowStaticData('global')`, key `siteIntelSnapshot`). Every later run compares against that snapshot, updates it, and alerts only on fields whose values differ.

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or move it to a fresh n8n instance, the next run is a new first run and will silently store a fresh baseline.
- Changing `siteUrl` mid-stream compares the new site against the old site's snapshot, which will produce one alert listing nearly every field. That alert is accurate — everything did change — but expect it, or reset the static data for a clean baseline.

## Notes and limits

- The compare step reads the two HTTP nodes' outputs by node name. Do not rename the HTTP nodes or the Config node without updating the expressions and the Code node to match.
- Only the snapshot fields listed above are compared. Changes to other response fields (for example image alt coverage inside `/seo`'s `images`, or individual SEO `issues`) do not trigger an alert unless they also move a snapshotted field such as `seoScore`. Add fields in the **Build Snapshot & Compare** node if you want them watched.
- Array fields (`h1Texts`, `platforms`, `analytics`, `libraries`, `hosting`) are compared as whole values: any difference alerts with the full old and new arrays.
- This template is provided as a starting point: test it with a manual execution and a webhook you control before relying on its alerts.
