# AgentLogic — Batch Settlement Verifier (n8n template)

Scheduled batch version of the Settlement Receipt Verifier: polls the Chain Data API's `/settlement-receipt` route for every transaction hash in a configurable list, reports which are settled, and flags any hash that stays unsettled past a configurable age. First-seen times are tracked in workflow static data.

**Status: STAGED (Dec 31, 2026).** Built and validated locally (JSON parse, connection integrity, code syntax, mocked logic simulations). Not published anywhere yet, and not yet imported into a live n8n instance.

## What it does

- Runs hourly (Schedule Trigger, editable).
- Calls `GET /settlement-receipt?tx=<hash>&chain=<chain>` once per configured hash.
- Classifies each hash as **settled**, **overdue** (still unsettled, first seen longer ago than `maxUnsettledAgeHours`), **young** (unsettled, still within the age limit), or **read error**.
- Sends one report to the Config `alertWebhookUrl` only when at least one hash is settled or overdue on that run.

## Import and set up

1. Import `batch-settlement-verifier.json` into n8n.
2. Open **Config — EDIT ME** and replace every placeholder (table below).
3. Leave the workflow inactive until Config is filled in, then activate it.
4. **Remove a hash from Config once its settlement is confirmed.** Otherwise it is re-polled — and re-charged — on every run, and re-reported as settled every run.

## What it does, step by step

1. **Schedule Trigger — Hourly** fires the run.
2. **Config — EDIT ME** (Set) supplies the run's configuration.
3. **Split Hashes** (Code) parses the comma-separated `txHashes` string into one item per hash. It throws if the list is empty.
4. **GET /settlement-receipt** (HTTP Request) polls the receipt for each hash.
5. **Evaluate Settlements** (Code) applies the confirmed rule (below), maintains the first-seen tracker in `$getWorkflowStaticData('global')`, classifies every hash, and builds the report text.
6. **Report Needed?** (IF) routes to **Send Alert** when the settled or overdue list is non-empty, otherwise to the **Nothing To Report** NoOp.

## First-seen tracking and the silent baseline

The tracker is a static-data object, `firstSeen: { "<lowercase tx hash>": <first-seen epoch ms> }`:

- A hash seen unsettled **for the first time** is recorded silently — that sighting is its baseline and it is listed as "first seen this run", never flagged as overdue on that run, whatever its real age.
- On later runs, age = now − first-seen. Age past `maxUnsettledAgeHours` (and still not confirmed) puts the hash on the overdue list.
- A **confirmed** hash is deleted from the tracker.
- A hash whose read **errors** is still given a first-seen time (so a persistently unreadable hash eventually surfaces as overdue rather than staying invisible), and the error is listed in the report when a report is sent.
- Static data survives restarts of the workflow but is per-workflow: re-importing the template resets all first-seen times.

## Config fields

| Field | Type | Meaning |
|---|---|---|
| `apiKey` | string | Your AgentLogic API key. Placeholder ships as `al1_REPLACE_ME`. Sent as the `X-API-Key` header on every call. |
| `txHashes` | string | Comma-separated settlement transaction hashes (0x + 64 hex characters). One `/settlement-receipt` call per hash per run. |
| `chain` | string | Chain slug: `base` (default), `ethereum`, `polygon`, `arbitrum`, `optimism`. |
| `maxUnsettledAgeHours` | number | Hours after first sighting before an unsettled hash is flagged overdue. Default 24. |
| `alertWebhookUrl` | string | Incoming webhook URL that accepts a JSON body of `{"text": "..."}` (Discord/Slack style). |

## How the API call is built

```
GET https://chain-data-api.agentlogic.workers.dev/settlement-receipt?tx=<hash>&chain=<chain>
Header: X-API-Key: <apiKey from Config>
```

This template uses the **tx-hash lookup key only**. The route also accepts an `authorizer` + `nonce` key (with optional `payTo`, `amount`, `fromBlock`, `toBlock` corroboration/window parameters) — that mode is what the single-check Settlement Receipt Verifier template covers; a Config list of authorizer/nonce pairs does not fit this template's list-of-hashes design.

