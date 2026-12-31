# AgentLogic n8n Workflow Templates

Forty ready-to-import n8n workflow templates built on the AgentLogic APIs. Every template uses **core n8n nodes only** (Schedule Trigger, Webhook, Set, HTTP Request, IF, Code, Sticky Note, NoOp, Respond to Webhook) — no custom or community packages — so anyone can import and run them as-is.

**Status: STAGED (Dec 31, 2026).** Built and validated locally (JSON parse, connection integrity, code syntax, mocked logic simulations). Not published anywhere yet, and not yet imported into a live n8n instance.

**Fixed Dec 31, 2026 after live n8n testing.** All 50 templates were imported into a live n8n 2.50.23 instance and a representative set was executed end to end against the live APIs. Three defects were found and fixed in the templates below:

- **F1 — query strings:** the Code-node sandbox in n8n does not provide `URLSearchParams`, so the eleven webhook templates that build query strings now use a small built-in replacement; the parameters they send are unchanged. (ai-visibility-report, broken-link-audit, business-verify-lookup, business-verify-onboarding, domain-mailcheck, ens-lookup, eth-ens-wallet-lookup, ln-invoice-decoder, pay-preflight-guard, settlement-receipt-verifier, token-info-lookup)
- **F2 — webhook payloads:** the Webhook node nests the POST body under a `body` field, and several templates read payload fields from the top level, where they are always empty. Those templates now read the fields from the body, as their READMEs describe. (business-verify-lookup, business-verify-onboarding, ens-lookup, ln-invoice-decoder, pay-preflight-guard, settlement-receipt-verifier, token-info-lookup, flaw-audit-site-check, stack-lookup, seo-report)
- **F3 — branch wiring:** in three templates the success branch of the decision step pointed at the negative output and the success output was not connected; a successful check reported as failed. The branches are now wired the right way round. (ens-lookup, pay-preflight-guard, settlement-receipt-verifier)

Every other webhook template was audited for the same payload pattern and already handled the body correctly. One live-test finding was on the API side, not in the templates: the Chain Data `/token-transfers` route currently returns HTTP 502 on Base, which blocks wallet-watch's transfer check until the API is fixed.

## Shared setup

