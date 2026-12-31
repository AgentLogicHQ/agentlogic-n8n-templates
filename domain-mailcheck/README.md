# Domain Mailcheck — n8n Template

An n8n workflow template for AgentLogic's Site Intel API. POST it a domain, and it checks that domain's email authentication setup from DNS — MX, SPF, DKIM, DMARC — through Site Intel's `/mailcheck` route, returning the verdicts as the webhook response.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Site Intel: `GET https://site-intel-api.agentlogic.workers.dev/mailcheck?domain=<domain>`
3. Formats the response in a Code node into plain-language verdicts (one per check), the API's issue list, and a plain-text `reportText`.
4. Responds to the webhook caller with the verdicts, or with a clean failed shape when the check itself could not run.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `domain-mailcheck.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `domain-mailcheck` on your n8n instance.

## What it does, step by step

1. **Webhook — Domain Mailcheck** starts the run (POST, path `domain-mailcheck`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build Mailcheck Query** reads `domain` from the payload (a `url` field is also accepted and passed through, because the API normalizes it — see below) and builds the query string. A payload with neither field stops the execution here with a clear error, before any paid call.
4. **GET /mailcheck** calls the API with the `X-API-Key` header taken from Config. The node is set to **continue on error** (`onError: continueRegularOutput`), so an API error body (for example the 400 for an invalid or refused domain) reaches the formatter instead of killing the execution, and the caller still gets a structured response.
5. **Format Verdicts** keys the branch on the API's own `ok` field. On `ok: true` it builds the verdicts (below); on anything else it builds the failed shape carrying the API's `error` text.
6. **Check OK?** branches on `decision`:
   - True branch — **Verdict Output** shapes the response, then **Respond — Verdicts** returns it.
   - False branch — **Failed Output** shapes the response, then **Respond — Failed** returns it.

## Webhook payload

Method: `POST`
Path: `domain-mailcheck`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `domain` | Yes | The domain to check, e.g. `example.com`. Sent to the API as the required `domain` query parameter. Per the API source (`normalizeDomain` in `src/intel.js`), a full URL on the domain is also accepted and its hostname is used; paths, ports, and trailing dots are stripped. |
| `url` | No | Accepted as a fallback when `domain` is absent, and forwarded as the `domain` parameter (the API normalizes it the same way). Prefer sending `domain`. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/domain-mailcheck" \
  -H "Content-Type: application/json" \
  -d '{
    "domain": "example.com"
  }'
```

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the `/mailcheck` call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. See the coverage caveat under "API-key auth". |

## How the API call is built

The **Build Mailcheck Query** Code node builds the query string with `domain` from the webhook body. The **GET /mailcheck** HTTP Request node then calls:

