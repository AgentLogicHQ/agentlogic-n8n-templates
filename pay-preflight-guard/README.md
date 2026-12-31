# Pay Preflight Guard — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. Run it **before** your agent pays an x402 challenge: send it the wallet that would pay and the challenge details (or a seller URL whose unpaid 402 challenge the API fetches for you), and it returns a simple decision — `go` or `no-go` — mapped from the API's own preflight verdict, with the API's hard failures in `reasons` and its could-not-determine reads kept separate in `warnings`.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded. This workflow never pays anything and never signs anything: the API route it calls is a read only, and so is this template.

## What it does

1. Receives a POST on a webhook carrying the wallet and the intended payment's challenge details.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/pay-preflight`
3. Maps the API's verdict to a decision in a Code node: `go` only when the verdict is `ready`.
4. Responds to the webhook caller with either a `go` result or a `no-go` result, each carrying `reasons` and `warnings`.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `pay-preflight-guard.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `pay-preflight-check` on your n8n instance.

## What it does, step by step

1. **Webhook — Pay Preflight Check** starts the run (POST, path `pay-preflight-check`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build Preflight Query** builds the query string: `wallet` is always set; `seller` is set when supplied, otherwise the explicit challenge fields (`network`, `asset`, `amount`, `payTo`) are added when non-empty; `nonce` is added when non-empty.
4. **GET /pay-preflight** calls the API with the `X-API-Key` header taken from Config.
5. **Interpret Preflight** reads the API response, sets `decision` to `go` only when `verdict` is `"ready"`, and builds `reasons` (hard failures) and `warnings` (inconclusive or skipped checks) from the API's own check fields. It also carries the full raw response on its output as `preflightResponse`.
6. **Go?** branches on `decision`:
   - True branch — **Go Output** shapes the response, then **Respond — Go** returns it.
   - False branch — **No-Go Output** shapes the response, then **Respond — No-Go** returns it.

## Webhook payload

Method: `POST`
Path: `pay-preflight-check`
Content type: `application/json`

`wallet` is always required. Then supply **either** `seller` **or** all four explicit challenge fields.

| Field | Required | Notes |
|---|---|---|
| `wallet` | Yes | The buyer wallet that would pay the challenge, 0x-prefixed, 40 hex characters. Sent to the API as the required `wallet` query parameter. |
| `seller` | One of the two forms | A seller URL whose unpaid 402 challenge the API fetches and checks. When `seller` is non-empty, this template sends it instead of the explicit challenge fields. |
| `network` | With the explicit form | The challenge's network, CAIP-2 form (for example `eip155:8453` for Base; a bare chain id or a chain key such as `base` also resolves). |
| `asset` | With the explicit form | The challenge's asset contract address. Preflight only vouches for the chain's USDC contract; any other asset returns verdict `unsupported`. |
| `amount` | With the explicit form | The challenge amount **in raw units**, a non-negative integer string (for example `2000` for 0.002 USDC). |
| `payTo` | With the explicit form | The challenge's recipient address. |
| `nonce` | No | The EIP-3009 authorization nonce (bytes32) you are about to use. When supplied, the API checks its on-chain `authorizationState`. When omitted, the nonce check is labelled `not_checked` by the API and surfaces here as a warning, not a failure. |

Example (explicit challenge fields):

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/pay-preflight-check" \
  -H "Content-Type: application/json" \
  -d '{
    "wallet": "0x<buyer wallet>",
    "network": "eip155:8453",
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "amount": "2000",
    "payTo": "0x<recipient>"
  }'
```

Example (seller-fetched challenge):

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/pay-preflight-check" \
  -H "Content-Type: application/json" \
  -d '{
    "wallet": "0x<buyer wallet>",
    "seller": "https://seller.example/paid-resource",
    "nonce": "0x<64 hex chars>"
  }'
```

Note what the payload does **not** contain: there is no free-standing recipient / amount / token / chain field set of this workflow's own invention. The fields are exactly what the API's `runPreflight` accepts — `wallet`, plus `seller` or the challenge's own `network` / `asset` / `amount` / `payTo`, plus the optional `nonce`. The asset is a contract address (the API checks it against the chain's USDC), and the chain is identified by the challenge's `network`, not by a separate `chain` parameter — this endpoint has no `chain` parameter.

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the preflight call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

## How the API call is built

The **Build Preflight Query** Code node builds the query string:

- `wallet` is always set, from the webhook body's `wallet`.
- If `seller` is non-empty, `seller` is set and the explicit challenge fields are not sent.
- Otherwise `network`, `asset`, `amount`, and `payTo` are added when non-empty.
- `nonce` is added when non-empty.

The **GET /pay-preflight** HTTP Request node then calls:

```text
https://chain-data-api.agentlogic.workers.dev/pay-preflight?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

