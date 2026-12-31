# Broken Link Audit — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. POST it a page URL, and it runs a one-shot broken-link audit of that page through Site Intel's `/links` route and returns the audit as the webhook response: counts, the broken (dead) links, and the redirecting links, each with its status code.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Site Intel: `GET https://site-intel-api.agentlogic.workers.dev/links?url=<page URL>`
3. Formats the response in a Code node into a report (counts + broken list + redirecting list + a plain-text `reportText`).
4. Responds to the webhook caller with the report, or with a clean failed shape when the audit itself could not run.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Why /links here, when Site Intel Snapshot avoids it

The Site Intel Snapshot template deliberately does **not** use `/links`: it is a daily change monitor, and per-link status codes can be transient — one flaky probe would fire a change alert. This template is the opposite shape: a **one-shot, on-demand audit** that a human (or a calling workflow) explicitly asked for, whose whole output is the link report. Transient statuses are the caller's to interpret here, and the honest-notes section below says how. Do not turn this template into a scheduled change monitor without accepting that caveat.

## Import and set up

1. In n8n, import `broken-link-audit.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `broken-link-audit` on your n8n instance.

## What it does, step by step

1. **Webhook — Broken Link Audit** starts the run (POST, path `broken-link-audit`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build Links Query** reads `url` from the payload and builds the query string. A missing `url` stops the execution here with a clear error, before any paid call.
4. **GET /links** calls the API with the `X-API-Key` header taken from Config. The node is set to **continue on error** (`onError: continueRegularOutput`), so an API error body (for example the 400 for a refused URL) reaches the formatter instead of killing the execution, and the caller still gets a structured response.
5. **Format Report** keys the branch on the API's own `ok` field. On `ok: true` it builds the report (below); on anything else it builds the failed shape carrying the API's `error` text.
6. **Audit OK?** branches on `decision`:
   - True branch — **Report Output** shapes the response, then **Respond — Report** returns it.
   - False branch — **Failed Output** shapes the response, then **Respond — Failed** returns it.

## Webhook payload

Method: `POST`
Path: `broken-link-audit`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `url` | Yes | The page to audit. Sent to the API as the required `url` query parameter. http and https only; SSRF-screened targets are refused by the API before any fetch. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/broken-link-audit" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com"
  }'
```

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the `/links` call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. See the coverage caveat under "API-key auth". |

## How the API call is built

The **Build Links Query** Code node builds the query string with `url` from the webhook body. The **GET /links** HTTP Request node then calls:

```text
https://site-intel-api.agentlogic.workers.dev/links?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

How the check works, from the API source (`src/intel.js`, `linkCheck`): the API fetches the page, collects its `<a href>` links (deduplicated, fragments stripped; anchor-only, unparseable, and non-http(s) hrefs such as `mailto:` are counted in `linksSkipped`), and probes at most **10** of them (`LINK_CHECK_CAP`). Each probe is a HEAD request, with one GET retry when the server refuses HEAD (405 or 501), and the total probe budget is capped at 12 (`LINK_CHECK_MAX_PROBES`) — so `linksChecked` can come back below 10 on HEAD-refusing pages, with `truncated: true`. A link is reported **dead** when its probe returns no status (network failure) or a status of 400 or above, and **redirecting** on a 3xx status. 2xx links are counted in `okCount` only; they are not listed.

The API response shape, exactly as the source returns it on success:

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "linksFound": 23,
  "linksSkipped": 4,
  "linksChecked": 10,
  "cap": 10,
  "truncated": true,
  "okCount": 7,
  "dead": [
    { "url": "https://example.com/old-page", "status": 404, "location": null },
    { "url": "https://other.example/gone", "status": null, "error": "fetch failed" }
  ],
  "redirecting": [
    { "url": "http://example.com/legacy", "status": 301, "location": "https://example.com/legacy" }
  ],
  "durationMs": 1234
}
```

Per-link entries are `{url, status, location}` with `location` set on redirects and `null` otherwise; a probe that failed outright has `status: null` and an `error` string instead. (`error` is present only when the probe failed; `location` may be absent on such entries in practice — the formatter treats both defensively.)

