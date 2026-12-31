# AgentLogic — Site Content Archiver (n8n template)

A staged, importable n8n workflow template. It is **not published or deployed** — import the JSON into your own n8n instance, fill in the Config node, and activate it yourself.

File: `site-content-archiver.json`

Uses core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, IF, NoOp, Sticky Note). No custom or community packages, and no credentials are embedded in the workflow.

## What it does

Once a day (default schedule), the workflow archives every page in Config: it extracts each page's text through the AgentLogic Fetch + Extract API and POSTs the extracted text to **your own** archive endpoint, one POST per page, stamped with the run date:

1. **Schedule Trigger — Daily** starts the run (default 03:00 in your n8n instance's timezone).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Split URLs** (Code) splits the `urls` list (comma- or newline-separated) into one item per page URL and stamps every item with `archivedAt` (full ISO timestamp) and `archiveDate` (the `YYYY-MM-DD` date part).
4. **Extract Page** (HTTP Request) calls `GET /extract?url=<page URL>` once per URL. n8n runs the HTTP node once per incoming item automatically. The node is set to **continue on error** (`onError: continueRegularOutput`), so one bad page cannot fail the run.
5. **Build Archive Payloads** (Code, runs once for all items) classifies each extraction. A success becomes an archive `payload`; a failure becomes a `failure` record with the reason (see "Failed pages" below). Every output item carries `shouldArchive` plus the run's date stamps.
6. **Extraction OK?** (IF) routes on `shouldArchive`:
   - True → **Archive Page** (HTTP Request) POSTs the payload as JSON to your `archiveEndpointUrl`. This node is also set to continue on error, so a failing archive endpoint cannot fail the run either.
   - False → **Skip — Failed Extraction** (NoOp). The failed page is listed, with its error, in the **Build Archive Payloads** output for that run.

There is no baseline and no change detection: every run archives the current text of every configured page, whether or not it changed since the last run. For change alerts on a single page instead, see the Web Page Change Monitor template; for a daily headline digest instead of an archive, see the Headline Digest template.

## Import and set up

1. In n8n, import `site-content-archiver.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your archive endpoint exists and accepts the payload shape below (see "Archive payload").
4. Run it once manually and confirm one POST arrives per configured page, then activate the workflow.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. The same key covers Chain Data and Fetch + Extract. |
| `urls` | Page URLs to archive, comma- or newline-separated, e.g. `https://example.com/, https://example.com/pricing`. One `/extract` call and one archive POST per URL. Ships with two example.com placeholders — replace them. Avoid commas inside a URL itself (a query string containing a literal comma would be read as a separator); percent-encode it as `%2C`. |
| `archiveEndpointUrl` | Full URL of **your** archive endpoint. It receives one POST per successfully extracted page. Ships as `https://REPLACE_ME/archive` — replace it. This endpoint is yours, not an AgentLogic service; the template does not prescribe what it does with the payload. |
| `archiveApiKey` | Optional. If your archive endpoint expects a bearer credential, put it here; it is sent as `Authorization: Bearer <archiveApiKey>` on each archive POST. Leave it empty if your endpoint needs no auth — the header is then sent with an empty value, which endpoints that do not require auth ignore. This is a credential for your own endpoint, unrelated to the AgentLogic `apiKey`. |

Note on list format: the existing AgentLogic templates store lists in Config as comma-separated strings (see Token Profile Screener and Headline Digest), and the split Code nodes turn them into per-item work. That convention is kept here; newlines are also accepted as separators because URLs are long.

## Archive payload

One POST per successfully extracted page, to `archiveEndpointUrl`, with a JSON body built from the `/extract` response plus the run's date stamps:

```json
{
  "url": "https://example.com/pricing",
  "finalUrl": "https://example.com/pricing",
  "title": "Pricing",
  "httpStatus": 200,
  "wordCount": 812,
  "contentText": "The page's full extracted text...",
  "archivedAt": "2026-12-31T10:00:00.000Z",
  "archiveDate": "2026-12-31"
}
```

- `url` is the URL the API was asked to extract; `finalUrl` is where it ended after redirects (`null` if the API did not return one).
- `title`, `httpStatus`, and `wordCount` are copied from the `/extract` response and are `null` when the API did not return them.
- `contentText` is the API's cleaned extracted text, in full — it is not truncated or summarized anywhere in this workflow.
- `archivedAt` / `archiveDate` are stamped once per run by **Split URLs**, so every page archived in the same run carries the same timestamp and date.

If `archiveApiKey` is set, the POST also carries `Authorization: Bearer <archiveApiKey>`.

## API-key auth

Every AgentLogic API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config (each split item carries it into its HTTP node). A valid AgentLogic API key bypasses the x402 payment challenge on the Fetch + Extract API, and calls count against that key's monthly quota instead of being paid per call at call time. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by the extraction calls: `https://fetch-extract-api.agentlogic.workers.dev`

Endpoint used:

- `GET /extract?url=<url-encoded page URL>` — structured extraction of the page. Method is **GET** with the page URL as the `url` query parameter (the API defines `/extract` as a GET route; the workflow URL-encodes via n8n's query-parameter handling). Response: `{ok, url, finalUrl, httpStatus, title, description, language, headings, contentText, links: {internal, external}, contact: {emails, forms}, structuredData, tokenBudget, wordCount, error, durationMs}`. The archiver uses `url`, `finalUrl`, `title`, `httpStatus`, `wordCount`, and `contentText`. On a failed fetch the API still answers with `ok: false`, an `error` note, and `contentText: null`; refused URLs answer HTTP 400 with `{ok: false, error}`.

The archive POST to your own endpoint does **not** carry the AgentLogic key — only the optional `Authorization: Bearer <archiveApiKey>` header described above.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /extract` (per URL) | US$0.005 |
| Archive POST to your own endpoint | No AgentLogic charge (it is your service) |

Formula: `URLs × US$0.005 = cost per run`.

Worked examples:

- 1 URL = **US$0.005 per run**.
- 10 URLs = **US$0.05 per run** — on the default daily schedule, US$0.05/day (about US$1.50 per 30 days).
- 50 URLs = **US$0.25 per run** (about US$7.50 per 30 days).

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference. Failed extracts still reach the API and can still count as calls, so do not point the template at pages you expect to fail every run.

## Failed pages

One bad page never fails the run, and a failed page is never archived:

- The **Extract Page** node carries `onError: continueRegularOutput`, so an HTTP-level failure (for example the API's 400 for a refused URL) produces an error item instead of stopping the workflow.
- **Build Archive Payloads** treats any of these as a failed extraction for that URL: `ok: false` in the response, an `error` field present, or `contentText` missing/empty. The item leaves with `shouldArchive: false` and a `failure: {url, error}` record, and the **Extraction OK?** IF routes it to the NoOp instead of the archive POST. The failures are listed in that node's output in the execution view.
- Responses are paired to source URLs by item order, because a failed extraction may return no URL fields at all; the payload builder takes the URL from the **Split URLs** item at the same position. Do not insert a node that reorders or drops items between those two nodes.
- The **Archive Page** node also continues on error: if your archive endpoint rejects a POST or is down, the run still completes and the remaining pages are still attempted. The failed POST is visible in that node's output for the run — the workflow does not retry it and does not alert you. If guaranteed delivery matters, have your archive endpoint log what it receives and reconcile against the run's **Build Archive Payloads** output.

## Notes and limits

- **Full text, every run.** The payload carries the complete `contentText`. Large pages make large POST bodies; make sure your archive endpoint accepts them.
- **Extracted text only.** The archive holds the API's cleaned `contentText`, not the raw HTML — layout, styling, and images without text are never archived.
- **Some pages will not extract.** Pages behind logins, paywalls, or heavy bot protection may fail to extract or return incomplete text. Those URLs are listed as failures in every run until the page becomes readable; nothing is archived for them.
- **No deduplication.** Identical content archived on consecutive days produces identical payloads (apart from the date stamps). Dedupe on your archive side if you need it.
- **One POST per page, in list order.** n8n processes the items in order; if you need a different grouping (for example one POST per run), restructure the **Build Archive Payloads** output yourself.
- **Node names are load-bearing.** The payload builder reads `$('Split URLs')` and `$('Config — EDIT ME')` by name. Do not rename them without updating the Code node to match.
- **Keep it inactive until Config is real.** With the placeholder key/endpoint in place, runs will fail or archive nothing — that is intentional. Fill in Config first, run it once manually, then activate.
