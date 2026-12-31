# Arbitrum Tx Watcher — AgentLogic Chain Data (n8n template)

Watch one Arbitrum-mainnet transaction until it confirms. The workflow polls the AgentLogic Chain Data API's `/tx` endpoint with `chain=arbitrum` for one configured transaction hash on a short schedule, keeps its state in n8n workflow static data, and posts exactly one alert to your webhook when the transaction confirms. After that alert it goes quiet: later polls send nothing. When the alert arrives, clear the tx hash in Config or deactivate the workflow — it has done its job.

This is the Arbitrum-mainnet counterpart of the Tx Confirmation Watcher template: same structure and conventions, preconfigured for Arbitrum (chain slug `arbitrum`, chainId 42161).

Honest design note: n8n has no built-in "wait until" loop for a condition like this in a single execution, so this template is a scheduled poller with stored state, not a blocking wait. Each poll is a separate short execution; the `notified` flag in static data is what makes the alert fire once and only once.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF, Code, Sticky Note, NoOp). No custom or community packages, and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `arbitrum-tx-watcher.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 5 minutes; change it in the **Schedule — Every 5 Minutes** node if you want a different cadence.
5. When the confirmation alert arrives, clear `txHash` in Config (or deactivate the workflow). To watch a new transaction afterwards, enter its hash and reset the workflow's static data (or re-import), otherwise the stored `notified` flag keeps the watcher quiet.

## What it does, step by step

1. **Schedule — Every 5 Minutes** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get Transaction** calls `GET /tx` for the configured hash, with `chain=arbitrum`.
4. **Check Confirmation & Build Alert** reads the stored state from n8n workflow static data (`$getWorkflowStaticData('global')`) and the fresh `/tx` result:
   - Already notified on an earlier run (`notified: true`) → exits quietly.
   - Transaction now confirmed → stores `notified: true` and builds the one alert.
   - Transaction still pending or not found → stores only the last-checked state (`notified: false`, last status, found flag) and exits quietly.
5. **Alert Ready?** — if the alert is ready, **Send Alert** POSTs `{"text": "<alertText>"}` to your alert webhook, with the transaction hash, status, block number, and gas used — only fields the API actually returns. Otherwise the run ends at the **Still Waiting** node.

"Confirmed" in this template means: the API reports the transaction as found, with a receipt status other than `pending` — `success` or `failed` (a failed transaction is confirmed on chain; the alert says so in its status line). See the limits below: the API returns a receipt status, not a confirmation count.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `txHash` | The transaction hash to watch, as a `0x...` 64-hex-character hash. Ships as the zero-hash placeholder — replace it with the real hash. |
| `chain` | Fixed to `arbitrum` in this template (Arbitrum One, chainId 42161). |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord accepts a `content` field rather than `text`; either rename the body field in the Send Alert node from `text` to `content`, or use a Slack-compatible webhook bridge. The alert text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of the **Check Confirmation & Build Alert** node. Keep the **Alert Ready?** IF in front of it so you only get the one confirmation alert.

## How the API call is built

The **Get Transaction** HTTP Request node builds the URL from Config:

```text
https://chain-data-api.agentlogic.workers.dev/tx?hash=<txHash>&chain=arbitrum
```

The `hash` parameter is required by the API; `chain` is fixed to `arbitrum` in this template. Every call sends the header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shapes, exactly as the source returns them (with `chain: "arbitrum"`, `chainId: 1`):

Found, with a receipt (confirmed — status `success` or `failed`):

```json
{
  "ok": true,
  "chain": "arbitrum",
  "chainId": 1,
  "found": true,
  "hash": "0x...",
  "from": "0x...",
  "to": "0x...",
  "contractAddress": null,
  "valueWei": "1000000000000000000",
  "value": "1",
  "valueSymbol": "ETH",
  "blockNumber": 12345678,
  "nonce": 42,
  "status": "success",
  "gasUsed": "21000",
  "effectiveGasPriceWei": "1000000000",
  "durationMs": 0
}
```

Found, no receipt yet (pending): the same fields, with `status: "pending"`, `blockNumber: null`, `gasUsed: null`, and `effectiveGasPriceWei: null`.

Not found (unknown hash, or not yet broadcast/propagated): the API still answers 200, with only the identity fields:

```json
{
  "ok": true,
  "chain": "arbitrum",
  "chainId": 1,
  "found": false,
  "hash": "0x...",
  "durationMs": 0
}
```

There is no `status` field at all in the not-found shape — this workflow's Code node treats a missing status as not confirmed, which is why it reads `found` first and `status` second.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /tx` | US$0.002 |

