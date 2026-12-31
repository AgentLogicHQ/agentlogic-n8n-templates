# Gas Alert — AgentLogic Chain Data (n8n template)

Watch EVM gas prices on a schedule. Each run checks the current gas price
on every chain in your list through the AgentLogic Chain Data API. If any
chain's gas price is at or below your threshold (in gwei), the workflow
posts one alert to your webhook listing every chain's reading and marking
the cheap ones. Otherwise it does nothing.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `gas-alert.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 15 minutes; change
   it in the **Schedule — Every 15 Minutes** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every 15 Minutes** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Split Chains** (Code) splits the `chains` list into one item per
   chain, so the next node runs once per chain.
4. **Get Gas Price** calls `GET /gas?chain=<chain>` once per chain.
5. **Aggregate & Evaluate** (Code) collects all the readings, converts
   nothing (see the note on units below), and flags every chain whose
   `gasPriceGwei` is at or below `gasThresholdGwei`.
6. **Any Chain Cheap?** — if at least one chain is cheap, **Send Alert**
   POSTs `{"text": "<alertText>"}` to your alert webhook, where the alert
   text lists every chain's price and marks the ones at or below the
   threshold. If no chain is cheap, the run ends at the **No Alert** node.

A note on units: the `/gas` response carries the price in both wei
(`gasPriceWei`, a string) and gwei (`gasPriceGwei`, a string with 9
decimals already applied by the API). The workflow reads `gasPriceGwei`
directly and compares it with your gwei threshold, so no wei-to-gwei
conversion happens inside the workflow and none is needed.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `chains` | Comma-separated list of chain names to check each run. The API supports exactly these five: `base`, `ethereum`, `polygon`, `arbitrum`, `optimism`. Ships with all five. Any other name makes that chain's `/gas` call fail with a validation error. |
| `gasThresholdGwei` | Number, in gwei. Example: `20` means alert when a chain's `gasPriceGwei` is at or below 20. Smaller values alert less often. |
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
**Aggregate & Evaluate** node. Keep the **Any Chain Cheap?** IF in front
of it so you only get notified when gas is cheap.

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

- `GET /gas?chain=<chain>` — one call per chain in `chains`. Current gas
  price for the chain
  (`{ok, chain, chainId, gasPriceWei, gasPriceGwei, baseFeePerGasWei, priorityFeeWei, priorityFeeGwei, suggestedMaxFeePerGasWei, durationMs}`).
  The workflow compares on `gasPriceGwei` (a string; it parses it as a
  number) and reports `gasPriceWei` and `priorityFeeGwei` in its output
  for reference.

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /gas` (one per chain) | US$0.001 |

- Per run: US$0.001 × number of chains in `chains`.
- With the shipped default list of all five supported chains:
  5 × US$0.001 = **US$0.005 per run**.

At the default 15-minute schedule (96 runs per day):

- Five chains: 96 × US$0.005 = **US$0.48 per day** (about US$14.40 per 30 days)
- One chain only (for example just `base`): 96 × US$0.001 = **US$0.096 per day** (about US$2.88 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference. To spend
less, remove chains from the list or slow the schedule down.

## First-run behaviour

This workflow is **stateless**: it stores no baseline and keeps no
snapshot between runs. Every run is judged on its own readings, so the
very first run can already send an alert if gas is cheap at that moment.
The flip side: if gas stays below your threshold, you get an alert every
run (every 15 minutes at the default schedule) until it rises again.
Raise the schedule interval if that is too chatty.

## Notes and limits

- The threshold compares against `gasPriceGwei`, the chain's current gas
  price as reported by its RPC (`eth_gasPrice`). It is not the base fee
  alone and not the suggested max fee; both of those are in the response
  (`baseFeePerGasWei`, `suggestedMaxFeePerGasWei`) if you want to change
  what the Code node compares.
- Only the five chains in the API's CHAINS table work: `base`,
  `ethereum`, `polygon`, `arbitrum`, `optimism`. There is no Solana or
  Bitcoin gas equivalent on this endpoint.
- The aggregate step reads the HTTP node's outputs per item, so it sees
  exactly one reading per chain that answered. If one chain's call fails,
  that run's execution fails at the HTTP node rather than alerting on a
  partial list.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
