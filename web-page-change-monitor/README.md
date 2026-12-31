# AgentLogic — Web Page Change Monitor (n8n template)

Watch one web page. Once an hour this workflow fetches the page through the
AgentLogic Fetch + Extract API, hashes the extracted text, and posts an alert
to your webhook only when the text has changed.

Template: import it into your own n8n instance, fill in the Config
node, then activate it. Nothing in this template contains a real API key or
any n8n credentials.

## What it does

1. **Every Hour** (Schedule Trigger) starts the workflow.
2. **Config — EDIT ME** (Set) holds your three settings (below).
3. **Extract Page via AgentLogic** (HTTP Request) calls:

   `GET https://fetch-extract-api.agentlogic.workers.dev/extract?url=<target URL>`

   with the header `X-API-Key: <your AgentLogic API key>`. It uses `/extract`
   (not `/fetch`) because the response's `contentText` field is the stable
   field to diff. The response also includes `ok`, `url`, `finalUrl`,
   `httpStatus`, `title`, `description`, `language`, `headings`, `links`,
   `contact`, and `wordCount`.
4. **Hash & Compare** (Code) computes a small deterministic hash (djb2,
   written inline, no imports) of `contentText` and compares it with the
   snapshot stored in the workflow's static data
   (`$getWorkflowStaticData('global')`: `{ hash, title, wordCount }`).
5. **Content Changed?** (IF) routes on the `changed` flag:
   - True → **Send Alert** (HTTP Request) POSTs `{"text": alertText}` to
     your alert webhook. The body also carries the same text under a
     `content` key, which is the field Discord webhooks read, so the same
     body works for Discord and for generic/Slack-style webhooks that read
     `text`.
   - False → **No Change** (NoOp), the run ends quietly.

The alert names the page title, the old vs. new word count, and the
`finalUrl`, for example:

> Page changed: "Example Domain" — word count 84 -> 121 — https://example.com/

Only core n8n nodes are used: Schedule Trigger, Set, HTTP Request, IF, Code,
Sticky Note, and NoOp. No custom or community packages.

## Config fields

All three fields live in the **Config — EDIT ME** node. Edit them before
activating the workflow.

| Field | What it is |
|---|---|
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Ships as the placeholder `al1_REPLACE_ME`, which will not work. The same key covers Chain Data and Fetch + Extract. |
| `targetUrl` | The full URL of the one page to watch, e.g. `https://example.com/pricing`. Ships as `https://example.com/`. The workflow URL-encodes it before calling the API. |
| `alertWebhookUrl` | Where alerts are POSTed. See the next section. Ships as a placeholder Discord webhook URL. |

## Setting the alert webhook

Create an incoming webhook in the service where you want alerts, copy its
URL, and paste it into `alertWebhookUrl`:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL.
- **Slack:** Create a Slack app (or use Workflow Builder / an incoming
  webhooks integration), enable Incoming Webhooks, add one for a channel,
  copy the webhook URL.
- **Similar services:** Any endpoint that accepts an HTTP POST with a JSON
  body of `{"text": "..."}` will work.

You can also swap the **Send Alert** HTTP Request node for a native n8n
node instead — for example a Telegram node or an Email (SMTP / Gmail) node
wired to the true output of **Content Changed?**, sending `alertText` from
the **Hash & Compare** output. Delete the HTTP Request node in that case;
no other node needs to change.

## API-key auth

Every AgentLogic API call in this template sends:

```
X-API-Key: al1_<keyId>_<secret>
```

A valid key bypasses the x402 payment challenge and counts the call against
the key's monthly quota instead of charging per call in crypto. Keep your
key private: anyone with it can spend your quota. That is why the template
ships with a placeholder only, and why no n8n credentials are embedded in
the workflow file.

## Cost

- Price: **US$0.005 per API call**, and each run makes exactly one call.
- Default schedule: 1 run per hour = 24 runs per day.
- Math: 24 × US$0.005 = **US$0.12 per day** (about US$3.60 per 30-day month).

If you hold an AgentLogic API key, calls count against the key's monthly
quota (see above) rather than being paid per call via x402. To spend less,
slow the Schedule Trigger down — every 6 hours is 4 × US$0.005 = US$0.02/day.

Failed extracts still reach the API and can still count as calls, so do not
point the template at a page you expect to fail every run.

## First-run baseline behaviour

The first run sends **no alert**, even though there is nothing to compare
against. It stores the baseline snapshot `{ hash, title, wordCount }` in the
workflow's static data. Alerts start on the first run after that where the
hash differs, and each alerting run updates the stored snapshot to the new
version, so the same change is never alerted twice.

If the API returns `ok: false`, an error, or no usable `contentText`, the
run ends with `changed: false` and the stored baseline is **not**
overwritten — a transient failure cannot wipe your baseline or trigger a
false "changed" alert on the next good run.

Note: static data lives with the workflow in your n8n instance. Re-importing
the template, or deleting the workflow's static data, resets the baseline,
so the next run after that is again a silent baseline run.

## Honest limits

- **Whole-content hash, not a diff.** The alert says the page changed and
  how its length moved (old vs. new word count). It does not show a
  line-by-line diff or say which words changed.
- **Any text change trips it.** A rotating date, a view counter, or other
  dynamic text in the extracted content will read as a change every run.
  Pick pages whose main text is normally stable.
- **One page per workflow copy.** Duplicate the workflow and change
  `targetUrl` to watch another page; each copy keeps its own baseline.
- **Some pages will not extract.** Pages behind logins, paywalls, or heavy
  bot protection may fail to extract or return incomplete text. Those runs
  send no alert and leave the baseline untouched.
- **Extracted text only.** The hash covers `contentText`, not the raw HTML,
  so changes that do not affect the extracted text (layout, styling, images
  without text) are not detected.
- **Hourly by default.** A change that appears and disappears between two
  runs is never seen.

## Importing

In n8n: Workflows → Import from File, select
`web-page-change-monitor.json`, then open **Config — EDIT ME**, fill in the
three fields, save, and activate.
