# Flaw Audit Site Check — n8n Template

An n8n workflow template for AgentLogic's Website Flaw Audit API. POST a website URL to its webhook and it runs either a full flaw audit or a lite check, then responds with a structured result: the site's score, a normalized flaw list, and a one-line human-readable summary.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook with a JSON body carrying `url`.
2. Reads `mode` from the **Config — EDIT ME** node: `audit` or `lite`.
3. Calls the Flaw Audit API: `POST /audit` in audit mode, `GET /check` in lite mode.
4. Normalizes whichever response shape comes back into one output shape.
5. Responds to the webhook caller with that JSON.

Only core n8n nodes are used: Webhook, Set, IF, HTTP Request, Code, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Webhook — Flaw Audit Site Check | Webhook (POST, path `flaw-audit-site-check`, response mode: response node) | Entry point. Expects JSON body `{ "url": "https://example.com" }`. |
| Config — EDIT ME | Set | Holds `apiKey` and `mode`; merges them with the incoming webhook body. |
| Mode Is Audit? | IF | Routes on `mode`: true → full audit, false → lite check. Any value other than `audit` is treated as lite by the Format Result node as well. |
| POST /audit | HTTP Request | `POST https://flaw-audit-api.agentlogic.workers.dev/audit` with JSON body `{ "url": <url> }`. |
| GET /check | HTTP Request | `GET https://flaw-audit-api.agentlogic.workers.dev/check?url=<url-encoded url>`. |
| Format Result | Code | Normalizes both response shapes into `{url, mode, ok, score, flawCount, flaws, summary, error}`. |
| Respond to Webhook | Respond to Webhook | Returns the Format Result JSON to the caller. |

## Import and set up

1. In n8n, import `flaw-audit-site-check.json`.
2. Open the **Config — EDIT ME** node and set the two settings below.
3. Activate the workflow.
4. POST to the webhook path `flaw-audit-site-check` on your n8n instance:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/flaw-audit-site-check" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com" }'
```

## Config fields

Both settings live in the **Config — EDIT ME** Set node.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on the API call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `mode` | `audit` | `audit` = full audit via `POST /audit` (US$0.05 per call). `lite` = lite check via `GET /check?url=` (US$0.01 per call). |

The Config node merges these settings with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use `url`, `mode`, and `apiKey` together.

## The two API response shapes (documented honestly)

The two modes do **not** return the same shape. From the API source (`src/audit.js` / `src/server.js`):

**Full audit — `POST /audit`** returns, among other fields:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "title": "...",
  "flaws": [{ "type": "...", "severity": "high|medium|low", "summary": "...", "evidence": "..." }],
  "flawCount": 0,
  "contactRoute": null,
  "sellerTrust": null,
  "score": 100,
  "durationMs": 0,
  "offers": { }
}
```

**Lite check — `GET /check?url=`** returns a summary only:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "score": 100,
  "flawCount": 0,
  "topFlaws": [{ "type": "...", "severity": "high|medium|low", "summary": "..." }],
  "sellerTrustStatus": null,
  "hasContactRoute": false,
  "note": "Lite summary. Full audit at POST /audit returns every flaw with evidence.",
  "offers": { }
}
```

Key difference: lite flaws live in `topFlaws` (top 3 only) and carry **no `evidence` field**. The **Format Result** Code node normalizes both into one output shape; in lite mode each flaw's `evidence` is `null`, and `flawCount` is the API's total count, which can be larger than the number of flaws listed.

## Output shape

Both modes respond with:

```json
{
  "url": "https://example.com",
  "mode": "audit",
  "ok": true,
  "score": 82,
  "flawCount": 2,
  "flaws": [{ "type": "...", "severity": "high", "summary": "...", "evidence": "..." }],
  "summary": "https://example.com (audit mode) scored 82/100 with 2 flaw(s): [high] ...; [low] ...",
  "error": null
}
```

`summary` is a human-readable one-liner built from the same fields. When the API reports `ok: false` (for example the target site could not be fetched), `ok` is `false`, `error` carries the API's error text, and `summary` says the check failed.

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/audit`, `/check`, and `/verify` in `src/server.js`), a valid key admits the call and skips the x402 payment middleware; calls count against the key's monthly quota instead of being paid per call through x402. A bad key is refused 401/429 by the gate; no key means the x402 flow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file.

## Cost per run

| Mode | Call | Price |
|---|---|---|
| `audit` | `POST /audit` | US$0.05 |
| `lite` | `GET /check` | US$0.01 |

Each webhook execution makes exactly one API call, so each check costs **US$0.05 or US$0.01** depending on `mode`. With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference.

## Notes and limits

- `url` is required in the webhook body. Without it, the API returns a 400 error and the workflow responds with `ok: false` and that error text.
- Lite mode lists at most the top 3 flaws and never includes evidence. Use audit mode when you need the full flaw list with evidence.
- The audit response also carries an `offers` block (the Fix / Rehost / Maintenance ladder) and, for x402 seller sites, a `sellerTrust` block. This template does not forward them; add them in the **Format Result** node if you want them.
- This template does not retry failed API calls, store results, or deduplicate submissions.
