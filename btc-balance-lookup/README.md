# BTC Balance Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot Bitcoin balance lookup: POST a Bitcoin address and get back the `/btc-balance` result — balance in BTC and sats, transaction count, and total received/sent — as JSON plus a plain-text summary. The one-shot counterpart of the scheduled BTC Wallet Watch template.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `btc-balance-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "address": "bc1..." }`.
2. **Validate Input** unwraps the payload body, sanity-checks the address (length, no spaces), and builds the `/btc-balance` URL.
3. **Call BTC Balance** makes the single API call with your key.
4. **Normalize Result** returns `{ ok, address, balanceBtc, balanceSats, text }`. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/btc-balance` (Chain Data) | US$0.002 |

**Total: US$0.002 per webhook call. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- Address validation here is a sanity check only; the API is the authority on whether an address is well-formed.
- Balance figures are the API's confirmed-balance read at call time.
