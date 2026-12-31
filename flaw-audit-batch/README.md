# Flaw Audit Batch — n8n Template

An n8n workflow template for AgentLogic's Website Flaw Audit API. On a weekly schedule it runs a configured list of sites through the lite flaw check (`GET /check`), one call per site, and delivers **one** digest: per site, the score, the flaw count, and the top flaws — sorted into sites with flaws, clean sites, and failed checks. The digest is sent on every run.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Runs on a schedule (weekly by default).
2. Splits the configured comma-separated site list into one item per site.
3. Calls Flaw Audit once per site: `GET https://flaw-audit-api.agentlogic.workers.dev/check?url=<url>`.
4. Compiles every result into a single digest text.
5. POSTs the digest as `{"text": "..."}` to your alert webhook — always, even when every site is clean.

Only core n8n nodes are used: Schedule Trigger, Set, Code, HTTP Request, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Schedule — Weekly | Schedule Trigger | Starts the run. Default: Mondays at 09:00, every week. |
| Config — EDIT ME | Set | Holds `apiKey`, `siteUrls`, and `alertWebhookUrl`. |
| Split Sites | Code | Parses the comma-separated `siteUrls` string into one item per site, carrying `apiKey` and `alertWebhookUrl` onto each item. Blank entries are dropped. |
| GET /check | HTTP Request | One lite `/check` call per item. Set to continue on error: a failed call is passed through as an error item instead of failing the run. |
| Build Digest | Code | Sorts every result into with-flaws / clean / check-failed and builds the single digest text. |
| Send Alert | HTTP Request | POSTs `{"text": "<digest>"}` to `alertWebhookUrl`. Always runs. |

## Import and set up

1. In n8n, import `flaw-audit-batch.json`.
2. Open the **Config — EDIT ME** node and set the three settings below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. Run it once manually first to confirm the digest arrives.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on every check call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `siteUrls` | `https://example.com, https://example.org` | A **comma-separated string** of site URLs to check, one `/check` call each. This is the list-typed Config convention used across these templates: a plain string, split on commas by the Split Sites node (entries are trimmed, blanks dropped). |
| `alertWebhookUrl` | `https://REPLACE_ME/alert-webhook` | Full URL of your incoming alert webhook. Replace it. See the next section. |

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord accepts a `content` field rather than `text`; either rename the body field in the Send Alert node from `text` to `content`, or use a Slack-compatible webhook bridge. The digest text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of the **Build Digest** node.

## How the API call is built

For each site, the **GET /check** node calls:

```text
https://flaw-audit-api.agentlogic.workers.dev/check?url=<url-encoded url>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

This template uses the Flaw Audit API's `/check` route **only**. The Flaw Audit API also has its own `/verify` route; it is a different, composed business-verification answer and is deliberately **not** used here — business verification belongs to the Business Verify API templates.

The lite `/check` response shape, from the API source (`src/audit.js`, `auditLite`; the route in `src/server.js` adds the `offers` block):

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "score": 82,
  "flawCount": 5,
  "topFlaws": [{ "type": "...", "severity": "high|medium|low", "summary": "..." }],
  "sellerTrustStatus": null,
  "hasContactRoute": true,
  "note": "Lite summary. Full audit at POST /audit returns every flaw with evidence.",
  "offers": { }
}
```

Key lite-mode facts: `topFlaws` lists **at most the top 3 flaws** and carries **no `evidence` field**, while `flawCount` is the total count and can be larger than the number of flaws listed. The digest says so when that happens. When a target site cannot be fetched, `/check` answers `ok: false` with an `error` text (with `score: null` and an empty `topFlaws` on a fetch failure, or `score: 40` with one `http-error` top flaw when the site answered HTTP ≥ 400); the digest files every `ok: false` answer under CHECK FAILED with its error text.

## Digest shape

```text
Flaw Audit batch digest (lite /check): 1 site(s) with flaws, 1 clean, 1 check failed. Total checked: 3.

SITES WITH FLAWS:
- https://example.com — score 82/100, 5 flaw(s)
  - [high] ...
  - [medium] ...
  - [low] ...
  - (top 3 shown; lite check lists at most 3)

NO FLAWS:
- https://example.org — score 100/100, 0 flaws

CHECK FAILED:
- https://example.net — <error text>
```

A site whose call fails at the transport level (or returns an error with no check fields) also lands in CHECK FAILED with the error text. One failed site never fails the run and never hides the other results.

The digest is sent on **every** run, including runs where everything is clean. That is deliberate for a batch digest: silence would be ambiguous. If you only want alerts on problems, add an IF node between **Build Digest** and **Send Alert** on `withFlawsCount + failedCount > 0`.

## Cost per run

US$0.01 per `/check` call (lite tier), one call per site:

- Formula: `sites × US$0.01 = cost per run`.
- Examples: the 2 example sites = **US$0.02 per run**; 10 sites = US$0.10/run; 25 sites = US$0.25/run.
- On the default weekly schedule, 10 sites cost about **US$0.43 per month** (US$0.10 × 52 / 12).

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference. Changing the schedule cadence changes how often the per-run cost lands — re-check the math before increasing frequency.

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/audit`, `/check`, and `/verify` in `src/server.js`), a valid key admits the call and skips the x402 payment middleware; calls count against the key's monthly quota instead of being paid per call through x402. A bad key is refused 401/429 by the gate; no key means the x402 flow.

Coverage, stated carefully: the Flaw Audit source accepts the same `X-API-Key` mechanism, and the key gate covers `/check`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for this API: if your key is not registered for Flaw Audit, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file.

API base used by all calls: `https://flaw-audit-api.agentlogic.workers.dev`

## Notes and limits

- Lite mode only, by design. For the full flaw list with evidence for one site, use the Flaw Audit Site Check template in `audit` mode (`POST /audit`, US$0.05 per call).
- The `/check` response also carries an `offers` block (the Fix / Rehost / Maintenance ladder) and a `sellerTrustStatus`. The digest does not forward them; they remain in the raw per-item results if you extend the **Build Digest** node.
- Sites are checked sequentially as n8n items through one HTTP node; very long lists make for long runs. The per-call timeout is 60 seconds, matching the single-site template.
- This template does not retry failed checks, store results between runs, or deduplicate the site list. A URL listed twice is checked (and charged) twice.
