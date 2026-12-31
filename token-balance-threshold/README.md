# Token Balance Threshold — AgentLogic Chain Data (n8n template)

Watch one wallet's balance of one ERC-20 token against a threshold you
set. Each run reads the balance through the AgentLogic Chain Data API
and works out which side of the threshold it is on (below, at, or above).
The workflow posts one alert to your webhook only when the balance
crosses the threshold — in either direction. Moves that stay on the same
side send nothing.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `token-balance-threshold.json` (Workflows → Import
   from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change
   it in the **Schedule — Every Hour** node if you want a different
   cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Token Balance** calls `GET /token-balance` for the wallet and
   token.
4. **Compare & Build Alert** classifies this run's balance as `below`,
   `at`, or `above` the configured `thresholdAmount`, and compares that
   side with the snapshot stored in n8n workflow static data
   (`$getWorkflowStaticData('global')`) from the previous run.
5. **Changes Found?** — if the side changed (a crossing in either
   direction), **Send Alert** POSTs `{"text": "<alertText>"}` to your
   alert webhook, describing the crossing with the previous and current
   balances. If the side did not change, the run ends at the **No
   Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The wallet to watch, as a `0x...` address. Ships as the zero-address placeholder — replace it with the real wallet. |
| `tokenAddress` | The ERC-20 token contract address to check the balance of, as a `0x...` address. Ships as the zero-address placeholder — replace it. |
| `chain` | Chain name for the API call. Default: `base`. The API supports `base`, `ethereum`, `polygon`, `arbitrum`, and `optimism`. |
| `thresholdAmount` | Number, in whole-token units (the same units as the API's decimals-applied `balance`). Default: `100`. Example: `100` with a balance moving from 95 to 105 is a crossing and alerts; 105 to 120 is not. A balance exactly equal to the threshold is its own side (`at`), so landing exactly on it, or leaving it, also counts as a crossing. |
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
of it so you only get notified on crossings.

## How the API call is built

The **Get Token Balance** HTTP Request node builds the URL from Config:

```text
https://chain-data-api.agentlogic.workers.dev/token-balance?address=<walletAddress>&token=<tokenAddress>&chain=<chain>
```

Both address parameters are required by the API; `chain` is optional and
defaults to `base` server-side when omitted. Every call sends the header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shape, exactly as the source returns it:

```json
{
  "ok": true,
  "chain": "base",
  "chainId": 8453,
  "address": "0x...",
  "token": "0x...",
  "decimals": 6,
  "balanceRaw": "105000000",
  "balance": "105",
  "durationMs": 0
}
```

`balanceRaw` is the exact integer balance in the token's smallest unit,
as a string; `balance` is the same value with the token's decimals
applied, also as a string. The threshold comparison uses `balance`, so
`thresholdAmount` is in whole-token units. Note the response carries no
token symbol — see the limits below.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /token-balance` | US$0.002 |

One call per run, so each run costs **US$0.002**. At the default hourly
schedule (24 runs per day): 24 × US$0.002 = **US$0.048 per day** (about
US$1.44 per 30 days).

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

- `GET /token-balance?address=<addr>&token=<token contract>&chain=<chain>`
  — ERC-20 balance with decimals applied, plus the raw value
  (`{ok, chain, chainId, address, token, decimals, balanceRaw, balance, durationMs}`).

## First-run baseline behaviour

The first run sends **no alert**, even if the balance starts far above
or below the threshold. It stores a baseline snapshot in workflow static
data: the balance, the raw balance, and which side of the threshold it
was on. Every later run compares its side against that snapshot, updates
it, and alerts only when the side changes:

- `below` → `at` or `above` (crossing up),
- `above` → `at` or `below` (crossing down),
- `at` → either side (leaving the threshold).

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- Changing `walletAddress`, `tokenAddress`, `chain`, or
  `thresholdAmount` mid-stream compares the new setup against the old
  setup's snapshot, which can produce one spurious alert (or a missed
  one). After changing the target, expect the next alert with that in
  mind, or reset the static data for a clean baseline.

## Notes and limits

- The `/token-balance` response has **no token symbol field** (the source
  returns token address, decimals, and balances only), so the alert text
  names the token by its contract address. If you want the symbol in the
  alert, that takes a second API call (`/token-info`); this template
  deliberately makes one call per run and keeps the per-run cost at
  US$0.002.
- The balance is compared as a JavaScript number parsed from the API's
  decimals-applied `balance` string. That is exact for ordinary balances;
  a balance with more significant digits than a double can represent
  (roughly 15–17 digits) could round at the margin of the threshold. The
  exact raw integer is stored in the snapshot as `balanceRaw` if you want
  to build an exact comparison.
- A crossing is only seen at the next scheduled poll, and a balance that
  crosses and crosses back between two polls is never seen at all. This
  is a periodic check, not a real-time event feed; shorten the schedule
  if you need tighter coverage (each extra run costs US$0.002).
- The compare step reads the earlier HTTP node's output by node name. Do
  not rename the HTTP node or the Config node without updating the
  expressions and the Code node to match.
- A malformed address in Config fails at the API with a 400 validation
  error (each address must be a 0x-prefixed 40-hex-character address),
  which fails the execution at the **Get Token Balance** node. There is
  no alert for a failed run.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
