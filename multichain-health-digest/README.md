# AgentLogic — Multichain Health Digest (n8n template)

A staged, importable n8n workflow template. It is **not published or deployed** — import the JSON into your own n8n instance, fill in the Config node, and activate it yourself.

File: `multichain-health-digest.json`

Uses core n8n nodes only (Schedule Trigger, Set, Code, HTTP Request, Sticky Note). No custom or community packages, and no credentials are embedded in the workflow.

## What it does

Once a day (default schedule), the workflow sends **one** digest message with the latest block for every chain in Config — and flags any chain whose block number has **not advanced** since the previous run at the top of the message:

1. **Schedule Trigger — Daily** starts the run (default 09:00 in your n8n instance's timezone).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Split Chains** (Code) splits the comma-separated `chains` list into one item per chain and validates each name against the API's supported list; an unknown name fails the run with the supported names in the error message.
4. **Get Latest Block** (HTTP Request) calls `GET /block?chain=<chain>` once per chain. n8n runs the HTTP node once per incoming item automatically.
5. **Build Digest & Check Stalls** (Code, runs once for all items) compiles the digest, compares each chain's block number with the previous run's values stored in n8n workflow static data (`$getWorkflowStaticData('global')`, key `multichainHealthBlocks`), puts any stalled chains at the top, and stores this run's numbers as the new baseline.
6. **Send Alert** (HTTP Request) POSTs the digest as JSON `{"text": "<digest>"}` to your alert webhook.

This is a digest template: it **always sends**, every run. Only the stall comparison is stateful.

## Import and set up

1. In n8n, import `multichain-health-digest.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Run it once manually to confirm the digest arrives (that run also stores the stall baseline), then activate the workflow.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `chains` | Comma-separated chain names, e.g. `base, ethereum`. Only the API's supported names work: `base`, `ethereum`, `polygon`, `arbitrum`, `optimism` (the `CHAINS` list in the API source). Ships with all five. One `/block` call per chain. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/incoming-webhook` — replace it. See the next section. |

Note on list format: the existing AgentLogic templates store lists in Config as comma-separated strings (see Token Profile Screener), and the split Code nodes turn them into per-item work. That convention is kept here rather than embedding raw JSON arrays in the Set node.

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to `alertWebhookUrl`. Any service that accepts an incoming webhook with a `text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook, pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`. Discord reads a `content` field rather than `text`; either rename the body field in the Send Alert node's JSON body from `text` to `content`, or use a Slack-compatible webhook bridge. The digest text itself is unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app settings → Incoming Webhooks), copy its URL, paste it as `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert** HTTP Request node with an n8n Telegram node, Email node, or another notification node you prefer, and feed it the `alertText` output of **Build Digest & Check Stalls**.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config (each split item carries it into its HTTP node). A valid AgentLogic API key bypasses the x402 payment challenge on the Chain Data API, and calls count against that key's monthly quota instead of being paid per call at call time. Keep your key private: anyone with it can spend your quota. The template only ever contains the placeholder `al1_REPLACE_ME`.

API base used by all calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /block?chain=<chain>` — the chain's latest block: `{ok, chain, chainId, number, hash, timestamp, timestampIso, transactionCount, baseFeePerGasWei, gasUsed, gasLimit, durationMs}`. The digest reports `number`, `transactionCount`, `timestampIso`, and `baseFeePerGasWei` (when the chain returns one; it is `null` on chains without a base fee).

## Cost per run

| Call | Price |
| --- | --- |
| `GET /block` (per chain) | US$0.001 |

Formula: `chains × US$0.001 = cost per run`.

Worked examples:

- All five supported chains: 5 × US$0.001 = **US$0.005 per run** — on the default daily schedule, US$0.005/day (about US$0.15 per 30 days).
- Two chains (`base, ethereum`): 2 × US$0.001 = **US$0.002 per run**.

With an API key these calls count against the key's monthly quota; the figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

The digest itself always sends, including on the first run. Only the stall comparison has a baseline:

- **First run:** stores each chain's block number in workflow static data and sends the digest with the note "First run: baseline stored. Stall flags start on the next run." No chain is flagged.
- **Later runs:** a chain is flagged at the top of the digest when its current block number is less than or equal to the stored one (not advanced). The stored values are then updated to this run's numbers.
- A chain that cannot be read in a run is listed as "could not read" and its stored baseline is **not** overwritten, so a transient RPC failure cannot mask a real stall on the next run.
- If you delete the workflow's static data, re-import the workflow, or move it to a fresh n8n instance, the next run is a new first run and stores a fresh baseline.

## Notes and limits

- **Stall means "not advanced between two runs", nothing more.** On the daily default, a chain is flagged only if its block number did not move in ~24 hours — for the supported chains that means a serious outage, not ordinary slowness. Shorten the schedule if you want a tighter stall window, and re-check the cost math first (hourly × 5 chains = 24 × US$0.005 = US$0.12/day).
- **Responses are paired to chains by item order.** An error response does not reliably carry the chain name, so the digest matches each `/block` result to the **Split Chains** item at the same position. Do not insert a node that reorders or drops items between those two nodes.
- **Node names are load-bearing.** The digest reads `$('Split Chains')` and `$('Config — EDIT ME')` by name. Do not rename them without updating the Code node to match.
- **Keep it inactive until Config is real.** With the placeholder key/webhook in place, runs will fail — that is intentional. Fill in Config first, run it once manually, then activate.
