# Token Info Lookup — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. Send it an
ERC-20 token contract address, and it returns the token's metadata
(name, symbol, decimals, total supply) together with its current
on-chain DEX spot price in USD, as one combined webhook response. A
token with no usable DEX pool is a normal answer, not an error: the
price side of the response reports `priceFound: false` and
`priceUsd: null` instead of failing the execution or inventing a price.

This is a staged template file. It is not published, deployed, or
connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/token-info`
3. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/token-price`
4. Combines both responses in a Code node, flattening the metadata and
   the headline price fields and carrying both raw responses.
5. Responds to the webhook caller with the combined lookup result.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, Respond
to Webhook, and Sticky Note. There are no custom or community packages
and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `token-info-lookup.json` (Workflows → Import from
   File).
2. Open the **Config — EDIT ME** node and set the one setting described
   below.
3. Activate the workflow.
4. POST to the webhook path `token-info-lookup` on your n8n instance.

## What it does, step by step

1. **Webhook — Token Info Lookup** starts the run (POST, path
   `token-info-lookup`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the
   incoming webhook body (it keeps the other input fields), so the rest
   of the workflow can use the payload and the setting together.
3. **Build Token Query** builds the query string: `token` is always set,
   and `chain` is added only when non-empty. Both API endpoints take the
   same `token` and `chain` parameters, so one query string serves the
   first call.
4. **GET /token-info** calls the API with the `X-API-Key` header taken
   from Config.
5. **GET /token-price** calls the price endpoint for the same token and
   chain. It reads the token, the chain, and the API key from the
   **Build Token Query** and **Config — EDIT ME** nodes by name, because
   its input at that point is the `/token-info` response, not the
   original payload.
6. **Format Result** combines the two API responses into the single
   lookup result (see "Response shapes").
7. **Respond — Lookup** returns that result as the webhook response.

## Webhook payload

Method: `POST`
Path: `token-info-lookup`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `token` | Yes | The ERC-20 token contract address, as a `0x...` address. Sent to both API endpoints as the required `token` query parameter. |
| `chain` | No | Sent to the API only when non-empty. When omitted, the API defaults to `base`. The API supports `base`, `ethereum`, `polygon`, `arbitrum`, and `optimism`. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/token-info-lookup" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "chain": "base"
  }'
```

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it
directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key. It is sent on both API calls as the `X-API-Key` header. It ships as the placeholder `al1_REPLACE_ME` — replace it; never commit or share a real key. |

## How the API calls are built

The **Build Token Query** Code node builds the query string:

- `token` is always set, from the webhook body's `token`.
- `chain` is added only when non-empty.

The **GET /token-info** HTTP Request node then calls:

```text
https://chain-data-api.agentlogic.workers.dev/token-info?<query>
```

and the **GET /token-price** node calls:

```text
https://chain-data-api.agentlogic.workers.dev/token-price?token=<token>&chain=<chain or base>
```

both with header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shapes, exactly as the source returns them:

`/token-info`:

```json
{
  "ok": true,
  "chain": "base",
  "chainId": 8453,
  "token": "0x...",
  "name": "USD Coin",
  "symbol": "USDC",
  "decimals": 6,
  "totalSupplyRaw": "1000000000000",
  "totalSupply": "1000000",
  "durationMs": 0
}
```

`totalSupplyRaw` is the exact integer total supply in the token's
smallest unit, as a string; `totalSupply` is the same value with the
token's decimals applied, also as a string.

`/token-price` (price found):

```json
{
  "ok": true,
  "chain": "base",
  "chainId": 8453,
  "token": "0x...",
  "source": "on-chain DEX spot",
  "found": true,
  "symbol": "USDC",
  "priceUsd": "1.0001",
  "pool": {
    "dex": "uniswap-v3",
    "address": "0x...",
    "feeTier": 100,
    "quoteToken": "0x...",
    "quoteSymbol": "WETH"
  },
  "reserves": {
    "tokenReserve": "1000000",
    "quoteReserve": "300"
  },
  "depthQuoteUsd": "300000",
  "note": "Spot price computed from on-chain DEX liquidity ...",
  "durationMs": 0
}
```

`/token-price` (no usable pool): the same identity fields with
`found: false`, `symbol` as read (or `null`), `priceUsd: null`, and a
`note` giving the reason — and no `pool`, `reserves`, or
`depthQuoteUsd` fields. The price is computed on-chain from Uniswap
V2/V3 liquidity against the chain's wrapped native token and major
stablecoins, with no external price API; when no usable pool exists the
API never fabricates a price.

## Response shapes

**Respond — Lookup** returns one combined object:

```json
{
  "token": "0x...",
  "chain": "base",
  "chainId": 8453,
  "name": "USD Coin",
  "symbol": "USDC",
  "decimals": 6,
  "totalSupplyRaw": "1000000000000",
  "totalSupply": "1000000",
  "priceFound": true,
  "priceUsd": "1.0001",
  "priceSymbol": "USDC",
  "pool": { "dex": "uniswap-v3", "address": "0x...", "feeTier": 100, "quoteToken": "0x...", "quoteSymbol": "WETH" },
  "reserves": { "tokenReserve": "1000000", "quoteReserve": "300" },
  "depthQuoteUsd": "300000",
  "priceSource": "on-chain DEX spot",
  "priceNote": "Spot price computed from on-chain DEX liquidity ...",
  "infoResponse": { "...": "the full raw /token-info response" },
  "priceResponse": { "...": "the full raw /token-price response" }
}
```

When no price is found, `priceFound` is `false`, `priceUsd` is `null`,
and `pool`, `reserves`, and `depthQuoteUsd` are `null` (the workflow
fills them with `null` because the API omits those fields in the
not-found shape); `priceNote` carries the API's reason. The metadata
fields are unaffected. The full raw responses ride along as
`infoResponse` and `priceResponse` if you want to extend the workflow
to log or forward them.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /token-info` | US$0.002 |
| `GET /token-price` | US$0.003 |

