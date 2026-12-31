# Arbitrum Token Price Alert — AgentLogic Chain Data (n8n template)

A staged, importable n8n workflow template. It is **not** published, deployed, or live — import it into your own n8n instance, fill in the Config node, and activate it yourself.

This is the Token Price Alert template preconfigured for Arbitrum One: the Config node ships with `chain` set to `arbitrum` (chainId 42161) and a verified mainnet example token list instead of a placeholder.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF, Code, Sticky Note, NoOp). No custom or community packages, and no credentials are embedded in the file.

## What it does

Every 15 minutes (by default) the workflow:

1. Reads your settings from the **Config — EDIT ME** node.
2. Calls the AgentLogic Chain Data API: `GET https://chain-data-api.agentlogic.workers.dev/token-prices?tokens=<comma list>&chain=arbitrum`
3. Compares each returned price against the price stored from the previous run (kept in n8n workflow static data, keyed by token address).
4. If any token has moved by at least your threshold percentage, it POSTs one alert message listing every mover — symbol, old price, new price, and % change — to your alert webhook.
5. If nothing moved beyond the threshold, it does nothing (NoOp node: "No Significant Move").

## Import

In n8n: **Workflows → Import from File**, choose `arbitrum-token-price-alert.json`, then edit the Config node (below) before activating.

## Config fields

All settings live in the single Set node named **Config — EDIT ME**:

| Field | What it is |
|---|---|
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. Ships as the placeholder `al1_REPLACE_ME` — replace it with your real key. See "API-key auth" below. Never share or commit a file containing a real key. |
| `tokens` | Comma-separated ERC-20 contract addresses to watch, e.g. `0x...,0x...`. **Up to 5 addresses** — that is the per-call limit of `/token-prices` (see "Limits"). Ships with verified Arbitrum One **examples** from the API's well-known token table in `src/chain.js`: USDC `0xaf88d065e77c8cC2239327C5EDb3A432268e5831`, WETH `0x82aF49447D8a07e3bd95BD0d56f35241523fBab1`, ARB `0x912CE59144191C1204E64559FE8253a0e49E6548`. They are examples — replace them with the tokens you actually want to watch. |
| `chain` | Fixed to `arbitrum` (Arbitrum One, chainId 42161) in this template. **One chain per workflow** — see "Limits". To watch another chain, use the Token Price Alert template or duplicate this workflow and change this field. |
| `percentChangeThreshold` | Percentage move that triggers an alert, as a number. Default: `5`. Example: `5` alerts when a token moves up or down by 5% or more since the last stored price. |
| `alertWebhookUrl` | Where alerts are POSTed. See "Setting the alert webhook" below. Ships as `https://REPLACE_ME/alert-webhook` — replace it. |

## Limits of `/token-prices`

- **Up to 5 tokens per call.** One call prices up to 5 token addresses. To watch more than 5 tokens on the same chain, duplicate the workflow (or add another call) — each extra call is another paid call per run.
- **One chain per call.** The `chain` parameter selects a single chain for the whole call; tokens from different chains cannot be mixed in one call. Duplicate the workflow per chain.
- Response shape: `{chain, chainId, count, prices: [{token, found, symbol, priceUsd, pool, reserves, depthQuoteUsd, source, note}], note, durationMs}`.

## API-key auth

Every API call sends your key in a header:

```
X-API-Key: al1_<keyId>_<secret>
```

A valid API key **bypasses the x402 payment challenge** for the call and instead counts against that key's monthly quota. The key lives only in the Config node in your own n8n instance — the template file contains only the placeholder `al1_REPLACE_ME`, no real key and no n8n credentials.

## Setting the alert webhook

The **Send Alert** node POSTs a JSON body to `alertWebhookUrl`:

```json
{ "text": "Arbitrum Token Price Alert — move beyond 5%:\nWETH: $3000 -> $3300 (+10.00%)" }
```

That `{"text": ...}` shape works out of the box with:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, copy the webhook URL.
- **Slack:** Create an Incoming Webhook for a channel, copy the webhook URL. (Slack's native field is also `text`.)
- Any similar incoming-webhook service that accepts a JSON `text` field.

Alternatives: the Send Alert HTTP Request node can be swapped for n8n's built-in Telegram node, Email Send node, etc. — just feed the `alertText` output of the **Compare Prices & Build Alert** node into whichever channel node you prefer, and delete or leave the webhook node unused.

## Per-run cost

- **One API call per run: US$0.005.**
- Default schedule: every 15 minutes = 4 runs/hour = 96 runs/day.
- Math: 96 runs/day × US$0.005 = **US$0.48/day** (about US$14.40 per 30-day month), assuming one call per run and a valid API key as above.
- Slowing the Schedule Trigger (e.g. hourly) cuts this proportionally: hourly = 24 × US$0.005 = US$0.12/day.

## First-run baseline behaviour

On the first run there are no stored prices, so there is nothing to compare against. The workflow:

- stores the current price of each usable token as the baseline in workflow static data, and
- sends **no alert**.

Alerts only become possible from the second run onward. Note: clearing the workflow's static data (or re-importing the workflow) resets the baseline, so the next run after that is again a silent baseline run.

## `found: false` behaviour

A token with no usable pool comes back from the API with `found: false` and a reason in its entry — the API never fabricates a price for it. This workflow:

- **skips** `found: false` entries for alerting,
- does **not** store a price for them, and
- does not treat them as movers, errors, or zero-price tokens.

If a token later gets a usable pool, its first `found: true` price simply becomes its baseline, and alerting starts from the following run.

## Files

- `arbitrum-token-price-alert.json` — the importable n8n workflow.
- `README.md` — this file.
