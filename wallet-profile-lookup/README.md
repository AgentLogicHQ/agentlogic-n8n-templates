# Wallet Profile Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot wallet profile: POST an EVM address (and optionally a chain) and get back the normalized `/wallet-profile` result — native balance, contract-or-wallet detection, transaction count, balances for the API's well-known token set, and an activity summary — as JSON plus a plain-text summary. This is the one-shot counterpart of the scheduled wallet watchers: no baseline, no state, one call per request.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `wallet-profile-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `defaultChain` | Chain used when the webhook payload omits `chain`. One of `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "address": "0x...", "chain": "ethereum" }` (`chain` is optional and defaults to Config's `defaultChain`).
2. **Validate Input** unwraps the webhook payload body, checks the address format and the chain against the supported list, and builds the `/wallet-profile` URL.
3. **Call Wallet Profile** makes the single API call with your key.
4. **Normalize Result** flattens the profile into `{ ok, found, address, chain, text }` and the workflow responds with it. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/wallet-profile` (Chain Data) | US$0.005 |

**Total: US$0.005 per webhook call. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- One call per request; there is no batching. For several wallets on a schedule, use the wallet watch or portfolio digest templates instead.
- `knownTokensChecked` is the API's well-known token table for the chain, not every token the wallet holds; a token outside that table is not reported.
- Balances and the transaction count are read at call time and can move between calls.
- The response is the API's profile object, flattened; no field is invented. Fields the API omits are reported as unknown.
