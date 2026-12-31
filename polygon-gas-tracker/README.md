# Polygon Gas Tracker — AgentLogic Chain Data (n8n template)

Track Polygon mainnet gas on a schedule and keep a short history of it.
Each run checks the current gas price on Polygon through the AgentLogic
Chain Data API and appends the reading to a history array stored in n8n
workflow static data (capped at the most recent 96 readings — 24 hours at
the default cadence). When gas crosses from above your threshold down to
at or below it — a cheap execution window — the workflow posts one alert
to your webhook. While gas stays cheap it does not alert again; it has to
rise above the threshold first.

This is the Polygon-preconfigured counterpart of the Gas Alert template:
one chain (Polygon mainnet), a kept history, and crossing-only alerts
instead of an alert every run.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `polygon-gas-tracker.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 15 minutes; change
   it in the **Schedule — Every 15 Minutes** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every 15 Minutes** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Gas Price** calls `GET /gas?chain=polygon`.
4. **Track History & Evaluate** (Code) appends the reading (timestamp,
   `gasPriceGwei`, and the other fee fields the API returns) to the history
   array in workflow static data, trimming it to the most recent 96
   readings, and flags a crossing: gas at or below `thresholdGwei` when the
   previous stored state was above it.
5. **Cheap Gas Crossing?** — on a crossing, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, with the current price,
   the threshold, and the base/priority fee fields. Otherwise the run ends
   at the **No Alert** node.

A note on units: the `/gas` response carries the price in both wei
(`gasPriceWei`, a string) and gwei (`gasPriceGwei`, a string with 9
decimals already applied by the API). The workflow reads `gasPriceGwei`
directly and compares it with your gwei threshold, so no wei-to-gwei
conversion happens inside the workflow and none is needed. The base fee
comes back in wei only (`baseFeePerGasWei` — the API returns no gwei
version of it), so the history and the alert report it in wei; the
priority fee comes back both ways (`priorityFeeWei`, `priorityFeeGwei`).

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `chain` | Fixed to `polygon` (Polygon mainnet, chainId 137) in this template. To track another chain, use the Gas Alert template or duplicate this workflow and change the value to one of the API's supported chains: `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. |
| `thresholdGwei` | Number, in gwei. Default: `100`. Example: `10` means alert when `gasPriceGwei` crosses down to 10 or below. Smaller values alert less often. |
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
**Track History & Evaluate** node. Keep the **Cheap Gas Crossing?** IF in
front of it so you only get notified on a crossing.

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

- `GET /gas?chain=polygon` — current Polygon mainnet gas price
  (`{ok, chain, chainId, gasPriceWei, gasPriceGwei, baseFeePerGasWei, priorityFeeWei, priorityFeeGwei, suggestedMaxFeePerGasWei, durationMs}`).
  The workflow compares on `gasPriceGwei` (a string; it parses it as a
  number) and stores/reports the other fee fields as returned.

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /gas` | US$0.001 |

- Per run: **US$0.001**.

At the default 15-minute schedule (96 runs per day):

- 96 × US$0.001 = **US$0.096 per day** (about US$2.88 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference. To spend
less, slow the schedule down.

## First-run baseline behaviour

The first run sends **no alert**, even if gas is already cheap. It stores
the baseline in workflow static data: the first history reading and
whether gas is currently below the threshold. Every later run appends its
reading, updates that state, and alerts only on a crossing from above the
threshold to at or below it.

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- The history lives in the same static data. It is capped at the most
  recent 96 readings and is output on every run (`historyLength`); it is
  a working window for spotting the cheap stretch, not a long-term log.
  Export it from an execution if you want to keep it.

## Notes and limits

- The threshold compares against `gasPriceGwei`, the chain's current gas
  price as reported by its RPC (`eth_gasPrice`). It is not the base fee
  alone and not the suggested max fee; both of those are in the response
  (`baseFeePerGasWei`, `suggestedMaxFeePerGasWei`) and in each stored
  reading if you want to change what the Code node compares.
- Polygon only, by design. The multi-chain version is the Gas Alert
  template.
- If the `/gas` call fails, that run's execution fails at the HTTP node
  rather than recording a gap in the history.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
