# BTC UTXO Report — AgentLogic Chain Data (n8n template)

Once a week, fetch the current UTXO set for one Bitcoin address
through the AgentLogic Chain Data API, format it into a readable
summary (UTXO count, total value, and the largest UTXOs), and post it
to your alert webhook. This template is a **report**: every run always
sends its report. It is not a change alert, so there is no baseline
and no silent first run.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
Code, Sticky Note). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `btc-utxo-report.json` (Workflows → Import from
   File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert
   webhook").
4. The schedule ships as a weekly interval (Mondays at 09:00 in your
   n8n instance's timezone, matching the Schedule Trigger settings in
   the **Schedule — Weekly** node); edit that node to pick a different
   day or time.
5. Activate the workflow.

## What it does, step by step

1. **Schedule — Weekly** starts the run (Mondays, 09:00 by default).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get BTC UTXOs** calls `GET /btc-utxos` for the Bitcoin address.
4. **Format UTXO Report** turns the response into a readable summary:
   total UTXO count (confirmed / unconfirmed), total value in BTC and
   sats, how many entries the API listed, and the largest UTXOs —
   picked by sorting a copy of the returned list by `valueSats`
   (compared as BigInt, because satoshi values can exceed the safe
   float range) and taking the top `topUtxoCount`.
5. **Send Alert** POSTs `{"text": "<report>"}` to your alert webhook.
   This happens on **every** run, unconditionally.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the
workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The **Bitcoin** address to report on (legacy, P2SH, SegWit, or Taproot form, as the API accepts). Ships as the well-known Satoshi-era example address `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` — replace it with your own address. This endpoint is Bitcoin-only: an EVM `0x...` address will be rejected. |
| `topUtxoCount` | Number. How many of the largest UTXOs to list in the report. Default `5`. Only affects formatting; the API call is the same either way. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

That is the complete Config. The `/btc-utxos` route accepts **only**
`address` — verified in the API source (route handler and
`getBtcUtxos({ address })` in `bitcoin.js`). There is no `limit`,
pagination, or sorting parameter, so this template does not invent
any; the largest-UTXO selection happens in the Code node, on the list
the API returned.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to
`alertWebhookUrl`. Any service that accepts an incoming webhook with a
`text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`.
  Discord accepts a `content` field rather than `text`; either rename
  the body field in the Send Alert node from `text` to `content`, or
  use a Slack-compatible webhook bridge. The report text itself is
  unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app
  settings → Incoming Webhooks), copy its URL, paste it as
  `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON
  `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert**
HTTP Request node with an n8n Telegram node, Email node, or another
notification node you prefer, and feed it the `alertText` output of the
**Format UTXO Report** node.

## How the API call is built

The **Get BTC UTXOs** HTTP Request node builds its URL from Config and
sends the header `X-API-Key: <apiKey from Config>`:

```text
GET https://chain-data-api.agentlogic.workers.dev/btc-utxos?address=<Bitcoin address>
```

The API response shape, exactly as the source returns it:

- `GET /btc-utxos` — `{ok, network, address, addressType, count,
  truncated, totalUtxos, confirmedCount, unconfirmedCount, totalSats,
  total, utxos, durationMs}`, where each entry of `utxos` is `{txid,
  vout, valueSats, value, confirmed, blockHeight, blockTime,
  blockTimeIso}`. `total` is the set's total value in BTC and
  `totalSats` the same in satoshis (both strings). `count` is how many
  entries are in the returned list; `totalUtxos` is the size of the
  full set.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /btc-utxos` | US$0.002 |

- Per run: **US$0.002** (one call, no other API calls in the workflow).
- At the default weekly schedule: **US$0.002 per week** (about
  US$0.104 per year).

With an API key this call counts against the key's monthly quota; the
figure above is the underlying per-call price for reference.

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

API base used by the call:
`https://chain-data-api.agentlogic.workers.dev`

## First-run baseline behaviour

None — and that is deliberate. This template is not stateful: it keeps
no snapshot in workflow static data, and **every run sends its full
report**, including the first. If you want a trial run before the
schedule takes over, execute it manually once and expect one report at
your webhook (and one US$0.002 call).

## Notes and limits

- **The API caps the returned list at 100 UTXOs.** When an address
  holds more than 100 UTXOs, `/btc-utxos` returns the first 100
  entries with `truncated: true`, while `totalUtxos`, the counts, and
  `totalSats` / `total` still cover the **full** set. The report says
  so when it happens. The largest-UTXO list is therefore the largest
  **of the returned entries** — on a truncated set, a larger UTXO
  beyond the cap would not be listed. The API offers no sorting or
  pagination parameter to work around this; the compromise is
  documented here rather than hidden.
- **The API returns the UTXOs unsorted**, in upstream order. The
  "largest" ranking is computed by this template's Code node, not by
  the API.
- An address holding no UTXOs produces a valid report: zero totals and
  an explicit "holds no unspent outputs" line instead of a largest
  list.
- Unconfirmed UTXOs are included in the set and counted separately
  (`unconfirmedCount`); each listed UTXO shows its own confirmation
  state and block height when confirmed.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its reports.
