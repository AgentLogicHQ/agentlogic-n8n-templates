# Mailcheck Monitor — AgentLogic Site Intel (n8n template)

Watches a domain's mail authentication weekly through `/mailcheck` and alerts when MX presence, SPF, DMARC policy, or the DKIM read changes — the early warning for the DNS edit that silently breaks a domain's email deliverability.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `mailcheck-monitor.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `domain` | The domain to check, bare (no scheme), e.g. `example.com`. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call Mailcheck** runs `/mailcheck` on the Config domain with your key.
2. **Decide** snapshots MX presence, the SPF summary, the DMARC summary, and the DKIM result into workflow static data. The first run baselines silently.
3. When any of the four changes, **Send Alert** posts the before/after for each changed item.

## Cost

| Call | Price |
|---|---|
| GET `/mailcheck` (Site Intel) | US$0.005 |

**Total: US$0.005 per run, once a week.**

## Limits and honest notes

- DKIM is probed under a fixed selector list: 'not found' means none of the probed selectors answered, not that DKIM does not exist — the snapshot wording keeps that honest, and a change in the probed result is still worth an alert.
- DNS propagation can make a legitimate change flap for a run; a second alert after a known DNS edit is the watcher settling, not a fault.
- Site Intel is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how Site Intel calls are billed.
