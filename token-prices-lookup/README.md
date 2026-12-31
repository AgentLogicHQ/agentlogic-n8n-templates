# Token Prices Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot token price lookup: POST 1 to 5 ERC-20 contract addresses (and optionally a chain) and get back the `/token-prices` result — USD price and price source per token, with the API's own note for any token it could not price — as JSON plus a plain-text summary. The one-shot counterpart of the scheduled Token Price Alert templates.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `token-prices-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `defaultChain` | Chain used when the webhook payload omits `chain`. One of `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "tokens": "0x...,0x...", "chain": "base" }` (`tokens` may also be a JSON array; `chain` defaults to Config's `defaultChain`).
2. **Validate Input** unwraps the payload body, enforces the 5-address per-call limit, checks address formats and the chain, and builds the `/token-prices` URL.
3. **Call Token Prices** makes the single API call with your key.
4. **Normalize Result** returns `{ ok, count, text, prices }`. A token the API cannot price comes back with `found: false` and the API's note, never a fabricated price. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/token-prices` (Chain Data) | US$0.005 |

**Total: US$0.005 per webhook call, whether you price 1 token or 5. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- Hard limit: 5 token addresses per call (an API limit, enforced in Validate Input before any spend).
- Prices come from the API's sources (DEX and aggregator reads); the `source` field in each result names where that price came from.
- A token with no liquid market returns a per-token error, not a zero price.
