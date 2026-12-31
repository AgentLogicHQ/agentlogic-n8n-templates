# AI Visibility Report — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. POST it a site URL, and it runs a one-shot AI-visibility (AI-readiness) audit of that site through Site Intel's `/ai-visibility` route and returns the full report as the webhook response: scaled score and band, per-section totals, the scored gaps, and the criteria that were not checked, with reasons.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Site Intel: `GET https://site-intel-api.agentlogic.workers.dev/ai-visibility?url=<site URL>` (plus optional caller inputs, below).
3. Formats the response in a Code node into a report object (score block, sections, gaps, not-checked list, plain-text `reportText`).
4. Responds to the webhook caller with the report, or with a clean failed shape when the audit itself could not run.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `ai-visibility-report.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `ai-visibility-report` on your n8n instance.

## What it does, step by step

1. **Webhook — AI Visibility Report** starts the run (POST, path `ai-visibility-report`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build AI Visibility Query** reads `url` (required) and the optional `name`, `city`, and `services` fields from the payload and builds the query string, sending each optional field only when non-empty. A missing `url` stops the execution here with a clear error, before any paid call.
4. **GET /ai-visibility** calls the API with the `X-API-Key` header taken from Config, with a 60-second node timeout (this route fetches several pages; see the fetch bound below). The node is set to **continue on error** (`onError: continueRegularOutput`), so an API error body (for example the 400 for a refused URL) reaches the formatter instead of killing the execution, and the caller still gets a structured response.
5. **Format Report** keys the branch on the API's own `ok` field. On `ok: true` it builds the report (below), reading the score from the response's `audit` block; on anything else it builds the failed shape carrying the API's `error` text.
6. **Report OK?** branches on `decision`:
   - True branch — **Report Output** shapes the response, then **Respond — Report** returns it.
   - False branch — **Failed Output** shapes the response, then **Respond — Failed** returns it.

## Webhook payload

Method: `POST`
Path: `ai-visibility-report`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `url` | Yes | The site to audit (its homepage URL). Sent to the API as the required `url` query parameter. http and https only; SSRF-screened targets are refused by the API before any fetch. |
| `name` | No | Business name. Sent only when non-empty. Per the API's OpenAPI document, it enables criterion F2. |
| `city` | No | City. Sent only when non-empty. Enables criterion D4. |
| `services` | No | Comma-separated core services, e.g. `"drain cleaning, water heaters"`. Sent only when non-empty, as-is (the API splits the comma-separated string itself). Enables criterion D2. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/ai-visibility-report" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "name": "Example Plumbing",
    "city": "Vernon",
    "services": "drain cleaning, water heaters"
  }'
```

Sending the optional fields when you know them raises coverage: the criteria they enable move from `notChecked` into the scored set.

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the `/ai-visibility` call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. See the coverage caveat under "API-key auth". |

## How the API call is built

The **Build AI Visibility Query** Code node builds the query string: `url` always, and `name` / `city` / `services` only when non-empty. The **GET /ai-visibility** HTTP Request node then calls:

