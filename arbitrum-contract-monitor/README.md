# Arbitrum Contract Monitor — AgentLogic Chain Data (n8n template)

Poll one Arbitrum One contract view call on a schedule through the
AgentLogic Chain Data API and alert only when the returned value changes
— or, in threshold mode, only when it crosses your threshold. You supply
the raw calldata for the call yourself; the workflow makes the call,
decodes a single-word return as a uint256, and compares it against the
previous run's value stored in n8n workflow static data.

This is the Arbitrum-mainnet-preconfigured counterpart of the
[Contract Value Monitor](../contract-value-monitor/) template: same
structure and behaviour, with `chain` defaulted to `arbitrum`.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
IF, Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

A staged, importable template. It is **not published or deployed** —
import the JSON into your own n8n instance, fill in the Config node,
and activate it yourself.

## Import and set up

1. In n8n, import `arbitrum-contract-monitor.json` (Workflows → Import
   from File).
2. Open the **Config — EDIT ME** node and fill in every field below —
   including building the `callData` for your contract's function (see
   the Config table).
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change
   it in the **Schedule — Every Hour** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Contract Read** calls `GET /contract-read` with your contract
   address, your calldata, and `chain=arbitrum`.
4. **Decode & Compare** reads the response's `returnData` (the raw hex
   return data). If it is exactly one 32-byte word, it is interpreted
   as a uint256 using BigInt — no float conversion, so values above
   2^53 stay exact. The node compares the result with the previous
   snapshot in workflow static data (`$getWorkflowStaticData('global')`):
   - in `change` mode, any different value alerts (multi-word returns
     are compared as raw hex instead);
   - in `threshold` mode, only a crossing of `thresholdValue` alerts.
   Either way, the snapshot is updated to the current run's value.
5. **Value Changed?** — if the comparison produced an alert, **Send
   Alert** POSTs `{"text": "<alertText>"}` to your alert webhook,
   describing the old value, the new value, and the raw return data.
   If not, the run ends at the **No Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `contractAddress` | The Arbitrum One contract to call, as a `0x...` address. Ships as the placeholder `0xYOUR_CONTRACT_ADDRESS` — replace it with your contract. |
| `callData` | The 0x-encoded calldata for the view call: the 4-byte function selector followed by the ABI-encoded arguments, as one hex string (max 4096 bytes, per the API). Ships with `0x18160ddd` — the standard ERC-20 `totalSupply()` function selector, with no arguments — as the worked example. **You build this yourself** for any other function — see the note below the table. |
| `chain` | Chain name for the API call. Default: `arbitrum` (Arbitrum One, chainId 42161). |
| `alertMode` | `change` or `threshold`. `change`: alert on any change versus the previous run. `threshold`: alert only on the run where the value crosses `thresholdValue`. |
| `thresholdValue` | The threshold for threshold mode, as a **decimal integer string** (for example `"1000000"`). It is a string on purpose: the value is compared with BigInt, and a JSON number would lose precision above 2^53. Ignored in change mode. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

**Building `callData`:** the workflow does not encode function calls for
you — there is no ABI handling in it. Take your contract's ABI, pick the
view/pure function you want to poll, and encode the call with any
contract ABI tool: an ABI encoder in your wallet or block explorer's
contract page, an online ABI calldata encoder, or a one-off script with
ethers/viem (`encodeFunctionData`). Paste the resulting `0x...` string
into `callData`. The shipped example is `totalSupply()` — selector
`0x18160ddd` and no argument words, because `totalSupply()` takes no
arguments. For a function with arguments, append one 32-byte word per
argument after the selector.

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
**Decode & Compare** node. Keep the **Value Changed?** IF in front of
it so you only get notified on changes and crossings.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config. A valid AgentLogic API key bypasses
the x402 payment challenge on the Chain Data API, and calls count against
that key's monthly quota instead of being paid per call at call time. Keep
your key private: anyone with it can spend your quota. The template only
ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoints used:

- `GET /contract-read?to=<contract address>&data=<0x calldata>&chain=arbitrum`
  — a generic `eth_call`. Response shape: `{ok, chain, chainId, to,
  data, returnData, decodedUint, decodedAddress, decodedBool,
  decodedString, durationMs}`. `returnData` is the raw hex return data;
  the `decoded*` fields are the API's own best-effort decodings (a
  decimal-string `decodedUint` when the return is one word that fits,
  an address/bool when the word matches those shapes, a string when
  the return parses as an ABI string) and are `null` when they do not
  apply. This template decodes `returnData` itself and does not depend
  on the `decoded*` fields beyond a fallback for `decodedUint`.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /contract-read` | US$0.002 |

- Per run: **US$0.002** (one call, no other API calls in the workflow).
- At the default hourly schedule (24 runs per day): 24 × US$0.002 =
  **US$0.048 per day** (about US$1.44 per 30 days).

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

The first run sends **no alert**, in either mode. It stores a baseline
snapshot in workflow static data: the raw return data and, for a
single-word return, the decoded uint256 value. Every later run compares
against that snapshot, updates it, and alerts only on:

- `change` mode: a different uint256 value (or, for a multi-word
  return, different raw hex), or
- `threshold` mode: a crossing of `thresholdValue` on that run (the
  value was at or below the threshold and is now above it, or was at
  or above it and is now below it).

Practical notes:

- In threshold mode, a value that starts above the threshold and stays
  there never alerts — only the crossing run does. A value sitting
  exactly on the threshold counts as not crossed until it moves
  strictly past it.
- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- Changing `contractAddress`, `callData`, or `chain` mid-stream
  compares the new target against the old target's snapshot, which can
  produce one spurious alert (or a missed crossing). After changing
  the target, expect the next alert with that in mind, or reset the
  static data for a clean baseline.

## Notes and limits

- **Decoding covers a single uint256 return — plainly.** When the
  return data is exactly one 32-byte word, it is read as a uint256.
  That word might semantically be something else (an address, a bool,
  a small bytes32); the numeric comparison still works for change
  detection, and the alert always includes the raw return data so you
  can read it yourself. The API's own `decodedAddress` / `decodedBool`
  / `decodedString` fields are in the response if you want to extend
  the Code node to use them.
- **Multi-word and string returns are change-mode only.** A return
  longer than one word is never decoded and never threshold-compared:
  in change mode the workflow compares the raw hex string run to run
  and alerts when it differs; in threshold mode it stays silent for
  such returns.
- **Signed integers are not decoded.** An `int256` return is read as
  its two's-complement uint256 value. Change detection still works;
  threshold comparisons against a signed value would be meaningless,
  so do not use threshold mode for signed returns.
- **You supply the calldata.** The API validates it (0x-prefixed,
  even-length hex, at most 4096 bytes) and rejects malformed calldata
  with a 400; the workflow does not check it beyond that. The shipped
  placeholder contract address must be replaced before the first run —
  with `0xYOUR_CONTRACT_ADDRESS` in place the API call will fail
  validation, which is intentional.
- A call to an address with no code, or a void function, can
  legitimately return `0x` (empty). That is stored and compared as
  raw hex like any other non-word return.
- The compare step reads the Config node by name. Do not rename the
  HTTP node or the Config node without updating the expressions and
  the Code node to match.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
