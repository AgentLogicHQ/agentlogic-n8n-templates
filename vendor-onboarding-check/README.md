# Vendor Onboarding Check — AgentLogic Business Verify + Site Intel (n8n template)

A webhook-triggered vendor onboarding check that combines two AgentLogic APIs in one call: Business Verify `/verify` (does the business website exist and is it live, what is its flaw class and top flaw, and Canada/US registry verdicts when identifier parameters are supplied) and Site Intel `/mailcheck` (can its domain actually send and receive mail properly — MX, SPF, DMARC?). One POST, one combined summary. It differs from Business Verify Onboarding, which is `/verify` alone with an alert webhook; this template adds the mail-authentication leg and responds over the webhook.

## What you need

- An **AgentLogic API key** — buy one at https://buy.stripe.com/dRm8wObzz8E0bC614m2go02 (US$2/month, 5,000 calls/month, covers the Chain Data and Fetch + Extract APIs) or pay per call with x402 (USDC on Base).
- n8n (self-hosted or cloud). Core nodes only: this template uses no custom or community packages.

## Setup

1. Import `vendor-onboarding-check.json` into n8n.
2. Open **Config — EDIT ME** and fill in every value:

| Field | What it is |
|---|---|
| `apiKey` | Your AgentLogic API key, as a string starting `al1_`. It goes in the `X-API-Key` header on every call and counts against your key's monthly quota. The workflow ships with the placeholder `al1_REPLACE_ME`. Never share a workflow export that contains a real key. |

3. Leave the workflow **inactive** until Config is complete, then activate it. Activating registers the production webhook URL (the path is shown on the Webhook node).

## How it runs

1. A caller POSTs JSON to the webhook: `{ "domain": "example.com", "name": "Example Inc" }` (`name` is optional; `url` may be sent instead of `domain`).
2. **Validate Input** unwraps the payload body, normalizes the domain (scheme, path, port, and a leading `www.` are stripped), derives the website URL, and builds both API URLs.
3. **Call Verify** runs `/verify` against the website URL; **Call Mailcheck** then runs `/mailcheck` for the domain.
4. **Combine Results** merges both into `{ ok, exists, live, flawClass, domain, text }` and the workflow responds with it. Invalid input responds `{ ok: false, error }` without spending an API call.

## Cost

| Call | Price |
|---|---|
| GET `/verify` (Business Verify) | US$0.02 |
| GET `/mailcheck` (Site Intel) | US$0.005 |

**Total: US$0.025 per webhook call. Invalid input is rejected before any API call and costs nothing.**

## Limits and honest notes

- The summary reports the API's own fields — site exists/live, flaw class, registry verdicts, mail presence — and does not fold them into a homemade score.
- Registry verdicts only come back when a registry check actually ran: `/verify` runs them when identifier parameters (business number, EIN, and similar) are supplied, which this template does not send. For registry-deep checks, use the Business Verify Lookup or Onboarding templates, which accept those identifiers.
- DKIM is deliberately not in the summary line: it is probed under a fixed selector list and 'not found' cannot be distinguished from 'exists under an unprobed selector'. The full `/mailcheck` response is one node upstream if you need it.
- Business Verify and Site Intel are not covered by the US$2/month subscription key (the key covers Chain Data and Fetch + Extract); see the key terms for how those calls are billed.
