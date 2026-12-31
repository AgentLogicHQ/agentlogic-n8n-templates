# Broken Link Monitor — AgentLogic Site Intel (n8n template)

A weekly broken-link watch over one page through `/links`: the API checks the page's outbound links and the workflow alerts only when at least one is dead — an HTTP error or no response at all. Clean weeks stay silent.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `broken-link-monitor.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |
| `url` | The page to check, as a full URL. Ships with an example value. |
| `alertWebhookUrl` | A Discord/Slack (or similar) incoming webhook URL that accepts a JSON body of the form `{ "text": "..." }`. |

3. Leave the workflow **inactive** until Config is complete, then activate it.

## How it runs

1. **Call Links** runs `/links` on the Config URL with your key.
2. **Build Report** reads the API's own classification: the `dead` list (HTTP 400+ or no response) and the `redirecting` list, with checked/found counts.
3. If the dead list is non-empty, **Send Alert** posts the counts and up to 25 dead links with their statuses.

## Cost

| Call | Price |
|---|---|
| GET `/links` (Site Intel) | US$0.01 |

**Total: US$0.01 per run, once a week.**

## Limits and honest notes

- The API caps how many links it checks per call (the run output carries the cap and whether the page was truncated); a very large page's long tail may not be probed every week.
- A link that times out once can be a flaky host, not a dead link; the alert gives the status or error so you can judge before editing anything.
- Redirecting links are counted and reported in the run output but do not fire the alert on their own — redirects are usually intentional. For a full redirect inventory, run the Broken Link Audit template on demand.
- Site Intel is not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how Site Intel calls are billed.
