# Polygon Wallet Watch — AgentLogic Chain Data (n8n template)

Watch one wallet on Polygon mainnet on a schedule. Each run checks the
wallet's MATIC balance and its recent ERC-20 transfers through the
AgentLogic Chain Data API, and optionally checks one ERC-20 token balance.
If the native or token balance moves by more than your threshold, or a new
inbound transfer arrives, the workflow posts one alert to your webhook.
Otherwise it does nothing.

This is the Wallet Watch template preconfigured for Polygon mainnet: the
Config node ships with `chain` set to `polygon` (chainId 137) instead of
`base`.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `polygon-wallet-watch.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change it
   in the **Schedule — Every Hour** node if you want a different cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Native Balance** calls `GET /balance` for the wallet on Polygon.
4. **Get Token Transfers** calls `GET /token-transfers` for the wallet on
   Polygon.
5. **Has Token To Watch?** — if `tokenToWatch` is non-empty, **Get Token
   Balance** calls `GET /token-balance`; if it is empty, that call is
   skipped and the run goes straight to the compare step.
6. **Compare & Build Alert** compares this run with the previous snapshot
   stored in n8n workflow static data (`$getWorkflowStaticData('global')`):
   native balance change over the threshold, token balance change over the
   threshold, or a new inbound transfer (a transfer whose `to` is the
   wallet and which is newer than the stored latest inbound transfer).
7. **Changes Found?** — if there are changes, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert text
   describes each change. If there are no changes, the run ends at the
   **No Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The wallet to watch, as a `0x...` address. Ships as the placeholder `0xYOUR_WALLET_ADDRESS` — replace it with the real wallet. |
| `chain` | Chain name for the API calls. Fixed to `polygon` (Polygon mainnet, chainId 137) in this template. |
| `tokenToWatch` | Optional. One ERC-20 token contract address to also watch (for example USDC on mainnet, `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`). Leave it empty to skip the token-balance call (and its cost). Fill it in to watch that token's balance for this wallet. |
| `balanceChangeThresholdPct` | Number, in percent. Example: `1` means alert when a balance changes by more than 1% versus the previous run. Smaller values alert more often. The threshold is a percentage (the Wallet Watch pattern); there is no absolute-ETH threshold field. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`.
Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`.
  Discord accepts a `content` field rather than `text`; either rename the
  body field in the Send Alert node from `text` to `content`, or use a
  Slack-compatible webhook bridge. The alert text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings →
  Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack
  accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON
  `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert**
HTTP Request node with an n8n Telegram node, Email node, or another
notification node you prefer, and feed it the `alertText` output of the
**Compare & Build Alert** node. Keep the **Changes Found?** IF in front of
it so you only get notified on changes.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config. A valid AgentLogic API key bypasses
the x402 payment challenge on the Chain Data API, and calls count against
that key's monthly quota instead of being paid per call at call time. Keep
your key private: anyone with it can spend your quota. The template only
ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoints used:

- `GET /balance?address=<0x address>&chain=polygon` — native (ETH) balance
  (`{chain, chainId, address, symbol, balanceWei, balance, durationMs}`).
- `GET /token-transfers?address=<addr>&chain=polygon` — the address's
  ERC-20 Transfer history (sent and received), newest first, over the
  endpoint's bounded block window (default the latest 2000 blocks, at most
  50 transfers, truncation stated in the response). The response wraps the
  list as `{..., fromBlock, toBlock, count, truncated, transfers: [{token, from, to, valueRaw, value, blockNumber, transactionHash, logIndex}]}`;
  the compare step reads that envelope defensively (a bare array or a
  list under `transfers` / `events` / `items` / `data`, and field aliases
  such as `hash` for `transactionHash`). Optional `token`, `fromBlock`,
  and `toBlock` parameters exist on this endpoint; the template calls it
  with address and chain only. Note: with no `token` filter the endpoint
  scans the chain's well-known token contracts (named in `tokensScanned`)
  and each transfer's `value` is null — the raw amount is in `valueRaw` —
  so the alert falls back to the raw value in that case.
- `GET /token-balance?address=<addr>&token=<token contract>&chain=polygon`
  — only when `tokenToWatch` is set. ERC-20 balance with decimals applied,
  plus the raw value (`{chain, chainId, address, token, decimals, balanceRaw, balance, durationMs}`).

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /balance` | US$0.001 |
| `GET /token-transfers` | US$0.002 |
| `GET /token-balance` (only if `tokenToWatch` is set) | US$0.002 |

- Per run, no token watched: US$0.001 + US$0.002 = **US$0.003**
- Per run, with a token watched: US$0.001 + US$0.002 + US$0.002 = **US$0.005**

So a run costs **US$0.003–0.005**, depending on whether `tokenToWatch` is set.

At the default hourly schedule (24 runs per day):

- No token watched: 24 × US$0.003 = **US$0.072 per day** (about US$2.16 per 30 days)
- With a token watched: 24 × US$0.005 = **US$0.12 per day** (about US$3.60 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

The first run sends **no alert**, even if the wallet is busy. It stores a
baseline snapshot in workflow static data: the native balance, the token
balance (if a token is watched), and the latest inbound transfer's
identifier and block. Every later run compares against that snapshot,
updates it, and alerts only on:

- native balance change greater than `balanceChangeThresholdPct` percent,
- token balance change greater than `balanceChangeThresholdPct` percent, or
- a new inbound transfer newer than the stored latest one.

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- Changing `walletAddress`, `chain`, or `tokenToWatch` mid-stream compares
  the new target against the old target's snapshot, which can produce one
  spurious alert (or a missed one). After changing the target, expect the
  next alert with that in mind, or reset the static data for a clean
  baseline.

## Notes and limits

- The compare step reads the earlier HTTP nodes' outputs by node name, so
  it tolerates the token-balance call being skipped. Do not rename the
  HTTP nodes or the Config node without updating the expressions and the
  Code node to match.
- Transfer detection covers what `/token-transfers` returns for the
  wallet over its default window (the latest 2000 blocks, at most 50
  transfers). On Polygon mainnet 2000 blocks is roughly 6–7 hours, so at
  the default hourly cadence the window comfortably covers the gap
  between runs; a transfer outside that returned window will not be seen.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