- **API key:** every template authenticates with an AgentLogic API key sent as the `X-API-Key` header (key format `al1_...`). A valid key bypasses the per-call x402 payment challenge and counts calls against the key's monthly quota instead. In each workflow the key lives in the **Config — EDIT ME** node as the placeholder `al1_REPLACE_ME` — paste your own key there after importing. (Key coverage note: self-serve keys are sold for Chain Data and Fetch + Extract; the Business Verify, Flaw Audit, and Site Intel sources accept the same header, but a key not registered for those services returns the x402 challenge instead. Each affected README says so.)
- **Alerts:** scheduled templates deliver through a configurable alert webhook URL from the Config node (a Discord or Slack incoming webhook works out of the box; the alert node can be swapped for n8n's native Telegram or Email nodes).
- **First run:** the stateful templates store a silent baseline on their first run and only alert from the second run onward.

## The forty templates

| # | Template | What it does | Trigger | Cost per run |
|---|----------|--------------|---------|--------------|
| 1 | [Wallet Watch](wallet-watch/) | Watches a wallet's native (+ optional token) balance and inbound transfers on Base (or another supported chain); alerts on balance moves beyond a threshold or new inbound transfers | Hourly schedule | US$0.003–0.005 |
| 2 | [Token Price Alert](token-price-alert/) | Polls spot prices for up to 5 tokens on one chain; alerts when any moves more than a set % since the last run | 15-minute schedule | US$0.005 (US$0.48/day) |
| 3 | [Token Profile Screener](token-profile-screener/) | Screens a list of tokens (metadata, spot price, window transfer activity) and delivers one digest message | Daily schedule | US$0.005 per token |
| 4 | [Web Page Change Monitor](web-page-change-monitor/) | Extracts a web page's text on a schedule and alerts only when the content actually changes | Hourly schedule | US$0.005 (US$0.12/day) |
| 5 | [Business Verify Onboarding Check](business-verify-onboarding/) | Webhook-triggered business check: website liveness/flaws plus optional Canada/US registry verdicts, routed to a "verified" or "review" branch with reasons | Webhook (POST) | US$0.02 per check |
| 6 | [Gas Alert](gas-alert/) | Checks gas prices across the supported EVM chains each run; alerts when any chain's gas is at or below a gwei threshold | 15-minute schedule | US$0.001 per chain (US$0.005 with all five) |
| 7 | [Bitcoin Fee Alert](btc-fee-alert/) | Reads recommended BTC fee rates plus a mempool summary; alerts when the recommended fee falls to/below a sat/vB threshold (optional mempool-clear condition) | 30-minute schedule | US$0.002 |
| 8 | [Solana Wallet Watch](solana-wallet-watch/) | Watches a Solana wallet's SOL balance against a silent first-run baseline; optionally tracks known transaction signatures by status (the API has no address transaction listing) | Hourly schedule | US$0.002 + US$0.002 per known signature |
| 9 | [ENS Profile Lookup](ens-lookup/) | Webhook-triggered ENS forward/reverse lookup; returns the resolved address (or name) as the webhook response, with a clean not-found shape | Webhook (POST) | US$0.003 per call |
| 10 | [Monthly Cost Basis Report](cost-basis-report/) | Fetches the UTXO cost basis / unrealized P&L report for one Bitcoin address and always sends the formatted report (totals + per-UTXO breakdown) | Monthly schedule (day 1) | US$0.10 |
| 11 | [Settlement Receipt Verifier](settlement-receipt-verifier/) | Seller-side: webhook takes a tx hash (or authorizer + nonce), checks the settlement receipt, and routes "confirmed" vs "not confirmed" outputs with the API's own proof fields | Webhook (POST) | US$0.005 per call |
| 12 | [Pay Preflight Guard](pay-preflight-guard/) | Webhook-triggered pre-payment check; outputs go / no-go with the API's failing fields as reasons and inconclusive reads as warnings | Webhook (POST) | US$0.002 per call |
| 13 | [Contract Value Monitor](contract-value-monitor/) | Polls one contract view call (user-supplied calldata); decodes a single-word return as uint256 and alerts on any change, or in threshold mode only on a threshold crossing; silent baseline on first run | Hourly schedule | US$0.002 |
| 14 | [Whale Transfer Alert](whale-transfer-alert/) | Watches one wallet's transfers of one token and alerts on transfers at/above a whole-token minimum. Wallet-scoped by API design — there is no global per-token transfer listing; the README documents the compromise | 15-minute schedule | US$0.002 |
| 15 | [Portfolio Digest](portfolio-digest/) | Daily digest of native + listed token balances across a configurable wallet list, compiled into one message | Daily schedule | Wallets × US$0.003 + pairs × US$0.002 (2 wallets + 2 tokens = US$0.014) |
| 16 | [Multichain Health Digest](multichain-health-digest/) | Daily digest of the latest block on each supported chain; flags any chain whose block has not advanced since the last run | Daily schedule | US$0.001 per chain (US$0.005 for all five) |
| 17 | [Headline Digest](headline-digest/) | Daily Fetch + Extract over a configurable URL list; compiles each page's title + text snippet into one digest message (failed pages listed as "could not extract") | Daily schedule | US$0.005 per URL |
| 18 | [Flaw Audit Site Check](flaw-audit-site-check/) | Webhook-triggered website flaw audit (full audit or lite check), returning the score and flaw list as the webhook response | Webhook (POST) | US$0.05 (audit) or US$0.01 (lite) per call |
| 19 | [Business Verify Batch Digest](business-verify-batch/) | Scheduled batch: runs a configurable list of businesses through Business Verify and compiles one pass / review / check-failed digest | Weekly schedule | US$0.02 per business (10 = US$0.20) |
| 20 | [Site Intel Snapshot](site-intel-snapshot/) | Daily Site Intel snapshot of one site (tech stack + SEO fields); alerts field-by-field when key fields change versus the stored previous snapshot | Daily schedule | US$0.07 (US$2.10 per 30 days) |
| 21 | [Allowance Monitor](allowance-monitor/) | Watches one ERC-20 allowance (wallet + spender + token) and alerts on any change, including flips of the API's unlimited-approval flag — a security watch for standing approvals | Hourly schedule | US$0.001 |
| 22 | [Token Balance Threshold](token-balance-threshold/) | Watches a wallet's holding of one token; alerts when the balance crosses a set threshold in either direction (silent baseline on first run) | Hourly schedule | US$0.002 |
| 23 | [BTC Wallet Watch](btc-wallet-watch/) | Watches a Bitcoin address's balance and newest transactions; alerts on any balance change or a new transaction in the API's newest-first window | Hourly schedule | US$0.004 |
| 24 | [BTC UTXO Report](btc-utxo-report/) | Weekly report for one Bitcoin address: UTXO count, total value, and the largest UTXOs from the returned set (the API caps the list at 100 and says so) | Weekly schedule (Mon 09:00) | US$0.002 |
| 25 | [Lightning Network Digest](lightning-network-digest/) | Weekly digest of Lightning Network totals, plus one configured node's alias/capacity/channels when a pubkey is set | Weekly schedule (Mon 09:00) | US$0.002 (US$0.004 with a watched node) |
| 26 | [LN Invoice Decoder](ln-invoice-decoder/) | Webhook-triggered BOLT11 invoice decode; returns the decoded fields (amount, payment hash, destination, expiry, description) as the webhook response | Webhook (POST) | US$0.002 per call |
| 27 | [Tx Confirmation Watcher](tx-confirmation-watcher/) | Polls one transaction hash every 5 minutes and alerts once when it is final on chain (the API reports status, not a confirmation count); deactivate after the alert | 5-minute schedule | US$0.002 per poll |
| 28 | [Token Info Lookup](token-info-lookup/) | Webhook-triggered quick lookup combining token metadata and spot price in one response (two API calls; no single combined endpoint exists) | Webhook (POST) | US$0.005 per call |
| 29 | [Multi-Wallet Token Watch](multi-wallet-token-watch/) | Watches one token's transfers across a configurable wallet list (one wallet-scoped call per wallet) and delivers one digest of movements | Hourly schedule | Wallets × US$0.002 |
| 30 | [Batch Settlement Verifier](batch-settlement-verifier/) | Polls a list of tx hashes against the settlement-receipt lookup; reports settled ones and flags any still unsettled past a set age, measured from when the workflow first saw the hash | Hourly schedule | Hashes × US$0.005 |
| 31 | [Structured Page Extractor](structured-page-extractor/) | Webhook-triggered page extraction; POSTs the extracted content as structured JSON to a configured endpoint, or returns it as the webhook response when no endpoint is set | Webhook (POST) | US$0.005 per call |
| 32 | [Site Content Archiver](site-content-archiver/) | Extracts every page in a configured URL list daily and POSTs each page's text to your own archive endpoint, stamped with the date; failed pages are listed, never fatal | Daily schedule (03:00) | US$0.005 per URL |
| 33 | [Broken Link Audit](broken-link-audit/) | On-demand Site Intel audit of a page's links (first 10 unique links — a hard API cap), returning the dead and redirecting ones as a report | Webhook (POST) | US$0.01 per call |
| 34 | [Domain Mailcheck](domain-mailcheck/) | Webhook-triggered mail-setup check for a domain: MX, SPF, DMARC verdicts, and a best-effort DKIM read (12 selectors probed; not-found is honestly reported as indeterminable) | Webhook (POST) | US$0.005 per call |
| 35 | [AI Visibility Report](ai-visibility-report/) | Webhook-triggered one-shot AI-visibility report for a site; presents the scaled score together with coverage, since only website-verifiable criteria are scored | Webhook (POST) | US$0.05 per call |
| 36 | [SEO Report](seo-report/) | Webhook-triggered one-shot Site Intel SEO report for a site, returned as the webhook response | Webhook (POST) | US$0.05 per call |
| 37 | [Stack Lookup](stack-lookup/) | Webhook-triggered tech-stack lookup for a site; "none detected" is a normal answer when no signals match | Webhook (POST) | US$0.02 per call |
| 38 | [Flaw Audit Batch](flaw-audit-batch/) | Scheduled batch of sites through the Flaw Audit lite check; one digest of flaw counts and top flaws per site (lite lists at most the top 3) | Weekly schedule (Mon 09:00) | US$0.01 per site |
| 39 | [Business Verify Lookup](business-verify-lookup/) | Webhook-triggered Business Verify lookup returning the full raw verdict untouched, with the request echoed — the simple companion to the onboarding router | Webhook (POST) | US$0.02 per check |
| 40 | [Token Screener Combo](token-screener-combo/) | Daily combined report: batch spot prices for up to 5 tokens plus a full profile screen of one watch token, compiled into one message | Daily schedule (09:00) | US$0.01 |

Each folder contains the importable workflow JSON and a README covering configuration, alert setup, exact per-run cost math, and honest limits.

## APIs used

- Chain Data API — https://chain-data-api.agentlogic.workers.dev (`/balance`, `/balances`, `/token-balance`, `/token-transfers`, `/token-prices`, `/token-profile`, `/token-info`, `/token-price`, `/allowance`, `/tx`, `/gas`, `/btc-fees`, `/btc-mempool`, `/btc-balance`, `/btc-txs`, `/btc-utxos`, `/ln-stats`, `/ln-node`, `/ln-decode`, `/sol-balance`, `/sol-tx`, `/ens`, `/cost-basis`, `/contract-read`, `/block`, `/pay-preflight`, `/settlement-receipt`)
- Fetch + Extract API — https://fetch-extract-api.agentlogic.workers.dev (`/extract`)
- Business Verify API — https://business-verify-api.agentlogic.workers.dev (`/verify`)
- Flaw Audit API — https://flaw-audit-api.agentlogic.workers.dev (`/audit`, `/check`)
- Site Intel API — https://site-intel-api.agentlogic.workers.dev (`/stack`, `/seo`, `/links`, `/mailcheck`, `/ai-visibility`)