## What counts as confirmed

**Confirmed requires `settled === true` AND `outcome === "settled"`** — the same source-verified rule as the Settlement Receipt Verifier template. This matters because the API (source: `payment-safety.js`) returns several outcomes with `settled: true` that are NOT counted here:

- `settled_transfer_found_corroboration_mismatch` — a transfer was found but did not match the expected payTo/amount; `proof` is null.
- `settled_state_consumed_proof_outside_search_window` — the authorization state is consumed, but the proof event sits outside the searched block window; no tx hash is provided.
- `settled_state_consumed_proof_mismatch` — consumed state with a mismatched proof event.

Those hashes stay on the unsettled side of this report (their outcome string is shown verbatim) until a run returns the plain `settled` outcome. Other unsettled outcomes include `not_found`, `not_settled`, `pending`, `failed`, `indeterminate`, `unsupported`, and `tx_success_no_transfer_with_authorization`.

## Response shape (from source)

`GET /settlement-receipt` returns:

```json
{
  "ok": true,
  "chain": "base",
  "chain_id": 8453,
  "asset": "0x...",
  "lookup_key": "tx",
  "outcome": "settled",
  "settled": true,
  "settled_state_consumed": null,
  "proof": { "tx_hash": "0x...", "block_number": 123, "log_index": 3, "from": "0x...", "to": "0x...", "amount_raw": "5000", "nonce": "0x..." },
  "tx": null,
  "receipt": null,
  "authorization_state": null,
  "search_window": { "from_block": 0, "to_block": 0, "span_blocks": 0, "max_span_blocks": 10000 },
  "transfer_with_authorization": null,
  "corroboration": null,
  "honest_limits": [],
  "durationMs": 123
}
```

(For the tx-hash key, `search_window` is only populated on the authorizer + nonce path; fields not relevant to the lookup return null.)

## Cost per run

`/settlement-receipt` is priced at **US$0.005 per call** (source: `PRICE_DEFAULTS.settlementReceipt = "$0.005"` in `worker.js`).

- Per run: hashes × US$0.005. Ten hashes = **US$0.05/run**.
- Hourly at ten hashes: US$1.20/day. Prune confirmed hashes from Config to keep the run cheap — see the setup note.

With an API key, calls count against the key's monthly quota instead of a per-call x402 payment.

## API-key auth

Every template call sends `X-API-Key: <apiKey>` from Config. A valid key bypasses the per-call x402 payment challenge (USDC on Base) and counts against the key's monthly quota. An invalid, revoked, or expired key returns 401; an over-quota key returns 429. The shipped placeholder is exactly `al1_REPLACE_ME` — replace it after importing; never commit a real key into a shared workflow file.

## Setting the alert webhook

Any endpoint that accepts a POST with a JSON body `{"text": "..."}` works: a Discord or Slack incoming webhook URL is the usual choice. The Send Alert node can be swapped for n8n's native Telegram or Email nodes if preferred.

## Notes and limits

- **First-seen is not the payment's real age.** The API response carries no settlement-request timestamp for a tx-hash lookup, so "age" can only mean "time since this workflow first saw the hash unsettled". A hash added to Config a week after the payment was sent starts its clock when added. This is the honest limit of the source data, and the report phrases ages as "first seen …h ago" for exactly that reason.
- **Settled hashes repeat until pruned.** A confirmed hash is reported on every run while it remains in Config (its tracker entry is deleted, but the poll is Config-driven). Prune it after the first settled report.
- **Reports are event-driven, not a heartbeat.** Runs where everything is young-and-unsettled send nothing. If you want a periodic full status regardless, route the Evaluate Settlements output straight to Send Alert and drop the IF — the full classification is always built.
- **Static data is per-workflow.** Duplicating or re-importing the workflow starts a fresh tracker; every unsettled hash gets one silent baseline run in the new copy.
- Core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, IF, NoOp, Sticky Note). No custom or community packages.
