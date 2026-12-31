# Flaw Audit Monitor — AgentLogic Flaw Audit (n8n template)

A monthly full-site flaw audit trend report from `/audit`: the score out of 100 (with last month's alongside) and the top flaws. The scheduled counterpart of the on-demand Flaw Audit Site Check — run it on your own site or a client's, and watch the score move as fixes land.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `flaw-audit-monitor.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The page to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it.

## How it runs

1. **Call Audit** runs the full `/audit` on the Config URL with your key.
2. **Build Report** formats the score, the delta against the score stored in workflow static data, and up to 15 flaws with severities.
3. **Send Alert** posts the report, every run.

## Cost

| Call | Price |
|---|---|
| GET `/audit` (Flaw Audit, POST) | US$0.05 |

**Total: US$0.05 per run, once a month.**

## Limits and honest notes

- This uses the full `/audit`, not the lite `/check`: it is the deeper (and slower) scan, which is why the cadence is monthly. `/audit` is a POST route (the URL goes in the JSON body); the HTTP timeout is set to 5 minutes accordingly.
- The stored score is the only state; if you change the Config URL, clear the workflow's static data or the first report will diff against the old site's score.
- Flaw Audit is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how Flaw Audit calls are billed.