```text
https://site-intel-api.agentlogic.workers.dev/mailcheck?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

Note the parameter name: unlike the other Site Intel routes, `/mailcheck` is keyed by **`domain`**, not `url` (the API's route handler also accepts a `url` parameter as a fallback and normalizes it identically, but `domain` is the documented parameter and the one this workflow sends).

The check is DNS-only, from the API source (`src/intel.js`, `mailCheck`): MX records at the domain, TXT records at the domain (for SPF), TXT records at `_dmarc.<domain>` (for DMARC), and TXT records under 12 common DKIM selectors at `<selector>._domainkey.<domain>`. No mail is sent and no server is contacted.

The API response shape, exactly as the source returns it on success:

```json
{
  "ok": true,
  "domain": "example.com",
  "mx": { "present": true, "records": [{ "priority": 10, "exchange": "mail.example.com" }] },
  "spf": { "present": true, "record": "v=spf1 include:_spf.example.net -all", "allMechanism": "-all", "redirectTo": null },
  "dmarc": { "present": true, "record": "v=DMARC1; p=reject; rua=mailto:dmarc@example.com", "policy": "reject", "subdomainPolicy": null, "pct": null, "reportingUriPresent": true },
  "dkim": { "found": true, "selector": "google", "record": "v=DKIM1; k=rsa; p=...", "determinable": true, "probedSelectors": ["default", "google", "selector1", "selector2", "k1", "s1", "s2", "mail", "dkim", "smtp", "mandrill", "amazonses"] },
  "issues": [],
  "durationMs": 812
}
```

Field notes from the source: `spf` also carries `redirectTo` (the `redirect=` target, or `null`) alongside the `allMechanism`; a DKIM record longer than 300 characters is truncated with `...` in the response; `issues` entries are `{type, severity, summary}` with severity `high`, `medium`, or `low`. The issue types the source can raise are `no-mx` (high), `no-spf` (high), `spf-plus-all` (high), `no-dmarc` (medium), `dmarc-none` (medium), `spf-soft` (low), and `dkim-not-found` (low).

Failure shapes: an invalid domain (single label, bad characters, a blocked host such as `localhost`) or a DNS infrastructure failure answers HTTP 400 with `{ok: false, error}` — there is no partial verdict shape. A missing `domain` parameter answers HTTP 400 the same way. `ok` is the signal, and this workflow's branch is built on it.

## Response shapes

Verdict branch — **Respond — Verdicts** returns:

```json
{
  "ok": true,
  "checkType": "domain-mailcheck",
  "domain": "example.com",
  "verdicts": {
    "receivesMail": true,
    "mx": "present: mail.example.com (priority 10)",
    "spf": "present, ends -all",
    "dmarc": "present, policy p=reject, aggregate reporting URI present",
    "dkim": "found under selector \"google\""
  },
  "issues": [],
  "reportText": "Mail check for example.com\nMX: present: mail.example.com (priority 10)\nSPF: present, ends -all\nDMARC: present, policy p=reject, aggregate reporting URI present\nDKIM: found under selector \"google\"\n\nIssues: none"
}
```

The verdict strings are this workflow's plain-language rendering of the API fields: MX lists each record as `exchange (priority n)`; SPF reports its ending mechanism (and `redirect=` target when present); DMARC reports the `p=` policy, `sp=` subdomain policy and `pct=` when present, and whether an aggregate reporting URI (`rua=`) exists; DKIM reports the selector it was found under. The full raw `/mailcheck` response (including the raw SPF/DMARC/DKIM records) is also carried on the **Format Verdicts** output as `mailcheckResponse`, if you want to extend the workflow to log or forward it.

Failed branch — **Respond — Failed** returns:

```json
{ "ok": false, "checkType": "domain-mailcheck", "domain": "not-a-domain", "error": "domain refused: Invalid domain: not-a-domain", "reportText": "Mail check FAILED for not-a-domain: domain refused: Invalid domain: not-a-domain" }
```

## Cost per run

US$0.005 per `/mailcheck` call. Each webhook execution makes one `/mailcheck` call, so each check costs **US$0.005**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. Per the API source (`src/apikeys.js`, gate applied to `/seo`, `/links`, `/stack`, `/mailcheck`, and `/ai-visibility` in `src/server.js`), a valid key bypasses the x402 payment challenge on the Site Intel API, and calls count against that key's monthly quota instead of being paid per call at call time.

Coverage, stated carefully: the Site Intel source accepts the same `X-API-Key` mechanism, and the key gate covers `/mailcheck`. Separately, the self-serve key marketing covers Chain Data and Fetch + Extract only. So do not assume every key is automatically registered for Site Intel: if your key is not registered for this API, you will get the x402 payment challenge instead of a key-billed response. If that happens, check your key's registration before debugging the workflow.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://site-intel-api.agentlogic.workers.dev`

Endpoint used:

- `GET /mailcheck?domain=<domain>` — domain email authentication from DNS (`{ok, domain, mx, spf, dmarc, dkim, issues, durationMs}`, plus `error` on failure).

## Notes and limits

- **DKIM is best effort, and "not found" is not "absent".** DKIM records live under a selector the domain owner chose, and there is no directory of selectors. The API probes 12 common ones (listed in the response's `probedSelectors`). When none hits, the response says `found: false` with `determinable: false`, raises only a low-severity `dkim-not-found` issue whose summary states the limit, and this workflow's verdict repeats it: DKIM may exist under a selector that was not probed and cannot be determined from DNS alone.
- **Null MX reads as no MX.** A domain publishing a null MX record (`0 .`, RFC 7505 — "this domain accepts no mail") has its empty exchange filtered out by the source, so it reports `mx.present: false` and a `no-mx` issue. The conclusion (the domain cannot receive mail) is right; the mechanism is a deliberate declaration rather than a missing record.
- **DNS only.** The check reads published DNS records. It does not send mail, test deliverability, check whether the listed MX hosts actually answer, or verify that a domain's outbound mail passes alignment in practice.
- **Records change slowly; verdicts are a snapshot.** DNS propagation and provider changes mean a verdict describes the records visible at check time.
- **A payload with neither `domain` nor `url` fails the execution** in **Build Mailcheck Query**, before any paid call. An invalid or blocked domain reaches the API and comes back through the failed branch with the API's error text.
- This template does not retry failed API calls, cache results, or deduplicate submissions. Add those nodes yourself if your process needs them.
