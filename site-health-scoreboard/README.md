# Site Health Scoreboard — AgentLogic Flaw Audit + Site Intel (n8n template)

A weekly one-message health scoreboard for a site, combining three AgentLogic APIs: Flaw Audit `/check` (lite score and top flaws), Site Intel `/stack` (platform, libraries, server), and Site Intel `/mailcheck` (MX, SPF, DMARC, DKIM presence). Built for a Monday-morning glance at your own site or a client's: one message, three systems, nothing to open.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `site-health-scoreboard.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The site to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it.

## How it runs

1. **Prepare** derives the bare domain from the Config URL and builds the three API URLs.
2. The three calls run in sequence: **Call Site Check**, **Call Stack**, **Call Mailcheck**, each with your key.
3. **Combine and Score** formats the scoreboard — audit score and top flaws, stack summary, mail authentication presence — and **Send Alert** posts it, every run.

## Cost

| Call | Price |
|---|---|
| GET `/check` (Flaw Audit, lite) | US$0.01 |
| GET `/stack` (Site Intel) | US$0.02 |
| GET `/mailcheck` (Site Intel) | US$0.005 |

**Total: US$0.035 per run, once a week.**

## Limits and honest notes

- The audit leg is the lite `/check`, not the full `/audit`: fast and cheap, top flaws only. For the deep monthly read, pair this with the Flaw Audit Monitor.
- DKIM is reported as 'found' or 'not found under probed selectors' — the API probes a fixed selector list, and the scoreboard keeps that wording honest.
- Flaw Audit and Site Intel are not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how those calls are billed.
