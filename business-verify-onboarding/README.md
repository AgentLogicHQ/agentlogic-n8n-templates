# Business Verify Onboarding Check — n8n Template

An n8n workflow template for AgentLogic's Business Verify API. Send it a business name and website (plus optional registry identifiers) when a business is onboarding, and it returns a simple routing decision: `verified` or `review`, with human-readable reasons when review is needed.

This is a template file. It is not deployed or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Business Verify: `GET https://business-verify-api.agentlogic.workers.dev/verify`
3. Evaluates the response in a Code node.
4. Responds to the webhook caller with either a `verified` or a `review` result.
5. On the `review` branch, it also POSTs the review reasons to a review webhook URL you configure (see Config below).

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and setup

1. In n8n, import `business-verify-onboarding.json`.
2. Open the **Config — EDIT ME** node and set the two settings described below.
3. Activate the workflow.
4. POST to the webhook path `business-verify-check` on your n8n instance.

## Webhook payload

Method: `POST`
Path: `business-verify-check`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `businessName` | Recommended | Sent to the API as the `name` query parameter. |
| `websiteUrl` | Yes | The business's own website URL. Sent to the API as the required `url` query parameter. |
| `province` | No | Canadian province, for a registry check. Sent only when non-empty. |
| `bn` | No | Canadian business number, exactly 9 digits. Sent only when non-empty. |
| `country` | No | Country for a US registry check. Sent only when non-empty. |
| `state` | No | US state, for a registry check. Sent only when non-empty. |
| `ein` | No | US EIN, for a registry check. Sent only when non-empty. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/business-verify-check" \
  -H "Content-Type: application/json" \
  -d '{
    "businessName": "Example Co.",
    "websiteUrl": "https://example.com",
    "province": "BC",
    "bn": "123456789"
  }'
```

For a US business, supply the US fields instead, for example `country`, `state`, and `ein`. The API also accepts further registry parameters (`entity_id`, `cik`, `uei` for the US) that this template's webhook payload does not expose; add them to the **Build Verify Query** node if you need them.

## Config settings

Both settings live in the **Config — EDIT ME** Set node. Edit them directly in that node.

| Setting | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the verify call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `reviewWebhookUrl` | empty | URL that receives a POST with `{status, businessName, websiteUrl, reasons}` whenever a check routes to review. May be left empty if you do not want alerts — but see the note below. |

Note on `reviewWebhookUrl`: the review branch is kept simple. If `reviewWebhookUrl` is left empty, the **Notify Review** HTTP Request node has no URL to call and will fail on the review branch, which also prevents the **Respond — Review** node from running. Set a real URL if you use the review branch in production, or delete / bypass the **Notify Review** node if you only want the webhook response.

The Config node merges these two settings with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the settings together.

## How the API call is built

The **Build Verify Query** Code node builds the query string:

- `url` is always set, from `websiteUrl`.
- `name` is set from `businessName` when present.
- `bn`, `province`, `country`, `state`, and `ein` are added only when non-empty.

The **GET /verify** HTTP Request node then calls:

```text
https://business-verify-api.agentlogic.workers.dev/verify?<query>
```

with header:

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

When registry parameters are supplied, `canada` and / or `usa` blocks are added. Each jurisdiction block carries a `verdict` of `match`, `name_mismatch`, or `not_found`, and a `mode` of `live`, `search_reference`, or `not_covered`.

## Routing rules, in plain language

The **Evaluate Result** Code node sets `decision` to `verified` only when all of these are true:

- The site exists and is live (`exists` is true and `live` is true).
- The site's `flawClass` is `clean` or `minor`.
- Every registry jurisdiction verdict present in the response is `match`.

Anything else routes to `review`.

Registry detail: if no registry verdict is present in the response, the registry check simply was not run. That does not block a `verified` decision, but the verified output says so: it carries `registryChecked: false`. When a registry block was present, `registryChecked` is `true`.

The **Verified?** IF node branches on `decision`:

- True branch — **Verified Output** Set node shapes the response, then **Respond — Verified** returns it:

  ```json
  { "status": "verified", "businessName": "...", "websiteUrl": "...", "registryChecked": true }
  ```

- False branch — **Review Output** Set node shapes the response, **Notify Review** POSTs it to `reviewWebhookUrl`, then **Respond — Review** returns it:

  ```json
  { "status": "review", "businessName": "...", "websiteUrl": "...", "reasons": ["..."] }
  ```

`reasons` is a list of human-readable strings built by **Evaluate Result**. It includes, as applicable: the site not existing or not being live, HTTP status problems, a `major` flaw class (or an unexpected flaw class), each non-`match` registry verdict, and each entry in `topFlaws` with its severity and summary. The full raw verify response is also carried on the **Evaluate Result** output as `verifyResponse`, if you want to extend the workflow to log or forward it.

## Cost

US$0.02 per `/verify` call (standard tier). Each webhook execution makes one verify call, so each onboarding check costs US$0.02, subject to your API key's monthly quota when a key is used (see below).

## API key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the API and counts the call against that key's monthly quota instead of charging per call through x402.

Coverage, stated carefully: the `/verify` endpoint accepts the same `X-API-Key` mechanism per its source, and the key gate covers `/verify`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract. So do not assume every key is automatically registered for this API: if your key is not registered for Business Verify, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file.

## Honest limits

- `url` is required. A business with no website cannot be checked this way; this workflow has nothing to verify without a website URL.
- A registry verdict is a registry match, not a CRA / government confirmation. A `match` means the supplied details matched a registry record the API checked; it is not an official government certification of the business.
- "Verified" here means the automated checks in this workflow passed: the site exists, is live, has a `clean` or `minor` flaw class, and any registry verdicts present were `match`. It is not a legal determination about the business.
- Registry coverage varies. A jurisdiction block can report mode `not_covered` or `search_reference`; treat a verdict in light of its mode, and do a manual check when coverage matters.
- If `reviewWebhookUrl` is empty, the **Notify Review** node will fail on the review branch (see Config above).
- This template does not retry failed API calls, store results, or deduplicate submissions. Add those nodes yourself if your onboarding process needs them.
