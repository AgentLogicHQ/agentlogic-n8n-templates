# Stack Change Watcher — AgentLogic Site Intel (n8n template)

Watches a site's technology stack weekly through `/stack` and alerts when the platform, detected libraries (with versions), analytics tools, or server change — a competitor's replatform, a client's silent CMS migration, or your own site changing under you.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `stack-change-watcher.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The page to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call Stack** runs `/stack` on the Config URL with your key.
2. **Decide** snapshots platform, platform list, analytics names, library name@version labels, server, and hosting into workflow static data. The first run baselines silently.
3. When anything differs, **Send Alert** posts the added/removed libraries and analytics and any platform or server change.

## Cost

| Call | Price |
|---|---|
| GET `/stack` (Site Intel) | US$0.02 |

**Total: US$0.02 per run, once a week.**

## Limits and honest notes

- Detection is fingerprint-based: a library that stops advertising itself can read as removed. The alert lists exactly what changed so you can judge.
- Library versions are compared as part of the label (`name@version`), so a version bump fires an added+removed pair — that is intentional, upgrades are the signal.
- Site Intel is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how Site Intel calls are billed.
