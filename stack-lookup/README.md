# Stack Lookup — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. POST a website URL to its webhook and it looks up that page's detected tech stack, then returns the result as the webhook response: platform, analytics tools, JS libraries with versions, and server / hosting signals.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook with a JSON body carrying `url`.
2. Calls Site Intel `GET /stack` for that URL.
3. Formats the response in a Code node into a flat, caller-friendly shape (with the full raw response carried alongside).
4. Responds to the webhook caller with that JSON.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Webhook — Stack Lookup | Webhook (POST, path `stack-lookup`, response mode: response node) | Entry point. Expects JSON body `{ "url": "https://example.com" }`. |
| Config — EDIT ME | Set | Holds `apiKey`; merges it with the incoming webhook body. |
| GET /stack | HTTP Request | `GET https://site-intel-api.agentlogic.workers.dev/stack?url=<url-encoded url>` with the `X-API-Key` header. |
| Format Result | Code | Flattens the `/stack` response into the output shape below; builds the one-line `summary`. |
| Respond to Webhook | Respond to Webhook | Returns the Format Result JSON to the caller. |

## Import and set up

1. In n8n, import `stack-lookup.json`.
2. Open the **Config — EDIT ME** node and set the one setting below.
3. Activate the workflow.
4. POST to the webhook path `stack-lookup` on your n8n instance:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/stack-lookup" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com" }'
```

## Webhook payload

Method: `POST` · Path: `stack-lookup` · Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `url` | Yes | The page to inspect. Sent to the API as the required `url` query parameter. |

## Config fields

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on the API call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

The Config node merges this setting with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use `url` and `apiKey` together.

## How the API call is built

The **GET /stack** node calls:

```text
https://site-intel-api.agentlogic.workers.dev/stack?url=<url-encoded url>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

## Response shape from the API (from source)

From the Site Intel source (`src/intel.js`, `stackDetect` / `detectStack`), a successful `/stack` call returns:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "platform": "WordPress",
  "platforms": [{ "name": "WordPress", "signals": ["html: ..."] }],
  "analytics": [{ "name": "Google Analytics 4", "signals": ["..."] }],
  "libraries": [{ "name": "jQuery", "version": "3.7.1", "signals": ["..."] }],
  "server": { "server": "cloudflare", "poweredBy": null, "hosting": ["Cloudflare"] },
  "durationMs": 0
}
```

Source facts that shape this template:

- `platforms`, `analytics`, and `libraries` are arrays of **objects** (each entry carries `name` and the `signals` that matched; libraries also carry `version`, which may be `null`). The Format Result node flattens `platforms` and `analytics` to name lists, and each library to `{name, version, label}` where `label` is `name@version` (or just `name` when no version was detected). The detection `signals` are not forwarded in the flattened fields; they remain available in the raw `stackResponse`.
- `platform` is the top detected platform's name, or **`null` when nothing is detected**. An empty result is a normal answer, not an error: `platforms`, `analytics`, `libraries`, and `hosting` are simply empty arrays.
- `server` is a nested object (`{server, poweredBy, hosting}`); either header value may be `null`.
- **The failure shape is much smaller.** When the page cannot be fetched, the API returns `{ok: false, url, error, durationMs}`; when the page was reached but returned HTTP ≥ 400 it also carries `finalUrl` and `httpStatus`. The Format Result node treats every field as optional and emits `null` / `[]` for anything missing.

## Output shape

```json
{
  "url": "https://example.com",
  "ok": true,
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "platform": "WordPress",
  "platforms": ["WordPress"],
  "analytics": ["Google Analytics 4"],
  "libraries": [{ "name": "jQuery", "version": "3.7.1", "label": "jQuery@3.7.1" }],
  "server": "cloudflare",
  "poweredBy": null,
  "hosting": ["Cloudflare"],
  "summary": "https://example.com — platform: WordPress; analytics: Google Analytics 4; libraries: jQuery@3.7.1; hosting: Cloudflare.",
  "error": null,
  "stackResponse": { }
}
```

`stackResponse` is the full raw API response, untouched. When the API reports `ok: false`, `ok` is `false`, `error` carries the API's error text, the flattened fields are `null` / `[]`, and `summary` says the lookup failed.

## Cost per run

| Call | Price |
|---|---|
| `GET /stack` | US$0.02 |
| **Per run** | **US$0.02** |

Each webhook execution makes exactly one API call. With an API key the call counts against the key's monthly quota; the figure above is the underlying per-call price for reference.

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid key bypasses the x402 payment challenge on the Site Intel API and counts the call against that key's monthly quota instead of being paid per call at call time.

Coverage, stated carefully: the Site Intel source accepts the same `X-API-Key` mechanism, and the key gate covers `/stack`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for this API: if your key is not registered for Site Intel, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://site-intel-api.agentlogic.workers.dev`

## Notes and limits

- Detection is signal-based, from the page's server-rendered HTML and response headers (per the source). A stack that leaves none of the API's known signals is reported as no platform detected; that means "not detected", not "not used".
- This is a one-page lookup (the URL you send), not a whole-site crawl.
- `url` is required in the webhook body. Without it the API call fails and the execution fails at the **GET /stack** node; this template does not pre-validate the payload.
- This template does not retry failed API calls, store results, or deduplicate submissions.