Failure shapes: if the page itself cannot be fetched, or answers HTTP 400 or above, the API still answers HTTP 200 with `{ok: false, url, finalUrl, httpStatus, error, durationMs}` (the fetch-failure variant omits `finalUrl`/`httpStatus`). A missing `url` parameter, or a URL the SSRF guard refuses, answers HTTP 400 with `{ok: false, error}`. There are no `dead`/`redirecting` fields in either failure shape — `ok` is the signal, and this workflow's branch is built on it.

## Response shapes

Report branch — **Respond — Report** returns:

```json
{
  "ok": true,
  "auditType": "broken-link-audit",
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "summary": {
    "linksFound": 23,
    "linksSkipped": 4,
    "linksChecked": 10,
    "cap": 10,
    "truncated": true,
    "okCount": 7,
    "brokenCount": 2,
    "redirectingCount": 1
  },
  "broken": [ "...the API's dead array, unchanged..." ],
  "redirecting": [ "...the API's redirecting array, unchanged..." ],
  "reportText": "Broken link audit for https://example.com/\nLinks found: 23 | checked: 10 of cap 10 (truncated) | OK: 7 | broken: 2 | redirecting: 1 | skipped (anchors / non-http): 4\n\nBroken links (2):\n- https://example.com/old-page -> HTTP 404\n- https://other.example/gone -> no response (fetch failed)\n\nRedirecting links (1):\n- http://example.com/legacy -> HTTP 301 -> https://example.com/legacy"
}
```

The workflow renames the API's `dead` array to `broken` in its own output and adds the two counts; the per-link entries themselves are passed through unchanged. The full raw `/links` response is also carried on the **Format Report** output as `linksResponse`, if you want to extend the workflow to log or forward it.

Failed branch — **Respond — Failed** returns:

```json
{ "ok": false, "auditType": "broken-link-audit", "url": "https://example.com", "finalUrl": null, "httpStatus": 404, "error": "Site returned HTTP 404", "reportText": "Broken link audit FAILED for https://example.com: Site returned HTTP 404" }
```

## Cost per run

US$0.01 per `/links` call. Each webhook execution makes one `/links` call, so each audit costs **US$0.01**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid key bypasses the x402 payment challenge on the Site Intel API, and calls count against that key's monthly quota instead of being paid per call at call time.

Coverage, stated carefully: the Site Intel source accepts the same `X-API-Key` mechanism, and the key gate covers `/links`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for Site Intel: if your key is not registered for this API, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://site-intel-api.agentlogic.workers.dev`

Endpoint used:

- `GET /links?url=<url>` — broken-link check of one page (`{ok, url, finalUrl, httpStatus, linksFound, linksSkipped, linksChecked, cap, truncated, okCount, dead, redirecting, durationMs}`, plus `error` on failure).

## Notes and limits

- **At most 10 links per call.** The cap is a hard API limit (`LINK_CHECK_CAP = 10`, cut down from an original 50 because of the hosting platform's per-invocation subrequest limit, per the source comment). A page with more links returns `truncated: true` and only the first 10 unique links (in page order) are checked. There is no pagination parameter; auditing the rest of a large page means auditing other pages of the site in separate calls.
- **Per-link statuses can be transient.** A link reported dead with `status: null` failed to answer a single probe at audit time (timeout, connection reset, a host that refuses HEAD requests from unfamiliar clients); a 5xx can be a momentary outage. Re-run the audit before treating any single result as permanent, and treat `status: null` entries as "did not respond" rather than proven-dead. This is exactly why the Site Intel Snapshot template does not monitor `/links` for changes.
- **HEAD-based probing.** Servers that answer HEAD differently from GET (beyond the 405/501 retry the API performs) can be misreported in either direction.
- **One page per call.** The audit covers the links found on the one page you send, internal and external together. It is not a site crawl.
- **Redirects are listed, not judged.** A 3xx link is reported with its `location`; permanent moves (301/308) are usually worth updating, temporary ones (302/307) often are not — that call is yours.
- **A missing `url` in the webhook body fails the execution** in **Build Links Query**, before any paid call. An invalid or refused URL reaches the API and comes back through the failed branch with the API's error text.
- This template does not retry failed API calls, cache results, or deduplicate submissions. Add those nodes yourself if your process needs them.
