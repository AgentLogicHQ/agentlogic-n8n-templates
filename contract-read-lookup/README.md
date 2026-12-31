# Contract Read Lookup — AgentLogic Chain Data (n8n template)

Webhook-triggered one-shot contract read: POST a contract address plus either full calldata (`data`) or a function signature (`fn`, with optional raw `args` hex), and get back the raw `eth_call` result from `/contract-read`. The one-shot counterpart of the scheduled Contract Monitor templates.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `contract-read-lookup.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `defaultChain` | Chain used when the webhook payload omits `chain`. One of `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node). Test calls go to the test URL while you listen for executions; production calls go to the production URL once active.

## How it runs

1. A caller POSTs JSON to the webhook: `{ "address": "0x...", "data": "0x18160ddd", "chain": "ethereum" }`, or `{ "address": "0x...", "fn": "balanceOf(address)", "args": "<ABI-encoded hex>" }`.
2. **Validate Input** unwraps the payload body, checks the address and chain, and either passes `data` through or computes the 4-byte selector from `fn` and appends `args`.
3. **Call Contract Read** makes the single API call with your key.
4. **Normalize Result** returns `{ ok, address, result, text }` with the raw hex result. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/contract-read` (Chain Data) | US$0.002 |

**Total: US$0.002 per webhook call. Invalid input is rejected before the API call and costs nothing.**

## Limits and honest notes

- The result is raw hex, exactly as `eth_call` returns it; decoding it against the contract ABI is the caller's job.
- The `fn` selector helper uses the `web3-utils` package that ships inside n8n's own dependencies (the same approach as the Business Verify Lookup template). If your n8n build does not expose it, Validate Input says so and asks for `data` instead — no silent failure.
- `args` must be raw ABI-encoded hex without the function selector; the template does not encode arguments from JSON values.
