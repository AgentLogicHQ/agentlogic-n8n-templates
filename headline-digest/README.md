# AgentLogic — Headline Digest (n8n template)

A staged, importable n8n workflow template. It is **not published or deployed** — import the JSON into your own n8n instance, fill in the Config node, and activate it yourself.

File: `headline-digest.json`

Uses core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, Sticky Note). No custom or community packages, and no credentials are embedded in the workflow.

## What it does

Once a day (default schedule), the workflow sends **one** digest message with a headline section per page in Config — the page's title plus the first `snippetChars` characters of its extracted text:

1. **Schedule Trigger — Daily** starts the run (default 09:00 in your n8n instance's timezone).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Split URLs** (Code) splits the `urls` list (comma- or newline-separated) into one item per page URL.
4. **Extract Page** (HTTP Request) calls `GET /extract?url=<page URL>` once per URL through the AgentLogic Fetch + Extract API. n8n runs the HTTP node once per incoming item automatically. The node is set to **continue on error** (`onError: continueRegularOutput`), so one bad page cannot fail the run.
5. **Build Digest** (Code, runs once for all items) compiles one message: per URL, the page `title` and the first `snippetChars` characters of `contentText`. A URL whose extraction failed or came back empty is listed as "could not extract" (see "Failed extractions" below).
6. **Send Alert** (HTTP Request) POSTs the digest as JSON `{"text": "<digest>"}` to your alert webhook.

This is a digest template: it **always sends**, every run. There is no baseline and no change detection — for change alerts on a single page, see the Web Page Change Monitor template.

## Import and set up

1. In n8n, import `headline-digest.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Run it once manually to confirm the digest arrives, then activate the workflow.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. The same key covers Chain Data and Fetch + Extract. |
| `urls` | Page URLs to extract, comma- or newline-separated, e.g. `https://example.com/, https://example.com/pricing`. One `/extract` call per URL. Ships with two example.com placeholders — replace them. Avoid commas inside a URL itself (a query string containing a literal comma would be read as a separator); percent-encode it as `%2C`. |
| `snippetChars` | Number. How many characters of each page's extracted text (`contentText`) to include in the digest. Default: `300`. Longer snippets make longer digest messages; some webhook providers cap message length. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/incoming-webhook` — replace it. See the next section. |

Note on list format: the existing AgentLogic templates store lists in Config as comma-separated strings (see Token Profile Screener), and the split Code nodes turn them into per-item work. That convention is kept here; newlines are also accepted as separators because URLs are long.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord reads a `content` field rather than `text`; either rename the body field in the Send Alert node's JSON body from `text` to `content`, or use a Slack-compatible webhook bridge. The digest text itself is unchanged. Note Discord's 2,000-character message cap: with several URLs and a large `snippetChars`, the digest can exceed it and Discord will reject the POST — lower `snippetChars` or use Slack/generic webhooks for long digests.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of **Build Digest**.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config (each split item carries it into its HTTP node). A valid AgentLogic API key bypasses the x402 payment challenge on the Fetch + Extract API, and calls count against that key's monthly quota instead of being paid per call at call time. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://fetch-extract-api.agentlogic.workers.dev`

Endpoint used:

- `GET /extract?url=<url-encoded page URL>` — structured extraction of the page. Method is **GET** with the page URL as the `url` query parameter (the API defines `/extract` as a GET route; the workflow URL-encodes via n8n's query-parameter handling). Response: `{ok, url, finalUrl, httpStatus, title, description, language, headings, contentText, links: {internal, external}, contact: {emails, forms}, structuredData, tokenBudget, wordCount, error, durationMs}`. The digest uses `title` and `contentText` only. On a failed fetch the API still answers with `ok: false`, an `error` note, and `contentText: null`; refused URLs answer HTTP 400 with `{ok: false, error}`.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /extract` (per URL) | US$0.005 |

Formula: `URLs × US$0.005 = cost per run`.

Worked example — 4 URLs:

- 4 × US$0.005 = **US$0.02 per run** — on the default daily schedule, US$0.02/day (about US$0.60 per 30 days).

More examples: 1 URL = US$0.005/run. 10 URLs = US$0.05/run.

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference. Failed extracts still reach the API and can still count as calls, so do not point the template at pages you expect to fail every run.

## Failed extractions

One bad page never fails the run:

- The **Extract Page** node carries `onError: continueRegularOutput`, so an HTTP-level failure (for example the API's 400 for a refused URL) produces an error item instead of stopping the workflow.
- The digest treats any of these as a failed extraction for that URL: `ok: false` in the response, an `error` field present, or `contentText` missing/empty. That URL's section reads "could not extract"; every other page is digested normally.
- Responses are paired to source URLs by item order, because a failed extraction may return no URL fields at all; the digest takes the URL from the **Split URLs** item at the same position. Do not insert a node that reorders or drops items between those two nodes.

## Notes and limits

- **Snippets are raw prefixes.** The snippet is the first `snippetChars` characters of `contentText`, cut mid-word if that is where the limit lands (an ellipsis marks a cut). No summarization happens anywhere in this workflow.
- **Some pages will not extract.** Pages behind logins, paywalls, or heavy bot protection may fail to extract or return incomplete text. Those URLs show as "could not extract" in every digest until the page becomes readable.
- **Extracted text only.** The digest reflects the API's cleaned `contentText`, not the raw HTML — layout, styling, and images without text never appear.
- **The digest always sends,** even if every page failed (the message then lists each URL as "could not extract"). That is deliberate: a silent run would look identical to a dead workflow.
- **Node names are load-bearing.** The digest reads `$('Split URLs')` and `$('Config — EDIT ME')` by name. Do not rename them without updating the Code node to match.
- **Keep it inactive until Config is real.** With the placeholder key/webhook in place, runs will fail — that is intentional. Fill in Config first, run it once manually, then activate.
