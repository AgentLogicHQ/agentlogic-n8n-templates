# Sitemap Change Watcher — AgentLogic Fetch + Extract (n8n template)

Watches a site's sitemap daily through `/extract` and alerts when URLs are added or removed — new pages published, old pages dropped, a migration changing the URL set. The diff is computed on the URL list itself, not on a page hash, so timestamp-only sitemap churn stays quiet.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base). The subscription key covers the Fetch + Extract API.
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `sitemap-change-watcher.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `sitemapUrl` | The sitemap to watch, as a full URL (usually `https://example.com/sitemap.xml`). |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it. The first run only stores a baseline in workflow static data and sends no alert.

## How it runs

1. **Call Extract** pulls the sitemap through `/extract` with your key.
2. **Decide** collects every URL in the extracted text, sorts and dedupes the list, and diffs it against the list stored in workflow static data. The first run baselines silently.
3. When URLs were added or removed, **Send Alert** posts the counts and up to 20 added and 20 removed URLs.

## Cost

| Call | Price |
|---|---|
| GET `/extract` (Fetch + Extract) | US$0.005 |

**Total: US$0.005 per run, once a day.**

## Limits and honest notes

- The stored state is the full URL list; sitemaps with tens of thousands of URLs make for heavy static data — this template is sized for small and mid-size sites.
- A sitemap index file lists child sitemaps, not page URLs; point the template at a leaf sitemap (or accept that it then watches the child-sitemap list, which is also a useful signal).
- A failed fetch is recorded as `fetch-failed` and never overwrites the stored list.
