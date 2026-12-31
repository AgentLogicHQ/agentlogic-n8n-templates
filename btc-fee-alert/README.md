# Bitcoin Fee Alert — AgentLogic Chain Data (n8n template)

Watch Bitcoin transaction fees on a schedule. Each run reads the
recommended Bitcoin fee rates and a mempool summary through the
AgentLogic Chain Data API. If the recommended fee has fallen to or below
your threshold (in sat/vB) — and, if you set the optional second
condition, the mempool has cleared to or below your transaction count —
the workflow posts one alert to your webhook. Otherwise it does nothing.
That is the "cheap window to send Bitcoin" signal.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `btc-fee-alert.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 30 minutes; change
   it in the **Schedule — Every 30 Minutes** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every 30 Minutes** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get BTC Fees** calls `GET /btc-fees` for the recommended fee rates.
4. **Get BTC Mempool** calls `GET /btc-mempool` for the mempool summary.
5. **Evaluate Fees** (Code) applies the alert condition:
   - the recommended fee — the response's `halfHourFee`, the ~30-minute
     confirmation recommendation — is at or below `feeThresholdSatVb`, and
   - if `mempoolClearThreshold` is greater than 0, the mempool's
     `txCount` is also at or below it.
6. **Alert Condition Met?** — if the condition holds, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert text
   lists all five fee rates plus the mempool transaction count and total
   vsize. If the condition does not hold, the run ends at the **No Alert**
   node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `feeThresholdSatVb` | Number, in sat/vB. Example: `10` means alert when `halfHourFee` is at or below 10 sat/vB. Smaller values alert less often. |
| `mempoolClearThreshold` | Number, in mempool transactions. Optional second condition: when greater than 0, the alert also requires the mempool `txCount` from `/btc-mempool` to be at or below this count. Ships as `0`, which disables the second condition (fee threshold only). |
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
**Evaluate Fees** node. Keep the **Alert Condition Met?** IF in front of
it so you only get notified when the condition holds.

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

- `GET /btc-fees` — recommended Bitcoin fee rates in sat/vB
  (`{ok, network, unit, fastestFee, halfHourFee, hourFee, economyFee, minimumFee, durationMs}`,
  with `unit` equal to `"sat/vB"`). The workflow's "recommended fee" is
  `halfHourFee`; all five rates are included in the alert text.
- `GET /btc-mempool` — compact mempool summary
  (`{ok, network, txCount, totalVsize, totalFeesSats, totalFees, feeHistogram: {bucketCount, minRateSatVb, maxRateSatVb}, durationMs}`).
  The workflow uses `txCount` for the optional clear condition and
  reports `txCount` and `totalVsize` in the alert text.

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /btc-fees` | US$0.001 |
| `GET /btc-mempool` | US$0.001 |

- Per run: US$0.001 + US$0.001 = **US$0.002**, every run, regardless of
  whether an alert fires.

At the default 30-minute schedule (48 runs per day):

- 48 × US$0.002 = **US$0.096 per day** (about US$2.88 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference. To spend
less, slow the schedule down — hourly is 24 × US$0.002 = US$0.048/day.

## First-run behaviour

This workflow is **stateless**: it stores no baseline and keeps no
snapshot between runs. Every run is judged on its own readings, so the
very first run can already send an alert if fees are cheap at that
moment. The flip side: while the condition holds, you get an alert every
run (every 30 minutes at the default schedule). Slow the schedule down
if that is too chatty.

## Notes and limits

- "Recommended fee" here means `halfHourFee` specifically — the rate the
  upstream fee estimator recommends for confirmation within about 30
  minutes. If you would rather trigger on the 1-hour rate, change the
  Code node to read `hourFee` instead; the other rates are already in
  the alert text for context.
- The mempool condition uses `txCount`, the raw number of unconfirmed
  transactions the API reports. It is a count, not a size: a mempool can
  hold many small transactions or fewer large ones. `totalVsize` is in
  the same response (and in the alert text) if you want to judge by size
  instead; the Code node reads it already.
- Fee rates come from the API's upstream estimator at call time. A fee
  that is cheap at alert time can rise before you broadcast; the alert is
  a prompt to look, not a guarantee the rate will still be there.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