```text
https://site-intel-api.agentlogic.workers.dev/ai-visibility?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

How the audit works, from the API source (`src/intel.js`, `aiVisibilityAudit`): a 100-point rubric of 31 criteria (sections A–G). Only criteria verifiable from the target's own public website, robots.txt, and sitemap are scored — including a section G of agent-readability checks (whether a declared agent user-agent can reach the homepage and key action pages, find structured prices, and use plain links/forms). Everything else (Google Business Profile facts, reviews, directory citations, curated-list mentions) is returned in `notChecked` with a per-criterion reason and is **excluded from the score denominator**. The response therefore always reports the score four ways together: `earned`, `checkedMaximum`, `scaledScore` (earned rescaled to 100 over the checked criteria only), and `coveragePct` (checked maximum as a percentage of the full 100). The band is derived from `scaledScore`: 80+ "Strong readiness", 60+ "Workable", 40+ "Weak", below 40 "Invisible risk".

Fetches are bounded, and the response's `fetchCap` says exactly what happened: the homepage, robots.txt, and sitemap.xml, plus at most 4 same-origin service/FAQ/about/contact pages discovered from homepage links, plus at most 3 agent fetches (homepage parity plus at most 2 key action pages) under a declared agent user-agent. Agent-readability checks read server-rendered HTML only, with no JavaScript execution.

The API response shape, as the source returns it on success (abridged — `criteria` and `sections` are large):

```json
{
  "ok": true,
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "business": { "url": "https://example.com", "name": "Example Plumbing", "city": "Vernon", "services": ["drain cleaning", "water heaters"] },
  "score": { "earned": 23, "checkedMax": 41, "scaled": 56.1, "coveragePct": 41, "band": "Weak" },
  "audit": { "earned": 23, "checkedMaximum": 41, "checkedMax": 41, "totalMaximum": 100, "totalMax": 100, "scaledScore": 56.1, "scaled": 56.1, "coveragePct": 41, "band": "Weak" },
  "sections": { "A": { "earned": 0, "checkedMaximum": 0, "totalMaximum": 22, "scaled": 0, "coveragePct": 0, "notChecked": ["A1", "A2", "A3", "A4", "A5", "A6"] } },
  "criteria": [ { "id": "C1", "section": "C", "label": "NAP identical everywhere on the business own website", "max": 4, "earned": 4, "status": "scored", "evidence": "..." } ],
  "notChecked": [ { "id": "A1", "label": "GBP exists and is reachable from public search or Maps link", "max": 5, "reason": "Google Business Profile facts cannot be verified from the target's own website; GBP lookup is outside this route's website-only scope." } ],
  "gaps": [ { "id": "D1", "label": "...", "earned": 1, "max": 3, "evidence": "..." } ],
  "limits": [ "Readiness signals only: this audit scores signals research links to AI visibility. It is not a ranking guarantee..." ],
  "agentReadability": { "declaredAgentUserAgent": "...", "baselineUserAgent": "...", "homepageParity": null, "keyActionTargets": [], "structuredPrice": {}, "plainActions": {}, "robotsAgentRules": {} },
  "fetchCap": { "pagesFetched": 6, "maxAdditionalPages": 4, "agentPagesFetched": 2, "maxAgentPages": 3, "agentPagesSkipped": 0, "note": "..." },
  "durationMs": 4321
}
```

Scored criteria entries are `{id, section, label, max, earned, status: "scored", evidence}`; not-checked entries in `criteria` carry `earned: null`, `status: "not_checked"`, and a `reason`. `gaps` is the scored-but-below-full-marks subset (`{id, label, earned, max, evidence}`). The source returns the score under several alias spellings (`score.*` uses `checkedMax`/`scaled`; `audit.*` uses `checkedMaximum`/`scaledScore`; both also appear at the top level). This workflow's report normalizes on the `audit` spellings — `checkedMaximum`, `scaledScore` — and falls back to the top-level aliases if `audit` is absent.

Failure shapes: if the site cannot be fetched, or answers HTTP 400 or above, the API still answers HTTP 200 with `{ok: false, url, finalUrl, httpStatus, error, durationMs}` (the fetch-failure variant omits `finalUrl`/`httpStatus`). A missing `url` parameter, or a URL the SSRF guard refuses, answers HTTP 400 with `{ok: false, error}`. There are no score fields in either failure shape — `ok` is the signal, and this workflow's branch is built on it.

## Response shapes

Report branch — **Respond — Report** returns:

```json
{
  "ok": true,
  "reportType": "ai-visibility-report",
  "url": "https://example.com",
  "finalUrl": "https://example.com/",
  "httpStatus": 200,
  "business": { "url": "https://example.com", "name": "Example Plumbing", "city": "Vernon", "services": ["drain cleaning", "water heaters"] },
  "score": { "earned": 23, "checkedMaximum": 41, "totalMaximum": 100, "scaledScore": 56.1, "coveragePct": 41, "band": "Weak" },
  "sections": { "...per-section totals A-G, as returned..." },
  "gaps": [ "...scored criteria below full marks, as returned..." ],
  "notChecked": [ "...not-checked criteria with reasons, as returned..." ],
  "limits": [ "...the API's own limits statements, as returned..." ],
  "fetchCap": { "...fetch bound and counts, as returned..." },
  "reportText": "AI visibility report for https://example.com/\nScore: 56.1/100 scaled | earned 23 of 41 checked points | rubric total 100 | coverage 41% | band: Weak\n\nGaps (scored, below full marks) (3):\n- D1 ...: 1/3 | ...\n\nNot checked (outside the website-only scope of this route) (14):\n- A1 GBP exists and is reachable from public search or Maps link: Google Business Profile facts cannot be verified from the target's own website..."
}
```

The per-criterion `criteria` array is not repeated in the webhook response (the report carries `gaps` and `notChecked`, which are derived from it); the full raw `/ai-visibility` response, criteria included, is carried on the **Format Report** output as `aiVisibilityResponse`, if you want to extend the workflow to log or forward it.

Failed branch — **Respond — Failed** returns:

```json
{ "ok": false, "reportType": "ai-visibility-report", "url": "https://example.com", "finalUrl": null, "httpStatus": 404, "error": "Site returned HTTP 404", "reportText": "AI visibility report FAILED for https://example.com: Site returned HTTP 404" }
```

## Cost per run

US$0.05 per `/ai-visibility` call. Each webhook execution makes one `/ai-visibility` call, so each report costs **US$0.05**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid key bypasses the x402 payment challenge on the Site Intel API, and calls count against that key's monthly quota instead of being paid per call at call time.

Coverage, stated carefully: the Site Intel source accepts the same `X-API-Key` mechanism, and the key gate covers `/ai-visibility`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for Site Intel: if your key is not registered for this API, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://site-intel-api.agentlogic.workers.dev`

