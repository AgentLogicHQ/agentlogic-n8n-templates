# Allowance Monitor — AgentLogic Chain Data (n8n template)

Watch one ERC-20 allowance on a schedule. Each run reads the allowance that
one owner wallet has granted one spender for one token through the
AgentLogic Chain Data API. If the allowance value changes, or the API's
unlimited-approval flag flips, the workflow posts one alert to your
webhook. Otherwise it does nothing. This is a security watch: an
allowance that grows, appears, or goes unlimited without you approving it
is exactly the kind of change worth hearing about.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `allowance-monitor.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change
   it in the **Schedule — Every Hour** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Allowance** calls `GET /allowance` for the configured token,
   owner, and spender.
4. **Compare & Build Alert** compares this run with the previous snapshot
   stored in n8n workflow static data (`$getWorkflowStaticData('global')`):
   the exact raw allowance value, and the `unlimited` flag.
5. **Changes Found?** — if anything changed, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert text
   describes each change. If nothing changed, the run ends at the
   **No Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `tokenAddress` | The ERC-20 token contract address, as a `0x...` address. Ships as the zero-address placeholder — replace it. |
| `ownerAddress` | The wallet that granted the allowance (the token owner), as a `0x...` address. Ships as the zero-address placeholder — replace it. |
| `spenderAddress` | The address the allowance was granted to (a contract or wallet), as a `0x...` address. Ships as the zero-address placeholder — replace it. |
| `chain` | Chain name for the API call. Default: `base`. The API supports `base`, `ethereum`, `polygon`, `arbitrum`, and `optimism`. |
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
https://chain-data-api.agentlogic.workers.dev/allowance?token=<tokenAddress>&owner=<ownerAddress>&spender=<spenderAddress>&chain=<chain>
```

All three address parameters are required by the API; `chain` is optional
and defaults to `base` server-side when omitted. Every call sends the
header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shape, exactly as the source returns it:

```json
{
  "ok": true,
  "chain": "base",
  "chainId": 8453,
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

One call per run, so each run costs **US$0.001**. At the default hourly
schedule (24 runs per day): 24 × US$0.001 = **US$0.024 per day** (about
US$0.72 per 30 days).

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

- `GET /allowance?token=<token contract>&owner=<owner>&spender=<spender>&chain=<chain>`
  — ERC-20 allowance with an unlimited-approval flag
  (`{ok, chain, chainId, token, owner, spender, decimals, allowanceRaw, allowance, unlimited, durationMs}`).

## First-run baseline behaviour

The first run sends **no alert**, even if the allowance is unlimited. It
stores a baseline snapshot in workflow static data: the raw allowance,
the decimals-applied allowance, and the unlimited flag. Every later run
compares against that snapshot, updates it, and alerts only on:

- any change in the exact raw allowance value (compared as an integer
  string, so huge approvals are compared exactly, with no floating-point
  rounding), or
- the `unlimited` flag flipping in either direction.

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
  periodic watch, not a real-time event feed; shorten the schedule in
  the **Schedule — Every Hour** node if you need tighter coverage (each
  extra run costs US$0.001).
- A malformed address in Config fails at the API with a 400 validation
  error (each address must be a 0x-prefixed 40-hex-character address),
  which fails the execution at the **Get Allowance** node. There is no
  alert for a failed run.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
