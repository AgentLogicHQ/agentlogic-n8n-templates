# Lightning Node Watch — AgentLogic Chain Data (n8n template)

A daily report on one Lightning node from `/ln-node`: alias, capacity in BTC and sats, open channel count (plus all-time opened and closed counts), first seen date, and the announced country and city when the node publishes them. Always sends, once a day.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `ln-node-watch.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `pubkey` | The Lightning node to track: a compressed secp256k1 public key, 66 hex characters starting `02` or `03`. **Required** — the `/ln-node` route takes a pubkey on every call. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it.

## How it runs

1. **Call LN Node** reads `/ln-node?pubkey=` for the Config pubkey with your key.
2. **Build Report** formats the node record. An unknown pubkey answers `found: false` from the API, and the report says exactly that.
3. **Send Alert** posts the report to your webhook, every run.

## Cost

| Call | Price |
|---|---|
| GET `/ln-node` (Chain Data) | US$0.002 |

**Total: US$0.002 per run, once a day.**

## Limits and honest notes

- One node per workflow instance; duplicate the workflow to watch more nodes.
- Network-wide totals live on the separate `/ln-stats` route and are not part of this report.
- Channel and capacity figures are the API's current snapshot of the public graph; private channels are not visible to it.
