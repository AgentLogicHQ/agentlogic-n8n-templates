# Business Verify Batch Digest — n8n Template

An n8n workflow template for AgentLogic's Business Verify API. On a weekly schedule it verifies a configured list of businesses, one `GET /verify` call each, and delivers **one** digest message that sorts them into pass, review (with reasons), and check failed.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Runs on a schedule (weekly by default).
2. Splits the configured business list into one item per business.
3. Calls Business Verify once per business: `GET https://business-verify-api.agentlogic.workers.dev/verify?url=<url>&name=<name>`.
4. Applies the same pass/review verdict logic as the Business Verify Onboarding Check template.
5. POSTs one digest as `{"text": "..."}` to your alert webhook.

Only core n8n nodes are used: Schedule Trigger, Set, Code, HTTP Request, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Schedule — Weekly | Schedule Trigger | Starts the run. Default: Mondays at 09:00, every week. |
| Config — EDIT ME | Set | Holds `apiKey`, `businessesJson`, and `alertWebhookUrl`. |
| Split Businesses | Code | Parses `businessesJson` into one item per business, carrying `apiKey` and `alertWebhookUrl` onto each item. Entries without a `url` are skipped. |
| GET /verify | HTTP Request | One `/verify` call per item. Set to continue on error: a failed call is passed through as an error item instead of failing the run. |
| Build Digest | Code | Sorts every result into pass / review / check failed and builds the single digest text. |
| Send Alert | HTTP Request | POSTs `{"text": "<digest>"}` to `alertWebhookUrl`. |

## Import and set up

1. In n8n, import `business-verify-batch.json`.
2. Open the **Config — EDIT ME** node and set the three settings below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. Run it once manually first to confirm the digest arrives.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on every verify call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `businessesJson` | Two example entries | A JSON **string** holding an array of `{"name": "...", "url": "..."}` objects, one per business to verify. `url` is required by the API; `name` is sent as the API's optional `name` query parameter and is also used to label the business in the digest. Keep the value valid JSON — the Split Businesses node parses it. |
| `alertWebhookUrl` | `https://REPLACE_ME/alert-webhook` | Full URL of your incoming alert webhook. Replace it. See the next section. |

Why a JSON string: an n8n Set node cannot hold an array of objects as a typed field, so the list ships as a string and the **Split Businesses** Code node parses it. Edit it as JSON text in the Config node.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord accepts a `content` field rather than `text`; either rename the body field in the Send Alert node from `text` to `content`, or use a Slack-compatible webhook bridge. The digest text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of the **Build Digest** node.

## How the API call is built

For each business, the **GET /verify** node calls:

```text
https://business-verify-api.agentlogic.workers.dev/verify?url=<url-encoded url>&name=<url-encoded name>
```

`name` is omitted when a business entry has no name. The header is:

```text
X-API-Key: <your apiKey from Config>
```

The API response base shape is:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "exists": true,
  "live": true,
  "httpStatus": 200,
  "title": "Example Co.",
  "flawClass": "clean",
  "score": 100,
  "flawCount": 0,
  "topFlaws": [{ "type": "...", "severity": "...", "summary": "..." }],
  "contactRoute": "...",
  "durationMs": 0
}
```

Because `name` is supplied, a `canada` block may be added by the API (per its source, the Canada block is present when `bn`, `name`, or `province` was supplied). This template does not send `bn` or `province`, so any registry verdict present is evaluated, and no verdict present simply means that check was not run — it does not block a pass.

## Verdict rules, in plain language

The **Build Digest** Code node uses the same logic as the Business Verify Onboarding Check template. A business lands in **pass** only when all of these are true:

- The site exists and is live (`exists` is true and `live` is true).
- The site's `flawClass` is `clean` or `minor`.
- Every registry jurisdiction verdict present in the response (`canada`, `usa`) is `match`.

Anything else lands in **review**, with human-readable reasons attached: the site not existing or not being live, HTTP status problems, a `major` (or unexpected) flaw class, each non-`match` registry verdict, and each entry in `topFlaws` with its severity and summary.

A business whose call fails at the transport level (or returns an error with no verification fields) lands in **check failed** with the error text. One failed business never fails the run and never hides the other results.

Digest shape:

```text
Business Verify batch digest: 1 pass, 1 review, 1 check failed.

PASS:
- Example Co. (https://example.com) — score 100

REVIEW:
- Second Business (https://example.org)
  - Website flaw class is "major".
  - Flaw (high): ...

CHECK FAILED:
- Third Business (https://example.net) — <error text>
```

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the API and counts the call against that key's monthly quota instead of charging per call through x402.

Coverage, stated carefully: the `/verify` endpoint accepts the same `X-API-Key` mechanism per its source, and the key gate covers `/verify`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract. So do not assume every key is automatically registered for this API: if your key is not registered for Business Verify, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file.

## Cost per run

US$0.02 per `/verify` call (standard tier), one call per business:

- Formula: `businesses × US$0.02 = cost per run`.
- Example: 10 businesses = **US$0.20 per run**. On the default weekly schedule that is about **US$0.87 per month** (US$0.20 × 52 / 12).
- 5 businesses = US$0.10/run. 25 businesses = US$0.50/run.

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference. Changing the schedule cadence changes how often the per-run cost lands — re-check the math before increasing frequency.

## Notes and limits

- `url` is required per business. Entries in `businessesJson` without a `url` are skipped by the Split Businesses node and do not appear in the digest at all.
- A registry verdict is a registry match, not a CRA / government confirmation. "Pass" here means the automated checks in this workflow passed; it is not a legal determination about the business.
- This batch template sends only `url` and `name` per business. It does not expose the API's registry parameters (`bn`, `province`, `country`, `state`, `ein`, and others); add them in the **GET /verify** node and the Split Businesses node if your list needs them.
- The digest is sent on every run, including runs where everything passes. That is deliberate for a batch digest: silence would be ambiguous. If you only want alerts on problems, add an IF node between **Build Digest** and **Send Alert** on `reviewCount + failedCount > 0`.
- This template does not retry failed API calls, store results between runs, or deduplicate the business list.
