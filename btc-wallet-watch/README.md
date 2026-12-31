# BTC Wallet Watch — AgentLogic Chain Data (n8n template)

Watch one Bitcoin address on a schedule. Each run checks the address's
confirmed and unconfirmed balance and its recent transactions through
the AgentLogic Chain Data API. If either balance changes, or a
transaction appears that was not in the previous run's transaction
window, the workflow posts one alert to your webhook. Otherwise it does
nothing.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
IF, Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `btc-wallet-watch.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change
   it in the **Schedule — Every Hour** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get BTC Balance** calls `GET /btc-balance` for the address.
4. **Get BTC Transactions** calls `GET /btc-txs` for the address, with
   the `limit` from Config.
5. **Compare & Build Alert** compares this run with the previous
   snapshot stored in n8n workflow static data
   (`$getWorkflowStaticData('global')`): any change to the confirmed
   balance (`balanceSats`), any change to the unconfirmed balance
   (`unconfirmedSats`), or any transaction whose `txid` was not in the
   previous run's seen list. Balances are compared as the API's
   satoshi strings, so the compare is exact — no float rounding.
6. **Changes Found?** — if there are changes, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert
   text describes each change (balance moves in sats, and each new
   transaction with its net, value in, value out, and confirmation
   state). If there are no changes, the run ends at the **No Change**
   node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the
workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The **Bitcoin** address to watch (legacy, P2SH, SegWit, or Taproot form, as the API accepts). Ships as the well-known Satoshi-era example address `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` — replace it with your own address. This template is Bitcoin-only: an EVM `0x...` address will be rejected. |
| `txLimit` | Number. How many recent transactions `/btc-txs` returns per run, newest first. Default `10`. The API defaults to 10 and caps at 25; a larger value here is capped by the API. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

There is deliberately no percentage threshold field (unlike the EVM
Wallet Watch template): this template alerts on **any** balance change,
however small, and on any new transaction in the window.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to
`alertWebhookUrl`. Any service that accepts an incoming webhook with a
`text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`.
  Discord accepts a `content` field rather than `text`; either rename
  the body field in the Send Alert node from `text` to `content`, or
  use a Slack-compatible webhook bridge. The alert text itself is
  unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app
  settings → Incoming Webhooks), copy its URL, paste it as
  `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON
  `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert**
HTTP Request node with an n8n Telegram node, Email node, or another
notification node you prefer, and feed it the `alertText` output of the
**Compare & Build Alert** node. Keep the **Changes Found?** IF in front
of it so you only get notified on changes.

## How the API calls are built

Both HTTP Request nodes build their URLs from Config and send the
header `X-API-Key: <apiKey from Config>`:

```text
GET https://chain-data-api.agentlogic.workers.dev/btc-balance?address=<Bitcoin address>
GET https://chain-data-api.agentlogic.workers.dev/btc-txs?address=<Bitcoin address>&limit=<txLimit>
```

The API response shapes, exactly as the source returns them:

- `GET /btc-balance` — `{ok, network, address, addressType,
  balanceSats, balance, unconfirmedSats, unconfirmedBalance,
  fundedSats, spentSats, fundedTxoCount, spentTxoCount, txCount,
  mempoolTxCount, durationMs}`. `balanceSats` is the confirmed balance
  in satoshis (string); `balance` is the same value in BTC;
  `unconfirmedSats` / `unconfirmedBalance` are the mempool (unconfirmed)
  equivalents.
- `GET /btc-txs` — `{ok, network, address, addressType, limit, count,
  transactions, durationMs}`, where each entry of `transactions` is
  `{txid, confirmed, blockHeight, blockTime, blockTimeIso, feeSats,
  fee, valueInSats, valueIn, valueOutSats, valueOut, netSats, net}`,
  newest first. `valueIn` is what the address spent into the
  transaction, `valueOut` what it received, and `net` the difference;
  for a transaction with a coinbase input, `valueIn` and `net` are
  `null` (not derivable), and the alert says so.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /btc-balance` | US$0.002 |
| `GET /btc-txs` | US$0.002 |

- Per run: US$0.002 + US$0.002 = **US$0.004**
- At the default hourly schedule (24 runs per day): 24 × US$0.004 =
  **US$0.096 per day** (about US$2.88 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config. A valid AgentLogic API key
bypasses the x402 payment challenge on the Chain Data API, and calls
count against that key's monthly quota instead of being paid per call
at call time. Keep your key private: anyone with it can spend your
quota. The template only ever contains the placeholder
`al1_REPLACE_ME`.

API base used by all calls:
`https://chain-data-api.agentlogic.workers.dev`

## First-run baseline behaviour

The first run sends **no alert**, even if the address is busy. It
stores a baseline snapshot in workflow static data: the confirmed
balance in sats, the unconfirmed balance in sats, the address's
transaction count, and the txids of the transactions in the current
window. Every later run compares against that snapshot, updates it,
and alerts only on:

- a confirmed balance (`balanceSats`) different from the stored one,
- an unconfirmed balance (`unconfirmedSats`) different from the
  stored one, or
- a transaction in the current window whose txid was not stored.

Practical notes:

- If you delete the workflow's static data, re-import the workflow,
  or move it to a fresh n8n instance, the next run is a new first run
  and will silently store a fresh baseline.
- Changing `walletAddress` mid-stream compares the new address against
  the old address's snapshot, which can produce one spurious alert (or
  a missed one). After changing the address, expect the next alert
  with that in mind, or reset the static data for a clean baseline.

## Notes and limits

- **New-transaction detection is window-scoped.** `/btc-txs` returns
  at most `limit` transactions (default 10, hard cap 25 in the API),
  newest first. A transaction that enters and leaves that window
  between two runs without ever being the newest unseen txid in a run
  the workflow sees can be missed; the balance-change check still
  fires in that case, because any such transaction moves a balance.
  Busy addresses should use `txLimit: 25` and/or a shorter schedule
  interval.
- **The seen-txid list is replaced, not accumulated, each run.** The
  snapshot stores exactly the txids of the latest window. That keeps
  static data small and is sufficient because the window is
  newest-first: anything older than the window was seen in an earlier
  run or predates the baseline.
- The compare step reads the earlier HTTP nodes' outputs by node name.
  Do not rename the HTTP nodes or the Config node without updating the
  expressions and the Code node to match.
- An unconfirmed transaction that later confirms does not re-alert as
  "new" (its txid is already seen); the balance move from unconfirmed
  to confirmed does alert, because both balance fields change.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
