# AgentLogic — Structured Page Extractor (n8n template)

Webhook-triggered Fetch + Extract: POST a URL and the workflow returns the page's structured JSON from the `/extract` route. If a forward endpoint is supplied — in the payload or as a Config default — the extracted JSON is POSTed there instead, and the webhook answers with a small forward receipt.

**Status: STAGED (Dec 31, 2026).** Built and validated locally (JSON parse, connection integrity, code syntax, mocked logic simulations). Not published anywhere yet, and not yet imported into a live n8n instance.

## What it does

- Listens on a webhook (POST, path `structured-page-extract`).
- Calls `GET /extract?url=<payload url>` on the Fetch + Extract API.
- Rebuilds the response as a clean structured object (title, description, language, headings, content text, links, contact, structured data, token budget, word count).
- Branches on whether a forward URL is set:
  - **Not set** → the extracted JSON is the webhook response.
  - **Set** → the extracted JSON is POSTed to the forward URL as its request body, and the webhook response is a receipt: `{ "forwarded": true, "forwardUrl": "...", "url": "...", "title": "...", "forwardResponse": { ... } }`.

## Import and set up

1. Import `structured-page-extractor.json` into n8n.
2. Open **Config — EDIT ME**: replace `al1_REPLACE_ME` with your own API key; optionally set `defaultForwardUrl`.
3. Activate the workflow, then POST to the webhook URL n8n shows on the Webhook node.

## What it does, step by step

1. **Webhook — Extract Page** receives the POST (response mode: response node, so the workflow decides what the caller gets).
2. **Config — EDIT ME** (Set, include-other-fields on) adds `apiKey` and `defaultForwardUrl` to the item without dropping the payload.
3. **Prepare Request** (Code) reads the payload (from `body` when present, else the item itself), requires a `url` string, and resolves the per-call `forwardUrl` from the payload.
4. **GET /extract** (HTTP Request) calls the Fetch + Extract API with the `X-API-Key` header.
5. **Build Result** (Code) normalizes the `/extract` response into the `extracted` object (with the source's defaults for missing fields) and resolves the effective forward URL: **payload `forwardUrl` first, Config `defaultForwardUrl` second**; empty in both means not set.
6. **Forward Set?** (IF) branches on `shouldForward`:
   - True → **Forward Extracted JSON** (HTTP POST, body = the extracted JSON) → **Build Forward Receipt** (Code, reads the extracted fields back from Build Result) → **Respond — Forward Receipt**.
   - False → **Respond — Extracted JSON** returns the `extracted` object directly.

## Webhook payload

```json
{ "url": "https://example.com/page" }
```

Optional per-call forward:

```json
{ "url": "https://example.com/page", "forwardUrl": "https://your-endpoint.example/ingest" }
```

A payload without a `url` string fails in Prepare Request with an explicit error; nothing is called and nothing is charged.

## Config fields

| Field | Type | Meaning |
|---|---|---|
| `apiKey` | string | Your AgentLogic API key. Placeholder ships as `al1_REPLACE_ME`. Sent as the `X-API-Key` header on the `/extract` call only (never forwarded to your endpoint). |
| `defaultForwardUrl` | string | Optional default forward endpoint, used when the payload carries no `forwardUrl`. Ships empty = return-mode. |

## How the API call is built

```
GET https://fetch-extract-api.agentlogic.workers.dev/extract?url=<urlencoded payload url>
Header: X-API-Key: <apiKey from Config>
```

`/extract` is a GET route with a single `url` query parameter (source: `worker.js` in fetch-extract-api). There is no POST variant and no options parameter — extraction depth, headings, and link sets are not configurable per call.

## Response shape (from source)

`GET /extract` returns (schema in `worker.js`, fields from `extractPage` in `core.js`):

```json
{
  "ok": true,
  "url": "https://example.com/page",
  "finalUrl": "https://example.com/page",
  "httpStatus": 200,
  "title": "...",
  "description": "...",
  "language": "en",
  "headings": [{ "level": 1, "text": "..." }],
  "contentText": "...",
  "links": { "internal": ["..."], "external": ["..."] },
  "contact": { "emails": ["..."], "forms": [] },
  "structuredData": [],
  "tokenBudget": { "usefulTokens": 0, "rawPageTokens": 0, "savedTokens": 0, "savedPercent": 0, "estimateMethod": "...", "label": "..." },
  "wordCount": 0,
  "durationMs": 123
}
```

On a failed fetch the route still answers with this shape: `ok: false`, an `error` string, null title/content fields, empty arrays, and a token budget built from the raw body. Build Result passes that through faithfully (including `error`) rather than failing the webhook — in forward mode the failure object is what gets forwarded, so a downstream consumer can see the extraction failed and why.

## Cost per call

`/extract` is priced at **US$0.005 per call** (source: `priceExtract` default `"$0.005"` in fetch-extract-api `worker.js`).

- Return mode: **US$0.005 per webhook call**.
- Forward mode: still **US$0.005** — the forward POST goes to your own endpoint and is not an AgentLogic call.

With an API key, calls count against the key's monthly quota instead of a per-call x402 payment.

## API-key auth

The `/extract` call sends `X-API-Key: <apiKey>` from Config. A valid key bypasses the per-call x402 payment challenge (USDC on Base) and counts against the key's monthly quota. An invalid, revoked, or expired key returns 401; an over-quota key returns 429. The shipped placeholder is exactly `al1_REPLACE_ME` — replace it after importing; never commit a real key into a shared workflow file. The key is **not** included in the forwarded JSON or in either webhook response.

## Notes and limits

- **Both modes are first-class.** Return mode suits callers that want the data synchronously; forward mode suits fire-and-forget pipelines where the caller only needs confirmation that the extracted JSON was delivered. The branch is decided per call, so one workflow serves both.
- **Forward delivery is not retried by this template.** If the forward endpoint is down, the Forward Extracted JSON node errors and the webhook call fails — the caller sees the failure rather than a false receipt. Add n8n retry settings on that node if your endpoint is flaky.
- **`forwardResponse` is whatever your endpoint returns.** Build Forward Receipt passes it through verbatim; an endpoint that returns no JSON yields an empty object there.
- **Full text can be large.** `contentText` is the page's full extracted text and is included in both the response and the forward body — that is the point of structured extraction, but size your downstream payload limits accordingly.
- **No scheduling.** This template is webhook-only by design; for scheduled extraction over a URL list, see the Headline Digest template, and for change detection, the Web Page Change Monitor.
- Core n8n nodes only (Webhook, Set, Code, HTTP Request, IF, Respond to Webhook, Sticky Note). No custom or community packages.
