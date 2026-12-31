# AgentLogic n8n Workflow Templates

Five ready-to-import n8n workflow templates built on the AgentLogic APIs. Every template uses **core n8n nodes only** (Schedule Trigger, Webhook, Set, HTTP Request, IF, Code, Sticky Note, NoOp, Respond to Webhook) — no custom or community packages — so anyone can import and run them as-is.

**Status (Dec 31, 2026):** built and validated locally (JSON parse, connection integrity, code syntax). Not yet tested in a live n8n instance.

## Shared setup

- **API key:** every template authenticates with an AgentLogic API key sent as the `X-API-Key` header (key format `al1_...`). A valid key bypasses the per-call x402 payment challenge and counts calls against the key's monthly quota instead. In each workflow the key lives in the **Config — EDIT ME** node as the placeholder `al1_REPLACE_ME` — paste your own key there after importing.
- **Alerts:** scheduled templates deliver through a configurable alert webhook URL from the Config node (a Discord or Slack incoming webhook works out of the box; the alert node can be swapped for n8n's native Telegram or Email nodes).
- **First run:** the stateful templates store a silent baseline on their first run and only alert from the second run onward.

## The five templates

| # | Template | What it does | Trigger | Cost per run |
|---|----------|--------------|---------|--------------|
| 1 | [Wallet Watch](wallet-watch/) | Watches a wallet's native (+ optional token) balance and inbound transfers on Base (or another supported chain); alerts on balance moves beyond a threshold or new inbound transfers | Hourly schedule | US$0.003–0.005 |
| 2 | [Token Price Alert](token-price-alert/) | Polls spot prices for up to 5 tokens on one chain; alerts when any moves more than a set % since the last run | 15-minute schedule | US$0.005 (US$0.48/day) |
| 3 | [Token Profile Screener](token-profile-screener/) | Screens a list of tokens (metadata, spot price, window transfer activity) and delivers one digest message | Daily schedule | US$0.005 per token |
| 4 | [Web Page Change Monitor](web-page-change-monitor/) | Extracts a web page's text on a schedule and alerts only when the content actually changes | Hourly schedule | US$0.005 (US$0.12/day) |
| 5 | [Business Verify Onboarding Check](business-verify-onboarding/) | Webhook-triggered business check: website liveness/flaws plus optional Canada/US registry verdicts, routed to a "verified" or "review" branch with reasons | Webhook (POST) | US$0.02 per check |

Each folder contains the importable workflow JSON and a README covering configuration, alert setup, exact per-run cost math, and honest limits.

## APIs used

- Chain Data API — https://chain-data-api.agentlogic.workers.dev (`/balance`, `/token-balance`, `/token-transfers`, `/token-prices`, `/token-profile`)
- Fetch + Extract API — https://fetch-extract-api.agentlogic.workers.dev (`/extract`)
- Business Verify API — https://business-verify-api.agentlogic.workers.dev (`/verify`)
