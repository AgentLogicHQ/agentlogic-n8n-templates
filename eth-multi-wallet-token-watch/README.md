# AgentLogic — Multi-Wallet Token Watch (n8n template)

Scheduled watch over a configurable list of wallets for one token: every run reads each wallet's recent transfers of that token via the Chain Data API's `/token-transfers` route and compiles one digest of the movements, delivered to a configurable alert webhook. Quiet runs (no movements anywhere) send nothing.

**Status: STAGED (Dec 31, 2026).** Built and validated locally (JSON parse, connection integrity, code syntax, mocked logic simulations). Not published anywhere yet, and not yet imported into a live n8n instance.

## What it does

- Runs hourly (Schedule Trigger, editable).
- For each wallet in Config, calls `GET /token-transfers` restricted to the one configured token contract.
- Compiles every wallet's movements into a single digest message: per-wallet sections, each transfer marked IN or OUT relative to that wallet, with value, counterparties, block number, and tx hash.
- Sends the digest to the Config `alertWebhookUrl` only when at least one movement was found.

## Import and set up

1. Import `eth-multi-wallet-token-watch.json` into n8n.
2. Open **Config — EDIT ME** and replace every placeholder (table below).
3. Leave the workflow inactive until Config is filled in, then activate it.

## What it does, step by step

1. **Schedule Trigger — Hourly** fires the run.
2. **Config — EDIT ME** (Set) supplies the run's configuration.
3. **Split Wallets** (Code) parses the comma-separated `wallets` string into one item per wallet, carrying the token, chain, API key, and alert webhook URL. It throws if `wallets` is empty or `token` is unset (see the compromise note below).
4. **Get Token Transfers** (HTTP Request) calls `/token-transfers` once per wallet.
5. **Build Digest** (Code) pairs each response with its wallet by item order (a failed response may not echo the address), formats the per-wallet sections, counts total movements, and notes any wallet whose response was `truncated`.
6. **Movements Found?** (IF) routes to **Send Alert** (HTTP POST of `{"text": ...}` to the alert webhook) when the count is above zero, otherwise to the **No Movements** NoOp.

## Config fields

| Field | Type | Meaning |
|---|---|---|
| `apiKey` | string | Your AgentLogic API key. Placeholder ships as `al1_REPLACE_ME`. Sent as the `X-API-Key` header on every call. |
| `wallets` | string | Comma-separated wallet addresses. One `/token-transfers` call per wallet per run. |
| `token` | string | ONE ERC-20 token contract address. Required — see Notes and limits. Ships with the Ethereum USDC contract as an example value. |
| `chain` | string | Chain slug: `ethereum` (default), `ethereum`, `polygon`, `arbitrum`, `optimism`. |
| `alertWebhookUrl` | string | Incoming webhook URL that accepts a JSON body of `{"text": "..."}` (Discord/Slack style). |

## How the API call is built

```
GET https://chain-data-api.agentlogic.workers.dev/token-transfers?address=<wallet>&token=<token>&chain=<chain>
Header: X-API-Key: <apiKey from Config>
```

No `fromBlock` / `toBlock` is sent. Per the source (`chain.js`, `getTokenTransfers` → `resolveWindow` with `TRANSFERS_DEFAULT_WINDOW = 2000`), the API then scans the latest 2000 blocks; the maximum span the route accepts is 10000 blocks.

## Response shape (from source)

`GET /token-transfers` returns:

```json
{
  "ok": true,
  "chain": "base",
  "chainId": 8453,
  "address": "0x...",
  "token": "0x...",
  "tokensScanned": ["0x..."],
  "decimals": 6,
  "fromBlock": 123,
  "toBlock": 456,
  "count": 2,
  "truncated": false,
  "transfers": [
    { "token": "0x...", "from": "0x...", "to": "0x...", "valueRaw": "1000000", "value": "1.0", "blockNumber": 400, "transactionHash": "0x...", "logIndex": 3 }
  ],
  "durationMs": 123
}
```

Transfers are newest first, capped at 50 per call (`TRANSFERS_MAX = 50` in source), with `truncated: true` when more exist in the window. Because a single token is specified, `decimals` is that token's decimals and each transfer's `value` is decimals-applied.

## Cost per run

`/token-transfers` is priced at **US$0.002 per call** (source: `PRICE_DEFAULTS.tokenTransfers = "$0.002"` in `worker.js`).

- Per run: wallets × US$0.002. Five wallets = **US$0.01/run**.
- Hourly at five wallets: US$0.24/day.

With an API key, calls count against the key's monthly quota instead of a per-call x402 payment.

## API-key auth

Every template call sends `X-API-Key: <apiKey>` from Config. A valid key bypasses the per-call x402 payment challenge (USDC on Ethereum mainnet) and counts against the key's monthly quota. An invalid, revoked, or expired key returns 401; an over-quota key returns 429. The shipped placeholder is exactly `al1_REPLACE_ME` — replace it after importing; never commit a real key into a shared workflow file.

## Setting the alert webhook

Any endpoint that accepts a POST with a JSON body `{"text": "..."}` works: a Discord or Slack incoming webhook URL is the usual choice. The Send Alert node can be swapped for n8n's native Telegram or Email nodes if preferred.

## Notes and limits

- **Wallet-scoped by API design (the central compromise).** `/token-transfers` returns the transfers of ONE address (`address` is required in source); there is no global per-token transfer listing. Watching "a token across wallets" therefore means one API call per wallet, and only the wallets you list are covered. Wallets you do not list are invisible to this template.
- **The token is required, by design.** Without a `token` parameter the API scans only the chain's well-known token contracts (named in `tokensScanned`) and returns `value: null` for every transfer (decimals unknown). This template requires one token so every movement carries a decimals-applied `value`. To watch the well-known-token scan instead, use the Whale Transfer Alert pattern and drop the token parameter — but amounts will be raw-only outside the single-token case.
- **Window semantics.** Each run scans the then-latest 2000 blocks, whatever that covers in wall-clock time on the chosen chain (on Ethereum mainnet, roughly an hour; on Ethereum, roughly 6–7 hours). The digest header states the window per wallet from the response's `fromBlock`/`toBlock`.
- **No dedupe state.** Consecutive hourly windows overlap on slower chains, so the same transfer can appear in two digests. The template keeps no static data; if you need exactly-once alerting, lengthen the schedule or track tx hashes externally.
- **Cap of 50.** A very active wallet can exceed 50 transfers in the window; the digest flags that wallet's section as truncated rather than pretending the list is complete.
- **Failed reads are shown, not hidden.** A wallet whose call returns `ok: false` or an `error` gets a "could not read" line in its section.
- Core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, IF, NoOp, Sticky Note). No custom or community packages.
