# Full Due Diligence Check — AgentLogic (n8n template)

The everything-at-once check: one webhook POST runs four AgentLogic APIs against a business — Business Verify `/verify` (site exists and live, flaw class, registry verdicts when identifiers are supplied), Flaw Audit `/audit` (site quality score and flaws), Site Intel `/stack` (platform and libraries), and Site Intel `/seo` (SEO score and title) — and responds with a single combined due-diligence summary. For acquisitions, partnerships, and high-value vendor decisions where the US$0.14 is not the expensive part of being wrong.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `full-due-diligence.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node).

## How it runs

1. A caller POSTs JSON to the webhook: `{ "domain": "example.com", "name": "Example Inc", "url": "https://example.com" }` (`name` and `url` are optional; `url` defaults to `https://` + domain).
2. **Validate Input** unwraps the payload body, normalizes the domain, and builds all four API URLs.
3. The four calls run in sequence: **Call Verify**, **Call Audit** (5-minute timeout; the full audit is the slow leg), **Call Stack**, **Call SEO**.
4. **Combine Results** merges them into `{ ok, exists, live, flawClass, auditScore, seoScore, text }` and the workflow responds with it. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/verify` (Business Verify) | US$0.02 |
| POST `/audit` (Flaw Audit) | US$0.05 |
| GET `/stack` (Site Intel) | US$0.02 |
| GET `/seo` (Site Intel) | US$0.05 |

**Total: US$0.14 per webhook call. Invalid input is rejected before any API call and costs nothing.**

## Limits and honest notes

- The calls run sequentially, so one check takes as long as the slowest leg (the full audit) plus the other three; budget a minute or more end to end.
- Each leg's full response stays available on its Call node in the execution log; the combined output is a summary, not a replacement for the underlying evidence.
- Scores are the APIs' own scores, reported as returned; the template adds no judgement of its own.
- Business Verify, Flaw Audit, and Site Intel are not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how those calls are billed.
