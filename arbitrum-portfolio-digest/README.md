# AgentLogic — Arbitrum Portfolio Digest (n8n template)

A staged, importable n8n workflow template. It is **not published or deployed** — import the JSON into your own n8n instance, fill in the Config node, and activate it yourself.

File: `arbitrum-portfolio-digest.json`

This is the Arbitrum-mainnet counterpart of the Portfolio Digest template: same structure and conventions, preconfigured for Arbitrum (chain slug `arbitrum`, chainId 42161).

Uses core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, IF, Sticky Note). No custom or community packages, and no credentials are embedded in the workflow.

## What it does

Once a day (default schedule), the workflow sends **one** digest message covering every wallet in Config, on Arbitrum One only:

1. **Schedule Trigger — Daily** starts the run (default 09:00 in your n8n instance's timezone).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Split Wallets** (Code) splits the comma-separated `wallets` list into one item per wallet.
4. **Get Balances** (HTTP Request) calls `GET /balances?address=<wallet>` once per wallet. n8n runs the HTTP node once per incoming item automatically. That endpoint takes **no `chain` parameter** — it returns the native balance on all five supported chains in one call — so the digest filters the response client-side to the `arbitrum` entry for the native ETH balance.
5. **Split Token Pairs** (Code) emits one work item per wallet × token pair from Config (or a single sentinel item when `tokens` is empty, so the run still reaches the digest).
6. **Has Tokens?** (IF) routes real pairs to **Get Token Balances** and the sentinel straight to the digest.
7. **Get Token Balances** (HTTP Request) calls `GET /token-balance?address=<wallet>&token=<token>&chain=arbitrum` once per pair.
8. **Build Digest** (Code, runs once for all items) compiles one message: per wallet, the ETH balance from the `arbitrum` entry of the `/balances` response, then each tracked token balance. It reads the two HTTP stages' outputs back by node name, so it works whether or not the token stage ran.
9. **Send Alert** (HTTP Request) POSTs the digest as JSON `{"text": "<digest>"}` to your alert webhook.

This is a digest template: it **always sends**, every run. There is no baseline and no change detection.

## Import and set up

1. In n8n, import `arbitrum-portfolio-digest.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Run it once manually to confirm the digest arrives, then activate the workflow.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `wallets` | Comma-separated wallet addresses (`0x...`), e.g. `0xabc..., 0xdef...`. One `/balances` call per wallet. Ships as the placeholders `0xYOUR_WALLET_ADDRESS_1, 0xYOUR_WALLET_ADDRESS_2` — replace them. |
| `tokens` | Comma-separated ERC-20 token contract addresses to read for every wallet, on Arbitrum. Ships with two verified Arbitrum-mainnet examples: USDC `0xaf88d065e77c8cC2239327C5EDb3A432268e5831` and WETH `0x82aF49447D8a07e3bd95BD0d56f35241523fBab1` (from the API source's well-known token table; WETH on Arbitrum One is `0x912CE59144191C1204E64559FE8253a0e49E6548`). May be left empty: then no token calls are made and the digest says "none configured" per wallet. |
| `chain` | Fixed to `arbitrum` in this template (Arbitrum One, chainId 42161). The native balance is filtered from the `/balances` response to the `arbitrum` entry; token balances are read with `chain=arbitrum`. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/incoming-webhook` — replace it. See the next section. |

Note on list format: the existing AgentLogic templates store lists in Config as comma-separated strings (see Token Profile Screener), and the split Code nodes turn them into per-item work. That convention is kept here rather than embedding raw JSON arrays in the Set node.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord reads a `content` field rather than `text`; either rename the body field in the Send Alert node's JSON body from `text` to `content`, or use a Slack-compatible webhook bridge. The digest text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of **Build Digest**.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config (each split item carries it into its HTTP node). A valid AgentLogic API key bypasses the x402 payment challenge on the Chain Data API, and calls count against that key's monthly quota instead of being paid per call at call time. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoints used:

- `GET /balances?address=<0x address>` — native balance on **all five** supported chains in one call: `{ok, address, balances: [{chain, chainId, symbol, balanceWei, balance, error}], durationMs}`. Per-chain fault tolerance: a chain whose RPC is down reports an `error` entry instead of failing the call. **This endpoint takes no `chain` parameter** (verified in the API source: its handler reads only `address`), so the workflow does not send one; the digest filters `balances` to the entry where `chain` is `arbitrum`.
- `GET /token-balance?address=<addr>&token=<token contract>&chain=arbitrum` — only for configured tokens. ERC-20 balance with decimals applied plus the raw value: `{ok, chain, chainId, address, token, decimals, balanceRaw, balance, durationMs}`. Note: this response carries **no token symbol**, so digest lines name the token by its contract address.

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /balances` (per wallet) | US$0.003 |
| `GET /token-balance` (per wallet × token pair) | US$0.002 |

Formula: `wallets × US$0.003 + (wallets × tokens) × US$0.002 = cost per run`.

Worked example — 2 wallets + 2 tokens:

- Balances: 2 × US$0.003 = US$0.006
- Token balances: 4 pairs × US$0.002 = US$0.008
- **Total: US$0.014 per run** — on the default daily schedule, US$0.014/day (about US$0.42 per 30 days).

More examples: 1 wallet, no tokens = US$0.003/run. 3 wallets + 3 tokens = 3 × $0.003 + 9 × $0.002 = US$0.027/run.

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference.

## Notes and limits

- **`/balances` reads all five chains; the digest reports Arbitrum only.** The API offers no per-chain variant of `/balances`, and its price is the same either way. The other four chains' entries are returned by the call and ignored by the digest. (The single-chain `/balance` endpoint exists at US$0.001, but this template follows the `/balances` design and price above — that is the compromise the API's shape forces here.)
- **No token symbols.** `/token-balance` returns no `symbol` field, so the digest identifies tokens by contract address and shows `balance`, `balanceRaw`, and `decimals` exactly as returned. The USDC/WETH names above are labels for the shipped example addresses only; the workflow does not look symbols up.
- **Per-item failures surface, they do not fail the run or vanish.** If the `arbitrum` entry in a `/balances` response carries an `error`, the digest prints "could not read" with that error for that wallet. A token read that returns `ok: false`, no balance, or no response at all is likewise listed for that wallet × token pair as "could not read" / "unavailable".
- **The digest always sends.** A quiet portfolio and a busy one produce the same-shaped message. If you only want alerts on movement, see the Wallet Watch template instead.
- **Node names are load-bearing.** The digest reads `$('Get Balances')` and `$('Get Token Balances')` by name and tolerates the token node not having run. Do not rename the HTTP nodes or the Config node without updating the Code nodes to match.
- **Keep it inactive until Config is real.** With the placeholder key, wallet addresses, and webhook in place, runs will fail — that is intentional. Fill in Config first, run it once manually, then activate.