The API runs six checks and returns them individually — nothing is collapsed into one opaque score. The response base shape is:

```json
{
  "ok": true,
  "wallet": "0x...",
  "challenge_source": "caller-supplied",
  "challenge": {
    "source": "caller-supplied",
    "seller_url": null,
    "fetched_at": null,
    "scheme": "exact",
    "network": "eip155:8453",
    "asset": "0x...",
    "amount_raw": "2000",
    "pay_to": "0x...",
    "max_timeout_seconds": null,
    "token_name": null,
    "token_version": null,
    "chain": "base",
    "chain_id": 8453
  },
  "checks": {
    "support": { "supported": true, "chain": "base", "chain_id": 8453, "asset_symbol": "USDC", "asset": "0x..." },
    "balance": { "balance_raw": "10000", "balance": "0.01", "decimals": 6, "required_raw": "2000", "sufficient": true, "shortfall_raw": null },
    "nonce": { "status": "not_checked", "reason": "no nonce supplied; ..." },
    "facilitator": { "status": "live", "probed": "chain-data-config", "facilitator_url": "https://...", "reason": null },
    "gas": { "buyer_gas_required": false, "statement": "The x402 exact scheme needs NO buyer gas: ..." },
    "freshness": { "label": "unverifiable", "fetched_at": null, "remaining_seconds": null, "note": "Caller-supplied challenge fields cannot be freshness-verified; ..." }
  },
  "verdict": "ready",
  "failing_fields": [],
  "inconclusive_reads": [],
  "nonce_already_used": false,
  "durationMs": 0
}
```

