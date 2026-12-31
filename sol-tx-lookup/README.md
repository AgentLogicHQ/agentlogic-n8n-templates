# Solana Transaction Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot Solana transaction lookup: POST a transaction signature and get back the `/sol-tx` result — found/not-found, status, confirmation status, slot, block time, and fee — as JSON plus a plain-text summary. The one-shot counterpart of the scheduled Solana Tx Verifier template.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `sol-tx-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "signature": "<base58 signature>" }`.
2. **Validate Input** unwraps the payload body, checks the base58 signature shape, and builds the `/sol-tx` URL.
3. **Call SOL Transaction** makes the single API call with your key.
4. **Normalize Result** returns `{ ok, found, status, text }`. A signature the chain has never seen returns `found: false`, not an error. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/sol-tx` (Chain Data) | US$0.002 |

**Total: US$0.002 per webhook call. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- `/sol-tx` looks up one signature per call; the API has no address-history route, so this template cannot list an address's transactions.
- Very recent transactions may not be indexed yet; a `found: false` for a seconds-old signature is worth one retry a minute later.