Endpoint used:

- `GET /ai-visibility?url=<url>[&name=<name>][&city=<city>][&services=<a,b>]` — AI visibility and agent-readability audit (`{ok, url, finalUrl, httpStatus, business, score, audit, sections, criteria, notChecked, gaps, limits, agentReadability, fetchCap, durationMs}`, plus `error` on failure).

## Notes and limits

- **Read the scaled score together with coverage, never alone.** A site can score 90 scaled on 30% coverage: the unchecked 70 points (GBP, reviews, directories) are where much of real AI visibility is decided, and this route does not check them. The API's own `limits` statements are included in every report for exactly this reason; the first one reads, in part: "Readiness signals only: this audit scores signals research links to AI visibility. It is not a ranking guarantee, and fixing a signal does not prove a business will be named in any given AI answer. GBP and reviews are not checked in v1."
- **Server-rendered HTML only.** The audit fetches pages without executing JavaScript. Content that appears only after client-side rendering is reported as not present in server-rendered content — which is itself one of the signals being measured (declared agents and many crawlers read the same way), but it means a heavily client-rendered site will score on its shell, not on what a human visitor eventually sees.
- **Bounded fetch.** At most 4 extra same-origin pages beyond the homepage/robots/sitemap, and at most 3 agent fetches. A large site is sampled, not crawled; `fetchCap` in the report states the actual counts for the run.
- **Optional inputs change the denominator.** Sending `name`, `city`, or `services` enables criteria F2, D4, and D2 respectively, moving them from `notChecked` into the scored set. Two reports for the same site with different optional inputs are not directly comparable.
- **One-shot report, not a monitor.** Scores move when the site changes; nothing here stores history or alerts on change. Re-run on demand and compare reports yourself if you need a trend.
- **A missing `url` in the webhook body fails the execution** in **Build AI Visibility Query**, before any paid call. An invalid or refused URL reaches the API and comes back through the failed branch with the API's error text.
- This template does not retry failed API calls, cache results, or deduplicate submissions. Add those nodes yourself if your process needs them.