The six checks, as the API performs them: **support** (the challenge's network is a chain the API reads, and its asset is that chain's USDC), **balance** (the wallet's USDC balance against the challenge amount, with `shortfall_raw` when insufficient), **nonce** (the supplied nonce's on-chain `authorizationState`; `not_checked` when no nonce was supplied), **facilitator** (a liveness probe of the facilitator's `/supported` endpoint: `live`, `unreachable`, or `unknown`), **gas** (a statement, not a gate: the x402 exact scheme needs no buyer gas, because the facilitator broadcasts the EIP-3009 authorization), and **freshness** (`seller-fetched` challenges carry a capture time and a server-computed `remaining_seconds`; caller-supplied challenges are labelled `unverifiable`).

Two early-return shapes exist and this workflow handles both: when the challenge cannot be fetched or parsed, the response has `challenge: null`, `checks: {}`, verdict `indeterminate`, and a `challenge_error`; when the network or asset is unsupported, the response stops after the support check with verdict `unsupported` and only the `support` check present (and no `nonce_already_used` field — the outputs below report it as `null` in that case).

## Decision rules, in plain language

The API's verdict is composed by its source as: `not_ready` when any check hard-fails, else `indeterminate` when any read was inconclusive, else `ready`; `unsupported` is returned directly for an unsupported network or asset. This workflow's mapping is deliberately strict:

- `decision` is `go` **only** when `verdict` is `"ready"`.
- `not_ready`, `indeterminate`, and `unsupported` all route to `no-go`. An `indeterminate` verdict means the API could not determine something — this guard treats "could not determine" as a stop, not a pass. If you want a softer policy, the raw `verdict` is included in both outputs so you can re-branch on it.

Hard failures vs warnings — the distinction comes from the API's own fields and is preserved in the outputs:

- **Hard failures** are the entries in the API's `failing_fields` (any of `balance`, `nonce`, `facilitator`, and on the unsupported early return, `network` or `asset`). Each becomes a `reasons` entry built from that check's own figures: the balance entry carries the wallet balance, the required raw amount, and `shortfall_raw`; the nonce entry carries the API's own warning text verbatim ("This authorization nonce is already consumed on-chain. Do NOT sign another payment with it before checking the settlement receipt (GET /settlement-receipt) — re-signing is how double-pays happen."); the facilitator entry records probe status `unreachable`. An `unsupported` verdict adds the support check's `reason` verbatim, and an unfetchable challenge adds `challenge_error`.
- **Warnings** are the entries in the API's `inconclusive_reads` (reads that failed or could not be determined: `balance`, `nonce`, `facilitator`, `challenge_fetch`), each with the underlying error or reason when the check provides one. Two standing warnings are also surfaced whenever they apply, on both branches: the nonce check's `not_checked` reason when no nonce was supplied, and the freshness check's note when the challenge was caller-supplied (freshness `unverifiable`). Warnings never turn a `ready` verdict into a `no-go` by themselves — a `ready` verdict by construction has no inconclusive reads — but they tell you what was not verified on a `go`.

## Response shapes

Go branch — **Respond — Go** returns:

```json
{
  "decision": "go",
  "verdict": "ready",
  "wallet": "0x...",
  "challengeSource": "caller-supplied",
  "challenge": { "network": "eip155:8453", "asset": "0x...", "amount_raw": "2000", "pay_to": "0x...", "chain": "base", "chain_id": 8453 },
  "failingFields": [],
  "inconclusiveReads": [],
  "nonceAlreadyUsed": false,
  "reasons": ["Verdict \"ready\": the support, balance, nonce, facilitator and freshness checks completed with no failing fields and no inconclusive reads."],
  "warnings": ["Nonce not checked: no nonce supplied; pass the EIP-3009 authorization nonce you are about to use to have it checked"]
}
```

(The `challenge` object above is abbreviated; the workflow passes the API's challenge object through whole.)

No-go branch — **Respond — No-Go** returns the same shape with `decision: "no-go"` and the actual verdict and findings, for example:

```json
{
  "decision": "no-go",
  "verdict": "not_ready",
  "wallet": "0x...",
  "challengeSource": "caller-supplied",
  "challenge": { "network": "eip155:8453", "asset": "0x...", "amount_raw": "2000", "pay_to": "0x...", "chain": "base", "chain_id": 8453 },
  "failingFields": ["balance"],
  "inconclusiveReads": [],
  "nonceAlreadyUsed": false,
  "reasons": ["Balance: wallet USDC balance 0.0001 (raw 100) is below the required raw amount 2000 (shortfall_raw: 1900)."],
  "warnings": []
}
```

The full raw preflight response is also carried on the **Interpret Preflight** output as `preflightResponse`, if you want to extend the workflow to log or forward the individual checks.

## Cost per run

US$0.002 per `/pay-preflight` call. Each webhook execution makes one preflight call, so each guard check costs **US$0.002**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the Chain Data API and counts the call against that key's monthly quota instead of charging per call through x402. An invalid, revoked or expired key returns 401 and an over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /pay-preflight?wallet=<buyer wallet>` plus either `seller=<seller URL>` or `network=<CAIP-2>&asset=<contract>&amount=<raw units>&payTo=<address>`, with optional `nonce` — payment preflight (`{ok, wallet, challenge_source, challenge, checks (support, balance, nonce, facilitator, gas, freshness), verdict, failing_fields, inconclusive_reads, nonce_already_used, durationMs}`).

## Notes and limits

- Missing input fails at the API, not in this workflow: no `wallet`, or neither `seller` nor the complete explicit field set (`network`, `asset`, `amount`, `payTo`), is a 400 validation error, which fails the execution at the **GET /pay-preflight** node. The same applies to a malformed `wallet` / `asset` / `payTo` address, a non-integer `amount`, or a malformed `nonce`.
- Preflight only vouches for USDC challenges on the chains the API reads (Base, Ethereum, Polygon, Arbitrum, Optimism). Any other asset or network returns verdict `unsupported` — a `no-go` here, with the API's reason.
- The facilitator probed is the API's own configured facilitator, unless a seller-fetched challenge names its own facilitator, in which case that one is probed and labelled `challenge-named` in the check. The seller's actual facilitator may still differ; the check says which one was probed.
- Freshness is only verifiable for seller-fetched challenges. A caller-supplied challenge carries no verified capture time, so a `go` on the explicit-field form means the figures checked out — it does not mean the challenge is still within its payment window.
- A `go` is a point-in-time read: balances, nonce state, and facilitator liveness can change between this check and the payment. The verdict is valid at the response's read times, which the individual checks carry in the raw response (`preflightResponse` on the **Interpret Preflight** output).
- Supplying `nonce` is strongly recommended when you have one: it is the only way the already-consumed-nonce double-pay trap is checked. Without it, every output carries the `not_checked` warning so the gap is visible rather than silent.
- This template does not retry failed API calls, store results, or deduplicate submissions. Add those nodes yourself if your process needs them.
