# AgentLogic — Token Screener Combo (n8n template)

One daily combined report: batch spot prices for up to 5 tokens from `/token-prices`, plus a full one-token screen (metadata, spot price, window transfer activity) of a configured watch token from `/token-profile`, compiled into a single message. The report always sends.

**Status: STAGED (Dec 31, 2026).** Built and validated locally (JSON parse, connection integrity, code syntax, mocked logic simulations). Not published anywhere yet, and not yet imported into a live n8n instance.

## What it does

- Runs daily at 09:00 (Schedule Trigger, editable).
- Makes ONE `/token-prices` call covering every token in Config (the route is a batch route — up to 5 tokens under one shared scan budget, one price).
- Makes ONE `/token-profile` call for the configured watch token.
- Compiles both into one message and sends it to the Config `alertWebhookUrl` — every run, unconditionally.

## Import and set up

1. Import `eth-token-screener-combo.json` into n8n.
2. Open **Config — EDIT ME** and replace every placeholder (table below).
3. Leave the workflow inactive until Config is filled in, then activate it.

## What it does, step by step

1. **Schedule Trigger — Daily** fires the run.
2. **Config — EDIT ME** (Set) supplies the run's configuration.
3. **Validate Config** (Code) parses the comma-separated `priceTokens` string and enforces the API's limits: it throws on an empty list, on **more than 5 tokens** (the `/token-prices` maximum — the workflow errors rather than silently truncating your list), and on an empty `watchToken`. It emits the joined `tokens` parameter for the batch call.
4. **Get Token Prices** (HTTP Request) calls `/token-prices` once for the whole list.
5. **Get Token Profile** (HTTP Request) calls `/token-profile` for the watch token, reading its parameters and API key back from the Validate Config node (the prices response has replaced the item JSON by this point).
6. **Build Combo Report** (Code) reads the prices response back from the Get Token Prices node by name, combines it with the profile response, and formats the single message.
7. **Send Alert** (HTTP POST of `{"text": "..."}` to the alert webhook) delivers the report. There is no IF and no baseline: this template always sends.

## Config fields

| Field | Type | Meaning |
|---|---|---|
| `apiKey` | string | Your AgentLogic API key. Placeholder ships as `al1_REPLACE_ME`. Sent as the `X-API-Key` header on both calls. |
| `priceTokens` | string | Comma-separated ERC-20 token addresses, **1 to 5**. One `/token-prices` call covers all of them. |
| `watchToken` | string | ONE ERC-20 token address for the `/token-profile` deep screen. Ships with the Ethereum USDC contract as an example value. |
| `chain` | string | Chain slug used for both calls: `ethereum` (default), `ethereum`, `polygon`, `arbitrum`, `optimism`. |
| `alertWebhookUrl` | string | Incoming webhook URL that accepts a JSON body of `{"text": "..."}` (Discord/Slack style). |

## How the API calls are built

```
GET https://chain-data-api.agentlogic.workers.dev/token-prices?tokens=<addr1,addr2,...>&chain=<chain>
GET https://chain-data-api.agentlogic.workers.dev/token-profile?token=<watchToken>&chain=<chain>
Header on both: X-API-Key: <apiKey from Config>
```

## Response shapes (from source)

`GET /token-prices` returns:

```json
{
  "ok": true, "chain": "base", "chainId": 8453, "count": 2,
  "prices": [
    { "ok": true, "chain": "base", "chainId": 8453, "source": "on-chain DEX spot", "token": "0x...", "found": true, "symbol": "USDC", "priceUsd": 1.0, "pool": { "dex": "...", "address": "0x...", "feeTier": 500, "quoteToken": "0x...", "quoteSymbol": "WETH" }, "reserves": { "tokenReserve": "...", "quoteReserve": "..." }, "depthQuoteUsd": 0, "note": "...", "durationMs": 123 }
  ],
  "note": "...", "durationMs": 123
}
```

Each entry stands alone: a token with no usable pool returns `found: false` with `priceUsd: null` and the reason in `note` — never a fabricated price. A malformed address is a per-token `found: false` entry, not a failed call.

`GET /token-profile` returns:

```json
{
  "ok": true, "chain": "base", "chainId": 8453, "token": "0x...",
  "info":     { "name": "...", "symbol": "...", "decimals": 6, "totalSupplyRaw": "...", "totalSupply": "..." },
  "price":    { "found": true, "symbol": "...", "priceUsd": 1.0, "pool": {}, "reserves": {}, "depthQuoteUsd": 0, "source": "on-chain DEX spot", "note": "..." },
  "activity": { "windowBlocks": 2000, "fromBlock": 123, "toBlock": 456, "transferCount": 0, "uniqueSenders": 0, "uniqueReceivers": 0, "note": "..." },
  "note": "...", "durationMs": 123
}
```

Each profile section stands alone: a section that cannot be read reports null fields with the error stated in that section, instead of failing the call.

## Cost per run

From source (`PRICE_DEFAULTS` in `worker.js`): `/token-prices` = **US$0.005 per call** (the whole batch, not per token) and `/token-profile` = **US$0.005 per call**.

- Per run: US$0.005 + US$0.005 = **US$0.01/run**.
- Daily: US$0.30 per 30 days.

With an API key, calls count against the key's monthly quota instead of per-call x402 payments.

## API-key auth

Both calls send `X-API-Key: <apiKey>` from Config. A valid key bypasses the per-call x402 payment challenge (USDC on Ethereum mainnet) and counts against the key's monthly quota. An invalid, revoked, or expired key returns 401; an over-quota key returns 429. The shipped placeholder is exactly `al1_REPLACE_ME` — replace it after importing; never commit a real key into a shared workflow file.

## Setting the alert webhook

Any endpoint that accepts a POST with a JSON body `{"text": "..."}` works: a Discord or Slack incoming webhook URL is the usual choice. The Send Alert node can be swapped for n8n's native Telegram or Email nodes if preferred.

## Notes and limits

- **Combines two existing templates' routes, deliberately.** This is the Token Price Alert's batch read (without its change-threshold state — prices here are reported as-is, not compared to the last run) plus the Token Profile Screener's profile read (for one watch token instead of a list). If you only need one half, the single-purpose templates are cheaper per run.
- **The 5-token cap is the API's, enforced loudly.** Source: `getTokenPrices` throws a validation error above `TOKEN_PRICES_MAX` (5). Validate Config mirrors that check before the call so the failure names your Config, not an API 400.
- **Activity is window activity, never holders.** The profile's activity section counts Transfer events in the latest 2000 blocks (`TOKEN_PROFILE_ACTIVITY_WINDOW = 2000` in source) and the API labels it as such; the report repeats that framing.
- **Prices are on-chain DEX spot reads**, computed from Uniswap V2/V3 liquidity with no external price API. Thin or missing pools answer `found: false`; the report prints "no usable pool" with the API's note.
- **Always sends.** A run where every price is `found: false` still delivers a report saying so — silence is never used to imply success.
- Core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, Sticky Note). No custom or community packages.