Each webhook execution makes both calls, so each lookup costs
US$0.002 + US$0.003 = **US$0.005**, subject to your API key's monthly
quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as
the `X-API-Key` header. A valid key
bypasses the x402 payment challenge on the Chain Data API and counts
the call against that key's monthly quota instead of charging per call
through x402. An invalid, revoked or expired key returns 401 and an
over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real
key is embedded, and no n8n credentials are stored in the workflow file.
Keep your key private: anyone with it can spend your quota.

API base used by the calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoints used:

- `GET /token-info?token=<token contract>` — ERC-20 metadata
  (`{ok, chain, chainId, token, name, symbol, decimals, totalSupplyRaw, totalSupply, durationMs}`).
  Optional `chain` parameter.
- `GET /token-price?token=<token contract>` — on-chain DEX spot price in
  USD (`{ok, chain, chainId, token, source, found, symbol, priceUsd,
  pool, reserves, depthQuoteUsd, note, durationMs}`; the not-found shape
  omits `pool`, `reserves`, and `depthQuoteUsd`). Optional `chain`
  parameter.

## Notes and limits

- **Two endpoints, not one.** The API has no single endpoint that
  returns metadata plus price in one call for this purpose — `/token-info`
  returns metadata only and `/token-price` returns the price only — so
  this quick lookup makes both calls and combines them. (The API's
  `/token-profile` endpoint does compose metadata and price, but it also
  runs a bounded transfer-activity scan and costs US$0.005 for a heavier
  result than a quick lookup needs; this template uses the two direct
  endpoints instead, for the same US$0.005 total.)
- The spot price is an indicative read from the deepest on-chain pool
  the API finds, not an execution price: the source's own note says
  spot prices move between blocks and thin pools are easy to move.
  `depthQuoteUsd` and `reserves` are included in the response so a
  caller can judge how much to trust the price.
- A token contract that does not answer the standard ERC-20 metadata
  calls on the chosen chain fails the `/token-info` call (the source
  throws when a contract returns no data), which fails the execution at
  the **GET /token-info** node. A malformed `token` fails at either API
  call with a 400 validation error (the token must be a 0x-prefixed
  40-hex-character address). This template does not pre-validate the
  payload; send a real token address on every call.
- A missing `token` in the webhook body fails at the API with a 400
  (the parameter is required), which fails the execution at the
  **GET /token-info** node.
- The **Format Result** node reads the two HTTP nodes' outputs by node
  name. Do not rename the HTTP nodes, the **Build Token Query** node, or
  the Config node without updating the expressions and the Code node to
  match.
- This template does not retry failed API calls, cache results, or
  deduplicate submissions. Add those nodes yourself if your process
  needs them.
