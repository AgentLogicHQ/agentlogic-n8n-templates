# Monthly Cost Basis Report — AgentLogic Chain Data (n8n template)

Once a month, fetch the premium UTXO cost basis and unrealized P&L report
for one Bitcoin address through the AgentLogic Chain Data API, format it
into a readable summary, and post it to your alert webhook. This template
is a **report**: every run always sends its report. It is not a change
alert, so there is no baseline and no silent first run.

> **Price warning: `GET /cost-basis` costs US$0.10 per call.** That is
> the premium route on this API — 50–100× the price of the small chain
> reads. At the default monthly cadence the cost is US$0.10 per month.
> Read the Cost section before changing the schedule.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
Code, Sticky Note). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `cost-basis-report.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Set the exact day and time in the **Schedule — Monthly** node. It
   ships as the cron expression `0 9 1 * *` (day 1 at 09:00 in your n8n
   instance's timezone); edit the expression there to pick a different
   day or time.
5. Activate the workflow.

## What it does, step by step

1. **Schedule — Monthly** starts the run (day 1, 09:00 by default).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Cost Basis** calls `GET /cost-basis` for the Bitcoin address —
   US$0.10 per call.
4. **Format Monthly Report** turns the response into a readable summary:
   the address totals, the current BTC price, and a per-UTXO breakdown.
5. **Send Alert** POSTs `{"text": "<report>"}` to your alert webhook.
   This happens on **every** run, unconditionally.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The **Bitcoin** address to report on (legacy, SegWit, or Taproot form, as the API accepts). Ships as the well-known Satoshi-era example address `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` — replace it with your own address. This endpoint is Bitcoin-only: an EVM `0x...` address will be rejected. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

That is the complete Config. The `/cost-basis` route accepts **only**
`address` — verified in the API source (route handler and
`getCostBasis({ address, now })` in `cost-basis.js`). There is no
`chain` parameter (the report is Bitcoin mainnet only), no `from`/`to`
date range, and no token filter, so this template does not invent any.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`.
Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`.
  Discord accepts a `content` field rather than `text`; either rename the
  body field in the Send Alert node from `text` to `content`, or use a
  Slack-compatible webhook bridge. The report text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings →
  Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack
  accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON
  `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert**
HTTP Request node with an n8n Telegram node, Email node, or another
notification node you prefer, and feed it the `alertText` output of the
**Format Monthly Report** node.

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

- `GET /cost-basis?address=<Bitcoin address>` — premium UTXO cost basis
  and unrealized P&L report. Response shape:
  `{ok, network, address, addressType, currency, method, priceSource,
  currentPriceUsd, utxoCount, utxos, totals, notes, durationMs}`, where
  each entry of `utxos` is `{txid, vout, amountSats, amount, confirmed,
  blockHeight, creationTime, creationTimeIso, basisTimestamp,
  basisTimestampIso, basisPriceUsd, basisTotalUsd, currentValueUsd,
  unrealizedPnlUsd, unrealizedPnlPct, ageDays, holdingPeriod,
  isLongTerm, basisMethod, provenanceBroken, provenanceNote}` and
  `totals` is `{totalAmountSats, totalAmount, totalBasisUsd,
  totalCurrentValueUsd, totalUnrealizedPnlUsd, totalUnrealizedPnlPct,
  utxoCount, pricedUtxoCount, unpricedUtxoCount,
  provenanceBrokenCount, longTermCount, shortTermCount}`. Money fields
  are USD strings with two decimals; P&L percentages are numbers or
  `null`.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /cost-basis` | **US$0.10** |

- Per run: **US$0.10** (one call, no other API calls in the workflow).
- At the default monthly schedule: **US$0.10 per month** (about
  US$1.20 per year).

With an API key this call counts against the key's monthly quota; the
figure above is the underlying per-call price for reference. Because
this route costs 50–100× a normal chain read, do not move it to a
daily or hourly schedule without doing that math first (daily would
be US$3.00/month, hourly US$72/month).

## First-run baseline behaviour

None — and that is deliberate. This template is not stateful: it keeps
no snapshot in workflow static data, and **every run sends its full
report**, including the first. If you want a trial run before the
schedule takes over, execute it manually once and expect one report at
your webhook (and one US$0.10 call).

## Notes and limits

- **Unrealized P&L only — there are no realized gains in this report.**
  `/cost-basis` reports on the address's *current* UTXOs: what each one
  cost (its traced basis) versus what it is worth now. It does not track
  coins already spent, so there is no realized-gains figure to format,
  and this template never invents one.
- **No per-token breakdown exists to show.** This is a Bitcoin-only
  report — there are no tokens in it. The breakdown is per-UTXO, which
  is the finest grain the API returns.
- **The basis method, in the API's own terms:** basis starts at the
  Bitstamp BTC/USD daily close on the day each UTXO was created; a
  single-input funding chain carries its basis price forward; a
  multi-input spend blends its inputs' basis prices pro-rata by value.
  Where provenance breaks (CoinJoin-like funding, an unfetchable input,
  a trace limit, a coinbase inside a fan-in), the UTXO falls back to
  its receipt price and is flagged — the report shows that flag and the
  API's note for that UTXO.
- **Estimates, not records, and not tax advice.** The API labels its
  own output the same way: basis is derived from on-chain receipt
  values and daily market prices, not from what anyone actually paid.
  An exchange withdrawal anchors at receipt into the traced chain,
  because the purchase happened off chain. The report carries this
  disclaimer every run.
- **Unpriced UTXOs are shown as `n/a`, never estimated.** A UTXO whose
  basis anchor day has no price in the source's history (Bitstamp
  candles start in 2011) reports null basis and P&L; the totals count
  it under unpriced UTXOs.
- **Holding-period flags are informational.** Long-term at 365 days or
  more since the basis anchor, short-term below that; thresholds differ
  by jurisdiction.
- An address holding no UTXOs produces a valid report with zero totals
  and an explicit "holds nothing" line.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its reports.
