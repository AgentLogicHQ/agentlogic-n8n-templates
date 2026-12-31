# AI Visibility Tracker — AgentLogic Site Intel (n8n template)

A monthly AI-visibility trend report from `/ai-visibility`: the scaled score (with last month's score alongside), the band, the coverage percentage, and the scored gaps. Built for tracking whether a site is becoming easier for AI assistants to read and cite — slowly, month over month, the cadence this metric actually moves at.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `ai-visibility-tracker.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The page to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it.

## How it runs

1. **Call AI Visibility** runs `/ai-visibility` on the Config URL with your key.
2. **Build Report** formats the scaled score, band, and coverage, adds last run's score from workflow static data, and lists up to 10 scored gaps.
3. **Send Alert** posts the report, every run.

## Cost

| Call | Price |
|---|---|
| GET `/ai-visibility` (Site Intel) | US$0.05 |

**Total: US$0.05 per run, once a month.**

## Limits and honest notes

- The score is scaled from the website-verifiable part of the rubric only; the report always shows coverage next to the score, because a 70 at 40% coverage and a 70 at 90% coverage are different statements. This mirrors the AI Visibility Report template's honesty rule.
- Monthly is deliberate: the underlying criteria (structured data, crawlability, content clarity) change on redesign timescales, not daily ones.
- Site Intel is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how Site Intel calls are billed.
