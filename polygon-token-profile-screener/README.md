# AgentLogic — Polygon Token Profile Screener (n8n template)

A staged, importable n8n workflow template. It is **not published or deployed** — import the JSON into your own n8n instance, fill in the Config node, and activate it yourself.

File: `polygon-token-profile-screener.json`

This is the Polygon-mainnet-preconfigured counterpart of the [Token Profile Screener](../token-profile-screener/) template: same structure and behaviour, with `chain` defaulted to `polygon` and the token list defaulted to verified mainnet examples.

Uses core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, Sticky Note). No custom or community packages, and no credentials are embedded in the workflow.

## What it does

Once a day (default schedule):

1. Reads your settings from the **Config — EDIT ME** node.
2. Splits your comma-separated token list into one item per token.
3. Calls the AgentLogic Chain Data API once per token:
   `GET https://chain-data-api.agentlogic.workers.dev/token-profile?token=<token address>&chain=polygon`
4. Builds one digest message with a section per token: name/symbol, price in USD (or "no usable pool"), and window activity — transfer count plus unique senders and unique receivers over the block window the API reports. A token whose profile call fails outright (an error response, or a top-level `found: false`) is listed as "could not screen" instead of getting a fabricated section.
5. POSTs the digest as JSON `{"text": "<digest>"}` to your alert webhook URL.

This template **always sends its digest** — it is a daily report, not a change alert.

n8n runs the HTTP Request node once per incoming item automatically, so each token gets its own profile call. The digest node runs once for all items (`$input.all()`).

## Config fields

Open the **Config — EDIT ME** (Set) node and edit all four fields before activating:

| Field | What it is |
|---|---|
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. The template ships with the placeholder `al1_REPLACE_ME` — never a real key. |
| `tokens` | Comma-separated list of token contract addresses to screen. One token per API call. Ships with two verified Polygon mainnet **examples**: USDC `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359` and WETH `0x7ceB23fD6bC0adD59E62ac25578270cFf1b9f619`. Replace them with your own list. |
| `chain` | Chain slug passed to the API. Default: `polygon` (Polygon mainnet, chainId 137). |
| `alertWebhookUrl` | Incoming webhook URL that receives the digest POST. Placeholder in the template; replace it with your own. |

## Setting the alert webhook

Create an incoming webhook in the chat tool you want the digest in, and paste its URL into `alertWebhookUrl`:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL.
- **Slack:** Create a Slack app → Incoming Webhooks → activate → Add New Webhook to Workspace → copy the URL.
- Any similar service that accepts a POST with a JSON body of `{"text": "..."}` works.

Notes:

- Some webhook providers expect a different field name (for example Discord also accepts `content` in addition to common `text`-style payloads from generic webhook senders, and Slack expects `text`). If your provider rejects `{"text": ...}`, adjust the JSON body in the **Send Digest** node to match that provider.
- Prefer a different channel? The **Send Digest** HTTP Request node can be swapped for n8n's built-in Telegram or Email nodes: connect **Build Digest** to that node instead and send the `alertText` field as the message body. No other node changes are needed.

## Authentication: how the API key works

Every profile call sends your key as a header:

```
X-API-Key: al1_<keyId>_<secret>
```

A valid AgentLogic API key **bypasses the x402 payment challenge** on the Chain Data API and the call instead **counts against that key's monthly quota**. That is why the key lives in exactly one place — the Config node — and why you should treat an exported copy of this workflow that contains a real key like a credential: re-check Config before sharing any export.

No n8n credentials are stored in this template.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /token-profile?token=<token address>&chain=polygon` — one-call token screen. Response shape: `{ok, chain, chainId, token, info (name, symbol, decimals, totalSupplyRaw, totalSupply), price (found, symbol, priceUsd, pool, reserves, depthQuoteUsd, source, note), activity (windowBlocks, fromBlock, toBlock, transferCount, uniqueSenders, uniqueReceivers, note), note, durationMs}`.

## Cost

- **US$0.005 per token per run** (one `/token-profile` call per token).
- Formula: `tokens × US$0.005 = cost per run`.
- Example: the 2 shipped example tokens (USDC + WETH) = **US$0.01 per run**. On the default daily schedule that is **US$0.01/day** (about US$0.30 per 30-day month).
- 10 tokens = US$0.05/run = US$0.05/day. 25 tokens daily = US$0.125/day.
- Calls made with a valid API key count against the key's monthly quota (see Authentication above).

## Honest notes / limitations

- **Activity is window activity, not holders.** The `activity` section describes transfers inside a bounded block window (`windowBlocks`, `fromBlock`, `toBlock`) returned by the API. Transfer count and unique senders/receivers in that window are **never holder counts**, and this template never presents them as such.
- **No usable pool means no price.** If a token has no usable pool, the API returns `price.found: false` and the digest prints "no usable pool" for that token. It never substitutes, estimates, or fabricates a price.
- **Sections stand alone.** The API reports each section (info, price, activity) independently; a section that cannot be read says so in its own `note` field rather than failing the whole profile, and the digest surfaces those notes when present. Only a profile that fails outright is listed as "could not screen".
- **One token per call.** The API accepts a single token address per request — there is no batch profile route — so screening N tokens always costs N calls.
- **Polygon mainnet only, by configuration.** The token addresses are mainnet contracts and `chain` defaults to `polygon`. The API itself supports other chains, but screening mainnet addresses against another chain returns unreadable sections, not mainnet data.
- **Schedule is a starting point.** The default trigger is once a day at 09:00 (in your n8n instance's timezone). Change the Schedule Trigger interval if you want a different cadence, and re-check the cost math above before increasing frequency.
- **Keep it inactive until Config is real.** With the placeholder key/webhook in place, runs will fail — that is intentional. Fill in Config first, run it once manually to confirm the digest arrives, then activate.
