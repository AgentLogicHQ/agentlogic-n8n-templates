# Gas Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot gas lookup: POST a chain (or nothing, to use the Config default) and get back the `/gas` result — gas price, base fee, priority fee, and suggested max fee — as JSON plus a plain-text summary. The cheapest call in the pack and the one-shot counterpart of the scheduled Gas Tracker templates.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `gas-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `defaultChain` | Chain used when the webhook payload omits `chain`. One of `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "chain": "polygon" }` (optional; defaults to Config's `defaultChain`).
2. **Validate Input** unwraps the payload body, checks the chain against the supported list, and builds the `/gas` URL.
3. **Call Gas** makes the single API call with your key.
4. **Normalize Result** returns `{ ok, chain, gasPriceGwei, text }`. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/gas` (Chain Data) | US$0.001 |

**Total: US$0.001 per webhook call. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- Gas values are a point-in-time read; on fast-moving chains they can be stale within a block or two.
- Fees are reported exactly as the API returns them (gwei where the API gives gwei, wei where it gives wei); the template does no unit conversion of its own.
