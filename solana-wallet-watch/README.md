# Solana Wallet Watch — AgentLogic Chain Data (n8n template)

Watch one Solana wallet on a schedule. Each run checks the wallet's SOL
balance through the AgentLogic Chain Data API and, if you list known
transaction signatures in Config, checks each one's status too. If the
balance moves by more than your threshold, or a known signature's
transaction status changes, the workflow posts one alert to your webhook.
Otherwise it does nothing.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request, IF,
Code, Sticky Note, NoOp). No custom or community packages, and no credentials
stored in the workflow.

## Import and set up

1. In n8n, import `solana-wallet-watch.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert webhook").
4. Activate the workflow. The schedule defaults to every 1 hour; change it
   in the **Schedule — Every Hour** node if you want a different cadence.

## What it does, step by step

1. **Schedule — Every Hour** starts the run.
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get SOL Balance** calls `GET /sol-balance` for the wallet.
4. **Split Signatures** (Code) splits the `knownSignatures` list into one
   item per signature. If the list is empty, it emits a single placeholder
   item with an empty signature.
5. **Has Signatures?** — if a signature is present, **Get SOL Tx** calls
   `GET /sol-tx?signature=<signature>` once per signature; if the list is
   empty, that call is skipped and the run goes straight to the compare
   step.
6. **Compare & Build Alert** compares this run with the previous snapshot
   stored in n8n workflow static data (`$getWorkflowStaticData('global')`):
   SOL balance change over the threshold, or a known signature whose
   `found`/`status` changed since the last run.
7. **Changes Found?** — if there are changes, **Send Alert** POSTs
   `{"text": "<alertText>"}` to your alert webhook, where the alert text
   describes each change and, when signatures are configured, lists every
   known signature's current status. If there are no changes, the run
   ends at the **No Change** node.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the workflow
needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `walletAddress` | The Solana wallet to watch, as a base58 Solana address (32–44 characters). Ships as the placeholder `11111111111111111111111111111111` (the Solana system program address) — replace it with the real wallet. |
| `balanceChangeThresholdPct` | Number, in percent. Example: `1` means alert when the SOL balance changes by more than 1% versus the previous run. Smaller values alert more often. |
| `knownSignatures` | Optional. Comma-separated list of Solana transaction signatures to also check each run. Leave it empty to skip the `/sol-tx` calls (and their cost). Each listed signature costs one `/sol-tx` call per run — see "Notes and limits" for why only pre-known signatures can be checked. |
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
**Compare & Build Alert** node. Keep the **Changes Found?** IF in front of
it so you only get notified on changes.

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

- `GET /sol-balance?address=<Solana address>` — the wallet's SOL balance
  (`{ok, network, address, lamports, balance, symbol, slot, durationMs}`).
  `balance` is the SOL amount with 9 decimals applied; `lamports` is the
  raw integer string. The workflow compares on `balance`.
- `GET /sol-tx?signature=<signature>` — only for signatures listed in
  `knownSignatures`, one call each. Transaction lookup by signature
  (`{ok, network, found, signature, slot, blockTime, blockTimeIso, feeLamports, fee, status, error, version, instructionCount, signerCount, durationMs}`).
  `status` is `"success"` or `"failed"`; an unknown signature answers
  `found: false`. The workflow tracks `found` and `status` per signature.

## Cost per run

List prices for the calls this workflow makes:

| Call | Price |
| --- | --- |
| `GET /sol-balance` | US$0.002 |
| `GET /sol-tx` (one per signature in `knownSignatures`) | US$0.002 each |

- Per run, no signatures configured: **US$0.002**
- Per run, with N signatures configured: US$0.002 + (N × US$0.002)

At the default hourly schedule (24 runs per day):

- No signatures: 24 × US$0.002 = **US$0.048 per day** (about US$1.44 per 30 days)
- With 3 signatures: 24 × US$0.008 = **US$0.192 per day** (about US$5.76 per 30 days)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## First-run baseline behaviour

The first run sends **no alert**, even if the wallet is busy. It stores a
baseline snapshot in workflow static data: the SOL balance (and lamports),
plus each known signature's `found`/`status` snapshot. Every later run
compares against that snapshot, updates it, and alerts only on:

- SOL balance change greater than `balanceChangeThresholdPct` percent, or
- a known signature whose `found` or `status` changed since the last run
  (for example, a signature that was not found yet and is now confirmed
  with status `"success"`).

Practical notes:

- If you delete the workflow's static data, re-import the workflow, or
  move it to a fresh n8n instance, the next run is a new first run and
  will silently store a fresh baseline.
- Changing `walletAddress` mid-stream compares the new wallet against the
  old wallet's snapshot, which can produce one spurious alert (or a
  missed one). After changing the wallet, expect the next alert with
  that in mind, or reset the static data for a clean baseline.
- Adding a signature to `knownSignatures` mid-stream baselines that
  signature silently on its first run; only later status changes to it
  alert.

## Notes and limits

- **No recent-transactions-by-address exists on this API.** `/sol-tx`
  requires a `signature` parameter and looks up exactly one transaction;
  the Chain Data API has no route that lists a wallet's recent
  transactions or signatures by address. That is why this template can
  only check signatures you already know and list in `knownSignatures` —
  it cannot discover new incoming or outgoing transactions on its own.
  Balance changes beyond the threshold are the discovery signal; the
  signature checks are for tracking specific transactions you are
  waiting on (for example, one you just sent).
- The compare step reads the earlier HTTP nodes' outputs by node name, so
  it tolerates the `/sol-tx` calls being skipped. Do not rename the HTTP
  nodes or the Config node without updating the expressions and the Code
  node to match.
- Balance comparison uses the `balance` field (SOL, decimals applied),
  parsed as a number. Very large balances are compared at JavaScript
  floating-point precision, which is fine for a percent-threshold alert.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its alerts.
