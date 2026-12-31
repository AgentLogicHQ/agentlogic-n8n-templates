# SEO Report — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. POST a website URL to its webhook and it runs a one-shot SEO audit of that page, then returns the formatted report as the webhook response: score, title and description, canonical, heading structure, image alt coverage, sitemap / robots.txt status, and the full issue list.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook with a JSON body carrying `url`.
2. Calls Site Intel `GET /seo` for that URL.
3. Formats the response in a Code node into a flat, caller-friendly report (with the full raw response carried alongside).
4. Responds to the webhook caller with that JSON.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Nodes

| Node | Type | What it does |
|---|---|---|
| Webhook — SEO Report | Webhook (POST, path `seo-report`, response mode: response node) | Entry point. Expects JSON body `{ "url": "https://example.com" }`. |
| Config — EDIT ME | Set | Holds `apiKey`; merges it with the incoming webhook body. |
| GET /seo | HTTP Request | `GET https://site-intel-api.agentlogic.workers.dev/seo?url=<url-encoded url>` with the `X-API-Key` header. |
| Format Report | Code | Flattens the `/seo` response into the report shape below; builds the one-line `summary`. |
| Respond to Webhook | Respond to Webhook | Returns the Format Report JSON to the caller. |

## Import and set up

1. In n8n, import `seo-report.json`.
2. Open the **Config — EDIT ME** node and set the one setting below.
3. Activate the workflow.
4. POST to the webhook path `seo-report` on your n8n instance:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/seo-report" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com" }'
```

## Webhook payload

Method: `POST` · Path: `seo-report` · Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `url` | Yes | The page to audit. Sent to the API as the required `url` query parameter. |

## Config fields

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Sent on the API call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

The Config node merges this setting with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use `url` and `apiKey` together.

## How the API call is built

The **GET /seo** node calls:

```text
https://site-intel-api.agentlogic.workers.dev/seo?url=<url-encoded url>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

## Response shape from the API (from source)

From the Site Intel source (`src/intel.js`, `seoAudit`), a successful `/seo` call returns:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "title": { "present": true, "text": "Example", "length": 7 },
  "description": { "present": true, "text": "...", "length": 120 },
  "canonical": "https://example.com/",
  "robotsMeta": null,
  "viewport": true,
  "openGraph": { "title": "...", "description": "...", "image": "...", "type": "...", "url": "..." },
  "twitterCard": "summary",
  "headings": { "counts": { "h1": 1, "h2": 3, "h3": 0, "h4": 0, "h5": 0, "h6": 0 }, "h1Count": 1, "h1Texts": ["..."], "outline": [{ "level": 1, "text": "..." }] },
  "images": { "total": 4, "withAlt": 3, "withoutAlt": 1, "altCoveragePct": 75 },
  "sitemap": { "present": true, "url": "https://example.com/sitemap.xml", "status": 200 },
  "robotsTxt": { "present": true, "url": "https://example.com/robots.txt", "status": 200, "referencesSitemap": true },
  "issues": [{ "type": "images-missing-alt", "severity": "low", "summary": "1 of 4 images have no alt text" }],
  "score": 97,
  "durationMs": 0
}
```

Two source facts shape this template:

- **`title` and `description` are objects** (`{present, text, length}`), not plain strings. The Format Report node reads `.text` and `.length` and flattens them to `title` / `titleLength` and `description` / `descriptionLength` in the output.
- **The failure shape is much smaller.** When the page cannot be fetched, the API returns `{ok: false, url, error, durationMs}`; when the page was reached but returned HTTP ≥ 400 it also carries `finalUrl` and `httpStatus`. Every other field is absent, so the Format Report node treats every field as optional and emits `null` (or `[]` for `h1Texts` / `issues`) for anything missing.

## Output shape

```json
{
  "url": "https://example.com",
  "ok": true,
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "title": "Example",
  "titleLength": 7,
  "description": "...",
  "descriptionLength": 120,
  "canonical": "https://example.com/",
  "robotsMeta": null,
  "viewport": true,
  "openGraph": { },
  "twitterCard": "summary",
  "headings": { },
  "h1Count": 1,
  "h1Texts": ["..."],
  "images": { },
  "sitemap": { },
  "robotsTxt": { },
  "issues": [{ "type": "...", "severity": "low", "summary": "..." }],
  "issueCount": 1,
  "score": 97,
  "summary": "https://example.com scored 97/100 with 1 SEO issue(s): [low] 1 of 4 images have no alt text",
  "error": null,
  "seoResponse": { }
}
```

`seoResponse` is the full raw API response, untouched, if you want fields this template does not flatten. When the API reports `ok: false`, `ok` is `false`, `error` carries the API's error text, the flattened fields are `null`, and `summary` says the report failed.

## Cost per run

| Call | Price |
|---|---|
| `GET /seo` | US$0.05 |
| **Per run** | **US$0.05** |

Each webhook execution makes exactly one API call. With an API key the call counts against the key's monthly quota; the figure above is the underlying per-call price for reference.

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid key bypasses the x402 payment challenge on the Site Intel API and counts the call against that key's monthly quota instead of being paid per call at call time.

Coverage, stated carefully: the Site Intel source accepts the same `X-API-Key` mechanism, and the key gate covers `/seo`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for this API: if your key is not registered for Site Intel, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://site-intel-api.agentlogic.workers.dev`

## Notes and limits

- This is a one-shot report for **one page** (the URL you send), not a whole-site crawl. The sitemap and robots.txt probes are made at the site origin of the final URL, per the source.
- `url` is required in the webhook body. Without it the API call fails and the execution fails at the **GET /seo** node; this template does not pre-validate the payload.
- The score is the API's own 100-minus-penalties figure over its fixed issue checks (title, description, canonical, robots meta, Open Graph, headings, image alt, sitemap, robots.txt). It is a checklist score, not a ranking prediction.
- This template does not retry failed API calls, store results, or deduplicate submissions.
