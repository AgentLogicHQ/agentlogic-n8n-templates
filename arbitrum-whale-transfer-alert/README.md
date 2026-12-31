# Arbitrum Whale Transfer Alert — AgentLogic Chain Data (n8n template)

Poll one wallet's transfers of one token on a schedule through the
AgentLogic Chain Data API and alert whenever a transfer at or above
your minimum amount shows up in the returned window, listing each
qualifying move (from, to, amount, transaction hash).

> **The compromise, up front.** This template's name promises a "whale
> transfer alert", and the honest version of that is narrower than it
> sounds. `GET /token-transfers` is **wallet-scoped**: its `address`
> parameter is the wallet whose sent and received transfers are
> returned, and its optional `token` parameter restricts that wallet's
> history to one token contract. **The API has no global per-token
> transfer listing** — there is no call that returns every transfer of
> a token across all wallets (verified in the API source:
> `getTokenTransfers` scans `eth_getLogs` with the address padded into
> the Transfer topic as sender/recipient). So this template watches
> transfers of token X **for one configurable wallet** — a known whale
> wallet, an exchange hot wallet, a treasury, or your own wallet. If
> what you need is "any wallet moving token X", this API cannot do
> that, and this template does not pretend to.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
IF, Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `arbitrum-whale-transfer-alert.json` (Workflows → Import
   from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 15 minutes;
   change it in the **Schedule — Every 15 Minutes** node if you want a
   different cadence — and read the overlapping-window note below
   before you do.

## What it does, step by step

1. **Schedule — Every 15 Minutes** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Token Transfers** calls `GET /token-transfers` with
   `address` = your watched wallet and `token` = your token contract.
4. **Filter Whale Transfers** keeps the transfers whose amount is at
   or above `minTransferAmount` (whole-token units). The comparison is
   BigInt-safe: each transfer's raw integer `valueRaw` is compared
   against the threshold converted to raw units using the token's
   `decimals` from the response — raw values are never compared as
   floats.
5. **Whale Transfers Found?** — if any transfer qualifies, **Send
   Alert** POSTs `{"text": "<alertText>"}` to your alert webhook,
   listing each whale move: amount, from, to, block, and transaction
   hash. If none qualifies, the run ends at the **No Whale Transfers**
   node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `watchAddress` | The wallet to watch, as a `0x...` address. Only transfers where this wallet is the sender or the receiver are returned. Ships as the zero-address placeholder — replace it with the real wallet (a known whale, an exchange hot wallet, your own wallet). |
| `tokenContract` | The one ERC-20 token contract to watch, as a `0x...` address. Ships with the USDC contract on Arbitrum One (`0xaf88d065e77c8cC2239327C5EDb3A432268e5831`) as the worked example. Because a token is always specified, the API returns decimals-applied amounts for it. |
| `chain` | Chain name for the API call. Default: `arbitrum`. |
| `minTransferAmount` | Minimum transfer size that counts as a whale move, in **whole-token units** (for example `1000` means 1,000 tokens; decimals like `1000.5` work). Compared exactly, with BigInt raw-unit math — never as a float. |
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
**Filter Whale Transfers** node. Keep the **Whale Transfers Found?** IF
in front of it so you only get notified when a qualifying transfer is
found.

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

- `GET /token-transfers?address=<watched wallet>&token=<token contract>&chain=<chain>`
  — the address's ERC-20 Transfer history (sent and received) for that
  one token. Response shape: `{ok, chain, chainId, address, token,
  tokensScanned, decimals, fromBlock, toBlock, count, truncated,
  transfers, durationMs}`, where each entry of `transfers` is
  `{token, from, to, valueRaw, value, blockNumber, transactionHash,
  logIndex}`. `valueRaw` is the raw integer amount as a string;
  `value` is the decimals-applied amount as a string (present because
  a token is specified — without a `token` parameter the API scans the
  chain's well-known tokens instead and `value` is `null`), and
  `decimals` is that token's decimals. The endpoint also accepts
  optional `fromBlock` / `toBlock` bounds; this template does not set
  them, so the API's default window applies (the latest 2,000 blocks,
  at most 50 transfers, newest first, with `truncated` stated when the
  window held more).

## Cost per run

| Call | Price |
| --- | --- |
| `GET /token-transfers` | US$0.002 |

- Per run: **US$0.002** (one call, no other API calls in the workflow).
- At the default 15-minute schedule (96 runs per day): 96 × US$0.002 =
  **US$0.192 per day** (about US$5.76 per 30 days).

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

None — this template is not stateful and keeps no snapshot. Every run
evaluates the window the API returns for that run and alerts if it
contains a qualifying transfer, including the very first run. See the
overlapping-window note below for what that means in practice.

## Notes and limits

- **Wallet-scoped, not token-global — the headline limit.** Repeated
  from the top because it decides whether this template fits your
  need: you are watching one wallet's activity in one token. Pointing
  `watchAddress` at the token contract itself does **not** turn this
  into a global token feed; it would watch transfers where the
  contract address is itself a sender or receiver, which is not the
  token's transfer history.
- **Overlapping windows can re-alert the same transfer.** The endpoint
  returns a fixed recent window (the latest 2,000 blocks by default)
  on every call, and this template deliberately keeps no dedupe state.
  At the default 15-minute schedule on a fast chain, a qualifying
  transfer stays inside the returned window for many consecutive runs
  and **will be alerted again on each of them** until it ages out of
  the window or is pushed past the 50-transfer cap. Mitigations, in
  order of preference: (1) treat repeat alerts for the same
  transaction hash as the same event — the hash is in every alert
  line; (2) lengthen the schedule (hourly instead of 15 minutes)
  to reduce, not eliminate, repeats; (3) if you need exactly-once
  alerting, extend the **Filter Whale Transfers** node with workflow
  static data storing the transaction hashes already alerted — the
  pattern is the same one Wallet Watch uses for its baseline.
- **Window and cap bounds.** Only the latest 2,000 blocks are scanned
  (default window, maximum span 10,000) and at most 50 transfers are
  returned. On a very active wallet, a whale move can be pushed out
  of the returned set by more than 50 smaller transfers of the same
  token inside the window before your next run sees it; the response
  says so via `truncated`, but this template does not page further.
- **Exact amount math.** Threshold conversion uses the response's
  `decimals`; a threshold with more fractional digits than the token
  supports (for example `0.0000001` for a 6-decimal token) cannot be
  represented in raw units and matches nothing rather than being
  silently rounded.
- **Direction is not filtered.** Both directions count: a qualifying
  transfer counts whether the watched wallet sent it or received it.
  The alert line shows `from` and `to`, so direction is visible in
  every alert.
- The filter step reads the Config node by name. Do not rename the
  HTTP node or the Config node without updating the expressions and
  the Code node to match.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
