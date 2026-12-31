# Price Page Watcher — AgentLogic Fetch + Extract (n8n template)

Watches one pricing page through `/extract` and alerts when the first price on the page changes — a competitor's price move, a supplier's rate change, or your own page changing when it should not. The tracked value is the first match of a configurable currency pattern in the extracted text.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base). The subscription key covers the Fetch + Extract API.
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `price-page-watcher.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `pageUrl` | The pricing page to watch, as a full URL. |
| `currencyPattern` | A regular expression matching the price text to track. Ships with a US-dollar pattern (`$1,299.99` style). The FIRST match on the page is the tracked price. Adjust it for other currencies or formats. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call Extract** pulls the page through `/extract` with your key.
2. **Decide** applies Config's `currencyPattern` to the extracted text and takes the first match as the page's price. The first run stores it as a silent baseline.
3. When the first match differs from the stored value, **Send Alert** posts the page, the old price, and the new price.

## Cost

| Call | Price |
|---|---|
| GET `/extract` (Fetch + Extract) | US$0.005 |

**Total: US$0.005 per run, hourly by default (US$0.12/day).**

## Limits and honest notes

- First-match tracking is deliberately simple: if the page shows several prices and a different one sorts first after a redesign, the alert fires — that is usually worth knowing anyway. Tighten `currencyPattern` (for example, include the product name context) if the page is noisy.
- The comparison is on the matched text, not a parsed number: `$1,299` and `$1299` count as a change.
- A failed fetch is recorded as `fetch-failed` and never overwrites the stored price.
