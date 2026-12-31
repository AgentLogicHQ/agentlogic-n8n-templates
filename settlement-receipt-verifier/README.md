# Settlement Receipt Verifier — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. You are the seller: a buyer says they paid. Send this workflow the payment's transaction hash (or the EIP-3009 authorizer + nonce), and it asks the API whether that payment actually settled on-chain, and where the proof is. It returns `confirmed` only when the API itself reports the payment settled with a proof attached; every other outcome returns `not_confirmed` with the API's outcome and a plain-language reason.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded. This workflow never moves money and never signs anything — it only reads, exactly like the API route it calls.

## What it does

1. Receives a POST on a webhook carrying one lookup key.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/settlement-receipt`
3. Interprets the response in a Code node using the API's own verdict fields (`settled`, `outcome`, `proof`).
4. Responds to the webhook caller with either a `confirmed` result (amount, payer, recipient taken from the API's `proof`) or a `not_confirmed` result with the outcome and the reason.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `settlement-receipt-verifier.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `settlement-receipt-check` on your n8n instance.

## What it does, step by step

1. **Webhook — Settlement Receipt Check** starts the run (POST, path `settlement-receipt-check`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build Receipt Query** builds the query string, adding each lookup and corroboration field only when non-empty.
4. **GET /settlement-receipt** calls the API with the `X-API-Key` header taken from Config.
5. **Interpret Receipt** reads the API response and sets `decision` to `confirmed` only when `settled` is `true` **and** `outcome` is `"settled"` (see "What counts as confirmed" below). It also builds the plain-language `reason` used on the not-confirmed branch, and carries the full raw response on its output as `receiptResponse`.
6. **Confirmed?** branches on `decision`:
   - True branch — **Confirmed Output** shapes the response from the API's `proof`, then **Respond — Confirmed** returns it.
   - False branch — **Not Confirmed Output** shapes the response, then **Respond — Not Confirmed** returns it.

## Webhook payload

Method: `POST`
Path: `settlement-receipt-check`
Content type: `application/json`

Supply **exactly one lookup key**: `tx`, OR `authorizer` + `nonce` together.

| Field | Required | Notes |
|---|---|---|
| `tx` | One of the two keys | Transaction hash, 0x-prefixed, 64 hex characters. Sent to the API as the `tx` query parameter. (The API's parameter is named `tx` — not `txHash` or `hash`.) |
| `authorizer` | With `nonce` | EIP-3009 authorizer (payer) address. Must be supplied together with `nonce`. |
| `nonce` | With `authorizer` | EIP-3009 authorization nonce, bytes32 (0x-prefixed, 64 hex characters). Must be supplied together with `authorizer`. |
| `payTo` | No | Optional corroboration: the recipient the payment was expected to go to. Sent only when non-empty. |
| `amount` | No | Optional corroboration: the expected amount **in raw units**, a non-negative integer (for example `5000` for 0.005 USDC). Sent only when non-empty; numbers are converted to strings. |
| `chain` | No | Chain to read: `base` (the API default), `ethereum`, `polygon`, `arbitrum` or `optimism`. Sent only when non-empty. |
| `fromBlock` / `toBlock` | No | Optional block window bounds for the authorizer + nonce log search. Sent only when non-empty. The window span is capped at 10000 blocks by the API, and the window actually searched is always stated in the API response. |

Example (tx key):

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/settlement-receipt-check" \
  -H "Content-Type: application/json" \
  -d '{
    "tx": "0x<64 hex chars>",
    "payTo": "0x<expected recipient>",
    "amount": "5000"
  }'
```

Example (authorizer + nonce key):

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/settlement-receipt-check" \
  -H "Content-Type: application/json" \
  -d '{
    "authorizer": "0x<payer address>",
    "nonce": "0x<64 hex chars>"
  }'
```

A bare request hash is **not** an accepted lookup key: the API rejects a request carrying only `requestHash`, with the reason stated (there is no global index of payments for a logical request, and a request hash does not appear on-chain). This template does not expose `requestHash`.

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the settlement-receipt call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

## How the API call is built

The **Build Receipt Query** Code node builds the query string: each of `tx`, `authorizer`, `nonce`, `payTo`, `amount`, `chain`, `fromBlock`, and `toBlock` is added only when non-empty.

The **GET /settlement-receipt** HTTP Request node then calls:

```text
https://chain-data-api.agentlogic.workers.dev/settlement-receipt?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

The API response base shape is:

```json
{
  "ok": true,
  "chain": "base",
  "chain_id": 8453,
  "asset": "0x833589fcd6eDb6E08f4c7C32D4f71b54bdA02913",
  "lookup_key": "tx",
  "outcome": "settled",
  "settled": true,
  "settled_state_consumed": null,
  "proof": {
    "tx_hash": "0x...",
    "block_number": 12345,
    "log_index": 3,
    "from": "0x...",
    "to": "0x...",
    "amount_raw": "5000",
    "nonce": "0x..."
  },
  "corroboration": {
    "expected_pay_to": null,
    "expected_amount_raw": null,
    "pay_to_matches": null,
    "amount_matches": null,
    "matches": null
  },
  "honest_limits": ["..."],
  "durationMs": 0
}
```

Depending on the lookup key and outcome, the response also carries some of: `tx` and `receipt` (tx key), `transfer_with_authorization`, `authorization_state` and `search_window` (authorizer + nonce key), and `reason`, `error`, `inconclusive_reads`, or `read_at` on the outcomes that produce them. Note the API's snake_case field names on this route (`chain_id`, `lookup_key`, `amount_raw`, `tx_hash`); the branch outputs below rename the few they surface to camelCase and say so.

With the tx key, the API verifies the transaction and its receipt and decodes the USDC settlement proof from the receipt's logs: either a `TransferWithAuthorization` event (on tokens that emit one) or the `AuthorizationUsed` + `Transfer` log pair a real USDC settlement emits. With the authorizer + nonce key, the API first checks the on-chain `authorizationState`; only when the authorization is consumed does it run the bounded log search for the proof.

## What counts as confirmed

Stated plainly, from the API source's own verdict fields — this workflow invents no rule of its own:

- **Confirmed** means the API returned `settled: true` **and** `outcome: "settled"`, which is the only combination under which the API attaches a non-null `proof` (with `tx_hash`, `block_number`, `from`, `to`, and `amount_raw`). The confirmed output's payer, recipient, and amount are copied from that `proof` object.
- Everything else is **not confirmed**, including two outcomes where `settled` is `true` but `proof` is `null`:
  - `settled_transfer_found_corroboration_mismatch` / `settled_state_consumed_proof_mismatch` — a settlement transfer was found, but it did not match the `payTo` / `amount` you supplied for corroboration.
  - `settled_state_consumed_proof_outside_search_window` — the authorization state is consumed (settled at the state level), but the proof event sits outside the block window the API searched, so the API provides no tx hash. It never fabricates one.
- The remaining outcomes are also not confirmed: `not_found` (tx key: transaction not found), `not_settled` (authorizer + nonce key: authorization state unconsumed), `pending` (tx found, no receipt yet), `failed` (receipt status failed), `tx_success_no_transfer_with_authorization` (tx succeeded but carried no USDC settlement proof), `indeterminate` (a required read failed; the failed read is named in `inconclusive_reads`), and `unsupported` (the requested chain is not one the API reads).

If you did not supply `payTo` / `amount`, the `corroboration` block reports its match fields as `null` (nothing was supplied to corroborate against) — that is not a mismatch.

## Response shapes

Confirmed branch — **Respond — Confirmed** returns:

```json
{
  "status": "confirmed",
  "outcome": "settled",
  "lookupKey": "tx",
  "chain": "base",
  "chainId": 8453,
  "txHash": "0x...",
  "blockNumber": 12345,
  "logIndex": 3,
  "payer": "0x...",
  "recipient": "0x...",
  "amountRaw": "5000",
  "nonce": "0x...",
  "corroboration": { "expected_pay_to": null, "expected_amount_raw": null, "pay_to_matches": null, "amount_matches": null, "matches": null }
}
```

`payer` is the proof's `from`, `recipient` is its `to`, and `amountRaw` is its `amount_raw` — the settled amount in raw units (USDC has 6 decimals, so `5000` is 0.005 USDC). This workflow does not convert units, because the API's proof does not carry a decimals-applied amount.

Not-confirmed branch — **Respond — Not Confirmed** returns:

```json
{
  "status": "not_confirmed",
  "found": false,
  "outcome": "not_found",
  "lookupKey": "tx",
  "chain": "base",
  "chainId": 8453,
  "settled": false,
  "settledStateConsumed": null,
  "proof": null,
  "reason": "The transaction was not found on-chain (outcome: not_found).",
  "authorizationState": null,
  "searchWindow": null,
  "corroboration": { "expected_pay_to": null, "expected_amount_raw": null, "pay_to_matches": null, "amount_matches": null, "matches": null }
}
```

`reason` is built by **Interpret Receipt** per outcome (the full mapping is in that node and summarised in "What counts as confirmed" above); when the API itself returns a `reason` or an `error`, that text is used or appended instead. On authorizer + nonce lookups, `authorizationState` and `searchWindow` carry the API's `authorization_state` and `search_window` blocks, so a not-confirmed answer still shows exactly what was checked and which block window was searched. The full raw API response is also carried on the **Interpret Receipt** output as `receiptResponse`, if you want to extend the workflow to log or forward it.

## Cost per run

US$0.005 per `/settlement-receipt` call. Each webhook execution makes one settlement-receipt call, so each verification costs **US$0.005**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the Chain Data API and counts the call against that key's monthly quota instead of charging per call through x402. An invalid, revoked or expired key returns 401 and an over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /settlement-receipt?tx=<tx hash>` or `?authorizer=<address>&nonce=<bytes32>` — settlement proof lookup (`{ok, chain, chain_id, asset, lookup_key, outcome, settled, settled_state_consumed, proof, tx, receipt, authorization_state, search_window, transfer_with_authorization, corroboration, honest_limits, durationMs}`). Optional `payTo`, `amount`, `chain`, `fromBlock`, and `toBlock` parameters exist on this endpoint and are exposed in this template's webhook payload.

## Notes and limits

- Exactly one lookup key. Supplying neither key, or only half of the authorizer + nonce pair, is a 400 validation error from the API, which fails the execution at the **GET /settlement-receipt** node. The same applies to malformed values (a `tx` that is not a 64-hex hash, an `amount` that is not a non-negative integer string, a `fromBlock` after `toBlock`, or a search window over 10000 blocks).
- The log search behind the authorizer + nonce key is window-bounded, and the searched window is always stated in the response (`search_window`). A not-found proof inside that window is not proof the payment never settled outside it — that is exactly the `settled_state_consumed_proof_outside_search_window` outcome, and this workflow reports it as not confirmed with that reason rather than guessing.
- `amount` corroboration is in raw units only, matching the API. If you pass a decimals-applied amount (for example `0.005` instead of `5000`), the API rejects it as malformed; if you pass the wrong raw figure, expect a corroboration-mismatch outcome.
- A `confirmed` result means the API found an on-chain USDC settlement matching the lookup key (and your corroboration fields, when supplied). It is a read of chain state at response time, not a guarantee about anything off-chain (what the payment was for, whether goods were delivered, and so on).
- The API's own `honest_limits` are returned on every response and carried through on the **Interpret Receipt** output inside `receiptResponse`; read them before relying on this check in a dispute.
- This template does not retry failed API calls, store results, or deduplicate submissions. Add those nodes yourself if your process needs them.
