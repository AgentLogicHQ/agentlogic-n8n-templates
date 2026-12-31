# Business Verify Lookup — n8n Template

An n8n workflow template for AgentLogic's Business Verify API. POST a business website (plus optional registry identifiers) to its webhook and it returns the **full raw `/verify` verdict** as the webhook response, with the request echoed beside it. There is deliberately no branching on the verdict: this is the simple lookup companion to the Business Verify Onboarding Check template, which routes the same API answer to `verified` / `review`.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Builds the `/verify` query from the payload (registry parameters sent only when non-empty).
3. Calls Business Verify: `GET https://business-verify-api.agentlogic.workers.dev/verify`.
4. Responds to the webhook caller with `{request, verify}` — the echoed request and the API's complete, untouched response.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Webhook — Business Verify Lookup | Webhook (POST, path `business-verify-lookup`, response mode: response node) | Entry point. |
| Config — EDIT ME | Set | Holds `apiKey`; merges it with the incoming webhook body. |
| Build Verify Query | Code | Builds the query string: `url` always set, every other parameter only when non-empty. |
| GET /verify | HTTP Request | `GET https://business-verify-api.agentlogic.workers.dev/verify?<query>` with the `X-API-Key` header. |
| Pass Through Verdict | Code | Wraps the raw API response as `verify` and echoes the request fields as `request`. No verdict logic. |
| Respond to Webhook | Respond to Webhook | Returns `{request, verify}` to the caller. |

## Import and set up

1. In n8n, import `business-verify-lookup.json`.
2. Open the **Config — EDIT ME** node and set the one setting below.
3. Activate the workflow.
4. POST to the webhook path `business-verify-lookup` on your n8n instance.

## Webhook payload

Method: `POST` · Path: `business-verify-lookup` · Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `websiteUrl` | Yes | The business's own website URL. Sent to the API as the required `url` query parameter. |
| `businessName` | No | Sent to the API as the `name` query parameter when non-empty. Supplying it can trigger a Canada registry block (per the API source, the Canada pack runs when `bn`, `name`, or `province` is supplied). |
| `province` | No | Canadian province, for a registry check. Sent only when non-empty. |
| `bn` | No | Canadian business number, exactly 9 digits. Sent only when non-empty. |
| `country` | No | Country for a US registry check (`US` / `CA` accepted by the API). Sent only when non-empty. |
| `state` | No | US state (2-letter code), for a registry check. Sent only when non-empty. |
| `ein` | No | US EIN (9 digits). Sent only when non-empty. Per the API source an EIN is never a lookup key; it only corroborates where a register itself publishes it. |
| `entity_id` | No | US registry entity ID. Sent only when non-empty. |
| `cik` | No | SEC CIK (1–10 digits). Sent only when non-empty. |
| `uei` | No | US Unique Entity Identifier. Sent only when non-empty. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/business-verify-lookup" \
  -H "Content-Type: application/json" \
  -d '{
    "businessName": "Example Co.",
    "websiteUrl": "https://example.com",
    "province": "BC",
    "bn": "123456789"
  }'
```

For a US business, supply the US fields instead, for example `country`, `state`, and `ein`.

## Config fields

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on the verify call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

The Config node merges this setting with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.

## How the API call is built

The **Build Verify Query** Code node builds the query string:

- `url` is always set, from `websiteUrl`.
- `name` is set from `businessName` when present.
- `bn`, `province`, `country`, `state`, `ein`, `entity_id`, `cik`, and `uei` are added only when non-empty.

The **GET /verify** HTTP Request node then calls:

```text
https://business-verify-api.agentlogic.workers.dev/verify?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

This template calls the **Business Verify** API's `/verify`. The Flaw Audit API has a separate route also named `/verify`; it is a different service with a different answer shape and is not used here.

## Response shape

The workflow responds with:

```json
{
  "request": {
    "businessName": "Example Co.",
    "websiteUrl": "https://example.com",
    "province": "BC",
    "bn": "123456789",
    "country": null,
    "state": null,
    "ein": null,
    "entity_id": null,
    "cik": null,
    "uei": null
  },
  "verify": { }
}
```

`request` echoes exactly what was sent (absent optional fields are `null`). `verify` is the API's full raw response, passed through untouched — no fields renamed, dropped, or interpreted. Its base shape, from the API source (`src/verify.js`, `composeVerification`):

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

When registry parameters are supplied, `canada` and / or `usa` blocks are added. Each jurisdiction block carries a `verdict` of `match`, `name_mismatch`, or `not_found`, and a `mode` of `live`, `search_reference`, or `not_covered`. When the site cannot be verified, the answer carries `ok: false` and an `error` text, with fields such as `flawClass` set to `null` — all passed through as-is.

If you want a decision instead of the raw answer — a `verified` / `review` routing with reasons — use the **Business Verify Onboarding Check** template, which evaluates this same response. This lookup template intentionally does not.

## Cost per run

US$0.02 per `/verify` call (standard tier). Each webhook execution makes one verify call, so each lookup costs **US$0.02**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the API and counts the call against that key's monthly quota instead of charging per call through x402.

Coverage, stated carefully: the `/verify` endpoint accepts the same `X-API-Key` mechanism per its source, and the key gate covers `/verify`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for this API: if your key is not registered for Business Verify, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://business-verify-api.agentlogic.workers.dev`

## Notes and limits

- `url` (sent as `websiteUrl`) is required. A business with no website cannot be checked this way; without it the API returns a 400 and the execution fails at the **GET /verify** node. This template does not pre-validate the payload.
- Invalid registry parameters are caller errors at the API (for example a `bn` that is not exactly 9 digits returns a 400), which fail the execution at the **GET /verify** node.
- A registry verdict is a registry match, not a CRA / government confirmation. A `match` means the supplied details matched a registry record the API checked; it is not an official government certification of the business. This template passes verdicts through without interpreting them — any interpretation is the caller's.
- Registry coverage varies. A jurisdiction block can report mode `not_covered` or `search_reference`; read a verdict in light of its mode.
- Only the standard `/verify` tier is used. The API also offers `/verify/deep` (adds OFAC sanctions screening, US$0.05) and `/verify/fresh` (freshness-verified re-check, US$0.05 / US$0.02); neither is called by this template — change the **GET /verify** node URL and the **Build Verify Query** passthrough if you deliberately want one, and re-check the cost.
- This template does not retry failed API calls, store results, or deduplicate submissions.
