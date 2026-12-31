# Batch URL Change Monitor — AgentLogic Fetch + Extract (n8n template)

The multi-page version of the Web Page Change Monitor: watches a whole list of URLs at once through `/extract`. Each run extracts every configured URL, compares the API's `contentHash` per URL against the stored hash, and posts a single combined alert naming the pages that changed.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base). The subscription key covers the Fetch + Extract API.
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `batch-url-change-monitor.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `urls` | The pages to watch, one URL per line (comma-separated also works). Ships with two example URLs. Every URL is extracted — and billed — on every run. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run baselines every URL silently.

## How it runs

1. **Build Requests** turns the Config URL list into one item per URL.
2. **Fetch Page** calls `/extract` once per URL with your key. A failed fetch is counted and skipped — it never overwrites the stored hash.
3. **Compare and Collect** diffs each returned `contentHash` against workflow static data. New URLs baseline silently; changed URLs are collected.
4. If anything changed, **Send Alert** posts one message listing every changed page.

## Cost

| Call | Price |
|---|---|
| GET `/extract` (Fetch + Extract), per URL | US$0.005 |

**Total: US$0.005 per URL per run. 10 URLs hourly = US$1.20/day. Invalid or empty URL lists fail in Build Requests before any call.**

## Limits and honest notes

- Change detection uses the API's `contentHash`, the same mechanism as the single-page monitor: cosmetic page churn (timestamps, rotating ads) can change the hash; the alert names the page so you can judge.
- Removing a URL from Config stops its calls; its stored hash stays in static data harmlessly. Adding a URL baselines it on the next run without an alert.
- Per-URL failures are reported in the run output (`failed` count), never hidden.
