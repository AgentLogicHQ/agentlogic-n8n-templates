# SEO Change Watcher — AgentLogic Site Intel (n8n template)

Watches a page's SEO surface weekly through `/seo` and alerts when the things that matter change: title, meta description, H1 headings, canonical, robots meta, or the SEO score. Catches silent redesigns, CMS updates, and accidental noindex flips on pages you care about.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `seo-change-watcher.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The page to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call SEO** runs `/seo` on the Config URL with your key.
2. **Decide** snapshots title, description, H1 texts, canonical, robots meta, and score into workflow static data. The first run baselines silently.
3. When any snapshotted field differs, **Send Alert** posts the field-by-field diff.

## Cost

| Call | Price |
|---|---|
| GET `/seo` (Site Intel) | US$0.05 |

**Total: US$0.05 per run, once a week.**

## Limits and honest notes

- Title and description are compared as text (the API returns them as objects with text and length; the template compares the text).
- Issue lists are not diffed — they move with the score, which is diffed. For the full issue list on demand, use the SEO Report template.
- Site Intel is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); Site Intel calls are paid per call via x402 or counted under a key the API accepts for that product — see the key terms.
