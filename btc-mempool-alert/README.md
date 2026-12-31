# Bitcoin Mempool Alert — AgentLogic Chain Data (n8n template)

Watches the Bitcoin mempool every 30 minutes through `/btc-mempool` and posts one alert when the backlog crosses your size threshold — the moment fees spike and cheap-fee transactions stall. It alerts on the crossing only, not on every congested run, and re-arms when the mempool drains back below the threshold.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `btc-mempool-alert.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `vsizeThreshold` | Mempool size in virtual bytes at or above which the backlog counts as congested. Ships at `300000` (roughly 300 vMB, several blocks of backlog). |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call Mempool** reads `/btc-mempool` with your key.
2. **Decide** compares the response's `totalVsize` with Config's `vsizeThreshold`. The first run stores the current over/under state as a silent baseline.
3. On a below-to-above crossing, **Send Alert** posts the unconfirmed count (`txCount`), the total vsize, and the fee histogram's highest rate bucket. While the mempool stays over the threshold, later runs stay quiet; when it drains, the watcher re-arms.

## Cost

| Call | Price |
|---|---|
| GET `/btc-mempool` (Chain Data) | US$0.001 |

**Total: US$0.001 per run. At the 30-minute cadence that is 48 runs a day, US$0.048/day.**

## Limits and honest notes

- The threshold is on `totalVsize` (virtual bytes), the field that tracks fee pressure; the alert also reports the raw transaction count (`txCount`) and the fee histogram's top rate exactly as returned.
- One alert per congestion episode by design. If you want a reminder while congestion persists, duplicate the workflow and raise the second copy's threshold.
- A failed call is recorded as `call-failed` in the Decide output and never overwrites the stored state.