One call per poll, so each poll costs **US$0.002** until confirmation: `US$0.002 × runs until mined`. At the default 5-minute cadence, a transaction pending for an hour costs about 12 polls = **US$0.024**. If left running indefinitely that is 288 polls per day = US$0.576 per day — which is why you deactivate it (or clear the hash) as soon as the alert arrives.

With an API key these calls count against the key's monthly quota; the figure above is the underlying per-call price for reference.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: <your apiKey from Config>
```

using the `apiKey` value from Config. A valid AgentLogic API key bypasses the x402 payment challenge on the Chain Data API, and calls count against that key's monthly quota instead of being paid per call at call time. An invalid, revoked or expired key returns 401 and an over-quota key returns 429. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /tx?hash=<tx hash>&chain=arbitrum` — transaction summary plus receipt status (`{ok, chain, chainId, found, hash, from, to, contractAddress, valueWei, value, valueSymbol, blockNumber, nonce, status, gasUsed, effectiveGasPriceWei, durationMs}`; the not-found shape carries only `{ok, chain, chainId, found, hash, durationMs}`). The alert itself reports only the hash, status, block number, and gas used.

## First-run behaviour

Plainly: **the first run is NOT a silent baseline in the baseline sense.** Some stateful templates in this set store a silent baseline on their first run and only alert from the second run onward. This watcher does not work that way:

- If the first poll finds the transaction **pending or not found**, no alert is sent — not because a baseline was silently stored, but because there is no confirmation to alert on yet. Only the last-checked state is stored.
- If the first poll finds the transaction **already confirmed**, the watcher alerts on that first run. Silently baselining a confirmed transaction would mean the one alert this workflow exists to send could never fire.

After the alert, the stored state is `{notified: true, ...}` and every later poll returns quietly with a note saying so.

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or move it to a fresh n8n instance, the next run follows the same rules above against the new stored state.
- Changing `txHash` without resetting static data does nothing useful: the stored `notified` flag belongs to the old transaction and keeps the watcher quiet. Reset the static data (or re-import) whenever you point the watcher at a new transaction.

## Notes and limits

- **No confirmation count.** The `/tx` source reads the transaction and its receipt and returns a `status` of `pending`, `success`, `failed`, or `unknown` — it does not return a number of block confirmations, so this template cannot wait for, say, 12 confirmations. "Confirmed" here means "a receipt exists" (status `success` or `failed`). If the API ever returns `unknown` (a receipt whose status is neither 0x1 nor 0x0), this watcher treats any non-`pending` status as confirmed and the alert reports the status as returned.
- A `failed` transaction alerts too, with `Status: failed` in the alert text. A reverted transaction is final on chain; silently skipping it would leave you waiting forever.
- A transaction that never confirms (dropped, replaced, or a hash entered before broadcast that never lands) polls forever at US$0.002 per poll until you deactivate the workflow. There is no timeout in the template; set a calendar reminder when you activate it.
- Confirmation is only seen at the next scheduled poll, up to 5 minutes after the transaction actually confirms at the default cadence.
- The Code node reads the earlier HTTP node's output by node name. Do not rename the HTTP node or the Config node without updating the expressions and the Code node to match.
- A malformed hash in Config fails at the API with a 400 validation error (the hash must be a 0x-prefixed 64-hex-character transaction hash), which fails every execution at the **Get Transaction** node. There is no alert for a failed run.
- This template is provided as a starting point: test it with a manual execution and a webhook you control before relying on its alert.
