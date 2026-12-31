# Polygon Allowance Monitor — AgentLogic Chain Data (n8n template)

Watch one ERC-20 allowance on **Polygon mainnet** on a schedule. Each
run reads the allowance that one owner wallet has granted one spender
for one token through the AgentLogic Chain Data API. If the allowance
changes in any way, the workflow posts one alert to your webhook.
Otherwise it does nothing. This is a security watch: an allowance that
grows, appears, goes unlimited, or is revoked without you expecting it
is exactly the kind of change worth hearing about.

This is the Polygon-preconfigured counterpart of the generic
Allowance Monitor template: the chain is set to `polygon` out of the
box and the token ships as the mainnet USDC contract as an example.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `polygon-allowance-monitor.json` (Workflows → Import from
   File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 6 hours;
   change it in the **Schedule — Every 6 Hours** node if you want a
   different cadence.

## Why every 6 hours

Mainnet approvals change rarely: an allowance only moves when the owner
signs an approve/transferFrom-related transaction or a spender spends
against it, and those are deliberate, infrequent events for most
wallets. A 6-hour poll catches any such change the same day at a
quarter of the hourly cost. Shorten the schedule if the wallet is
active or the approval is high-risk (each extra run costs US$0.001).

## What it does, step by step

1. **Schedule — Every 6 Hours** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Allowance** calls `GET /allowance` for the configured token,
   owner, and spender, with `chain=polygon`.
4. **Compare & Build Alert** compares this run with the previous
   snapshot stored in n8n workflow static data
   (`$getWorkflowStaticData('global')`): the exact raw allowance value,
   and the `unlimited` flag.
5. **Changes Found?** — if anything changed, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert
   text describes each change (increase, decrease, revocation, new
   approval, or a flag flip). If nothing changed, the run ends at the
   **No Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `tokenAddress` | The ERC-20 token contract address, as a `0x...` address. Ships as an example: mainnet USDC, `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359` — replace it if you are watching a different token. Other verified mainnet examples: WMATIC `0x0d500B1d8E8eF31E21C99d1Db9A6444d3ADf1270`, WETH `0x7ceB23fD6bC0adD59E62ac25578270cFf1b9f619`. |
| `ownerAddress` | The wallet that granted the allowance (the token owner), as a `0x...` address. Ships as the placeholder `0xYOUR_WALLET_ADDRESS` — replace it. |
| `spenderAddress` | The address the allowance was granted to, as a `0x...` address. Ships as the placeholder `0xSPENDER_ADDRESS` — replace it with the spender you approved, for example a DEX router or a bridge contract. |
| `chain` | Chain name for the API call. Pre-set to `polygon` (Polygon mainnet, chainId 137). The API also supports `base`, `ethereum`, `arbitrum`, and `optimism` if you retarget a copy. |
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
**Compare & Build Alert** node. Keep the **Changes Found?** IF in front
of it so you only get notified on changes.

## How the API call is built

The **Get Allowance** HTTP Request node builds the URL from Config:

```text
https://chain-data-api.agentlogic.workers.dev/allowance?token=<tokenAddress>&owner=<ownerAddress>&spender=<spenderAddress>&chain=polygon
```

All three address parameters are required by the API; `chain` selects
Polygon mainnet. Every call sends the header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shape, exactly as the source returns it:

```json
{
  "ok": true,
  "chain": "polygon",
  "chainId": 1,
  "token": "0x...",
  "owner": "0x...",
  "spender": "0x...",
  "decimals": 6,
  "allowanceRaw": "1000000",
  "allowance": "1",
  "unlimited": false,
  "durationMs": 0
}
```

`allowanceRaw` is the exact integer allowance in the token's smallest
unit, as a string; `allowance` is the same value with the token's
decimals applied, also as a string. `unlimited` is `true` when the
allowance is at or above 2^255 (the source treats anything in the top
half of the uint256 range as an effectively unlimited approval; the
canonical max-uint256 approval is 2^256 − 1).

## Cost per run

| Call | Price |
| --- | --- |
| `GET /allowance` | US$0.001 |

One call per run, so each run costs **US$0.001**. At the default 6-hour
schedule (4 runs per day): 4 × US$0.001 = **US$0.004 per day** (about
US$0.12 per 30 days).

With an API key these calls count against the key's monthly quota; the
figure above is the underlying per-call price for reference.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: <your apiKey from Config>
```

using the `apiKey` value from Config. A valid AgentLogic API key bypasses
the x402 payment challenge on the Chain Data API, and calls count against
that key's monthly quota instead of being paid per call at call time. An
invalid, revoked or expired key returns 401 and an over-quota key returns
429. Keep your key private: anyone with it can spend your quota. The
template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /allowance?token=<token contract>&owner=<owner>&spender=<spender>&chain=polygon`
  — ERC-20 allowance with an unlimited-approval flag
  (`{ok, chain, chainId, token, owner, spender, decimals, allowanceRaw, allowance, unlimited, durationMs}`).

## First-run baseline behaviour

The first run sends **no alert**, even if the allowance is unlimited. It
stores a baseline snapshot in workflow static data: the raw allowance,
the decimals-applied allowance, and the unlimited flag. Every later run
compares against that snapshot, updates it, and alerts on ANY change:

- any change in the exact raw allowance value — an increase, a decrease,
  a new approval granted from zero, or a **revocation** (a drop to 0,
  labelled as revoked in the alert), or
- the `unlimited` flag flipping in either direction. A finite →
  unlimited flip is labelled **SECURITY-CRITICAL** in the alert text,
  because the spender can then move the owner's full token balance
  without a further approval.

The raw value is compared as an integer string for equality and as a
BigInt for direction, never as a JavaScript float, so huge approvals are
compared exactly, with no floating-point rounding.

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- Changing `tokenAddress`, `ownerAddress`, `spenderAddress`, or `chain`
  mid-stream compares the new target against the old target's snapshot,
  which can produce one spurious alert (or a missed one). After changing
  the target, expect the next alert with that in mind, or reset the
  static data for a clean baseline.

## Notes and limits

- This template watches exactly one (token, owner, spender) triple — that
  is all the `/allowance` endpoint reads per call. To watch more
  approvals, import a copy per triple (each copy keeps its own static
  data and baseline).
- The compare step reads the earlier HTTP node's output by node name. Do
  not rename the HTTP node or the Config node without updating the
  expressions and the Code node to match.
- An allowance change is only seen at the next scheduled poll. This is a
  periodic watch, not a real-time event feed; an approval granted and
  fully spent between two polls would still be seen as a change (the
  value differs), but the intermediate state is not reconstructed.
- Polygon mainnet reads go through the API's public RPC route; a run
  can fail transiently if the upstream RPC does. There is no alert for a
  failed run.
- A malformed address in Config fails at the API with a 400 validation
  error (each address must be a 0x-prefixed 40-hex-character address —
  the shipped placeholders are deliberately not valid addresses, so the
  workflow cannot run meaningfully until they are replaced), which fails
  the execution at the **Get Allowance** node.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
