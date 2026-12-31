# Eth ENS + Wallet Lookup — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. Send it an ENS name, and it resolves the name on Ethereum mainnet, fetches the wallet profile for the resolved address, and returns one combined profile as the webhook response. Send it a 0x address instead, and it reverse-resolves the address's primary ENS name and returns the same combined profile for that address. A name that does not resolve is a normal answer, not an error: the workflow responds with a clean `found: false` shape and does not fabricate a profile.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/ens`
3. If an address is known (a resolved forward lookup, or the address the caller sent), calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/wallet-profile?address=<address>&chain=ethereum`
4. Combines the ENS result and the wallet-profile fields into one JSON profile and returns it via Respond to Webhook.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `eth-ens-wallet-lookup.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the settings described below.
3. Activate the workflow.
4. POST to the webhook path `eth-ens-wallet-lookup` on your n8n instance.

## What it does, step by step

1. **Webhook — ENS Wallet Lookup** starts the run (POST, path `eth-ens-wallet-lookup`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and the chain (`ethereum`) and merges them with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the settings together.
3. **Build ENS Query** reads the lookup value from the body's `name` field (an `address` field is also accepted). A value matching the 0x address shape is treated as a reverse lookup; anything else is treated as an ENS name (forward lookup). It builds the query string with `name` and `chain=ethereum`.
4. **GET /ens** calls the API with the `X-API-Key` header taken from Config.
5. **Prepare Wallet Lookup** reads the API's `resolved` field and works out the wallet address: on a forward lookup, the resolved address (or none, if `resolved` is `false`); on a reverse lookup, the address the caller sent.
6. **Has Address?** branches:
   - True branch — **GET /wallet-profile** fetches the profile, **Combine Profile** merges it with the ENS result, and **Respond — Profile** returns it.
   - False branch — **Not Found Output** shapes the not-found response, and **Respond — Not Found** returns it. No wallet-profile call is made on this branch.

## Webhook payload

Method: `POST`
Path: `eth-ens-wallet-lookup`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | An ENS name to resolve (a bare label gets `.eth` appended by the API), or a 0x address for the reverse (primary name) lookup. Sent to the API as the required `name` query parameter of `/ens`. |
| `address` | No | Accepted as an alternative to `name`; if both are present, `name` wins. |

Example (forward lookup):

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/eth-ens-wallet-lookup" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "vitalik.eth"
  }'
```

Reverse lookup example: send an address as `name`, for example `{ "name": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045" }`. (`vitalik.eth` and its well-known address are public examples used in these docs only.)

## Config fields

The settings live in the **Config — EDIT ME** Set node. Edit them directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on both API calls as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |
| `chain` | `ethereum` | The chain passed to both calls. `/ens` accepts only `ethereum`; `/wallet-profile` is called with this value too, so the profile is the Ethereum mainnet profile. |

## How the API calls are built

**ENS call.** The **Build ENS Query** Code node builds the query string (`name` always set, `chain` set from Config), and the **GET /ens** HTTP Request node calls:

```text
https://chain-data-api.agentlogic.workers.dev/ens?<query>
```

**Wallet-profile call.** When an address is known, the **GET /wallet-profile** HTTP Request node calls:

```text
https://chain-data-api.agentlogic.workers.dev/wallet-profile?address=<address>&chain=ethereum
```

Both calls send the header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shapes, exactly as the source returns them:

ENS forward lookup (name in, address out):

```json
{
  "ok": true,
  "chain": "ethereum",
  "chainId": 1,
  "name": "vitalik.eth",
  "resolved": true,
  "address": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
  "durationMs": 0
}
```

ENS reverse lookup (address in, primary name out): the same fields, with `address` carrying the address you sent and `name` carrying the primary name it resolved to.

ENS not resolved, in either direction: the API still answers 200 with `resolved: false`, and the field that did not resolve is `null` (`address: null` on a forward lookup, `name: null` on a reverse lookup). There is no `found` field and no text records in the API response — `resolved` is the signal, and this workflow's branch is built on it.

Wallet profile (`/wallet-profile`, EVM path):

```json
{
  "ok": true,
  "chain": "ethereum",
  "chainId": 1,
  "address": "0x...",
  "hasCode": false,
  "symbol": "ETH",
  "balanceWei": "0",
  "balance": "0",
  "transactionCount": 0,
  "tokenBalances": [],
  "knownTokensChecked": 4,
  "activity": {
    "outgoingTransactionCount": 0,
    "hasOutgoingActivity": false,
    "hasBalance": false,
    "firstOutgoingBlock": null,
    "firstOutgoingTimestamp": null,
    "firstOutgoingTimestampIso": null,
    "walletAgeDays": null,
    "latestBlockNumber": 0,
    "ageBasis": null
  },
  "notes": ["..."],
  "durationMs": 0
}
```

`tokenBalances` entries carry `token`, `symbol`, `decimals`, `balanceRaw`, and `balance`, and only non-zero balances of the well-known tokens checked (plus any tokens passed via the API's `tokens` parameter, which this template does not set) are included.

## Response shapes

Profile branch — **Respond — Profile** returns the combined profile:

```json
{
  "found": true,
  "ensName": "vitalik.eth",
  "name": "vitalik.eth",
  "address": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
  "resolved": true,
  "direction": "forward",
  "chain": "ethereum",
  "chainId": 1,
  "hasCode": false,
  "symbol": "ETH",
  "balanceWei": "...",
  "balance": "...",
  "transactionCount": 0,
  "tokenBalances": [],
  "knownTokensChecked": 4,
  "activity": { "...": "the API activity object, as returned" },
  "notes": ["..."],
  "walletProfile": { "...": "the full raw /wallet-profile response" },
  "ensResponse": { "...": "the full raw /ens response" }
}
```

On a reverse lookup, `ensName`/`name` is the primary name found (or `null` if the address has none — `resolved` is then `false`, but the wallet profile is still returned, because the address itself was given), `address` is the address you sent, and `direction` is `"reverse"`.

Not-found branch (forward lookup only) — **Respond — Not Found** returns:

```json
{
  "found": false,
  "ensName": "nope-not-real.eth",
  "name": null,
  "address": null,
  "resolved": false,
  "direction": "forward",
  "chain": "ethereum",
  "chainId": 1,
  "walletProfile": null,
  "note": "The ENS name did not resolve to an address (the API answered resolved: false at HTTP 200), so no wallet profile was fetched. Nothing here is fabricated.",
  "ensResponse": { "...": "the full raw /ens response" }
}
```

The workflow adds the `found` boolean itself, mirroring whether a profile was produced; the API's own `resolved` is carried alongside it.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /ens` | US$0.003 |
| `GET /wallet-profile` | US$0.005 |
| **Total per completed lookup** | **US$0.008** |

A forward lookup whose name does not resolve stops after the `/ens` call, so that execution costs **US$0.003** — no wallet profile is fetched for an address that does not exist. Subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the Chain Data API and counts the call against that key's monthly quota instead of charging per call through x402. An invalid, revoked or expired key returns 401 and an over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the calls: `https://chain-data-api.agentlogic.workers.dev`

Endpoints used:

- `GET /ens?name=<ENS name or 0x address>&chain=ethereum` — ENS forward resolution on Ethereum mainnet, or reverse (primary name) resolution when `name` is an address (`{ok, chain, chainId, name, resolved, address, durationMs}`).
- `GET /wallet-profile?address=<address>&chain=ethereum` — wallet trust read (`{ok, chain, chainId, address, hasCode, symbol, balanceWei, balance, transactionCount, tokenBalances, knownTokensChecked, activity, notes, durationMs}`).

## Notes and limits

- **ENS is Ethereum mainnet only in this API — so this template is inherently Ethereum-only.** The `/ens` endpoint accepts a `chain` parameter, but any value other than `ethereum` is rejected with a 400 validation error ("ENS is only available on ethereum"), and the HTTP Request node will fail the execution on that error. `/wallet-profile` does accept a `chain` parameter and supports other chains, but this template pins it to `ethereum` from Config so the profile always matches the ENS result.
- **ENS returns the resolved address (or primary name) only.** The endpoint does not return ENS text records (avatar, email, URL, etc.) — the source performs a resolver `addr` lookup (and a `name` lookup in reverse) and nothing more, so this template cannot surface records the API does not return.
- **Wallet age is honestly labelled.** The profile's `activity.walletAgeDays` is derived from the block of the wallet's first *outgoing* transaction (the `ageBasis` field says so). For a receive-only wallet (nonce zero) it is `null`, with the reason stated in the API's `notes` — the workflow passes `activity` and `notes` through unchanged rather than inventing an age.
- **`hasCode` is code presence, not a contract verdict.** It reports whether `eth_getCode` returns code at the address (a contract, or an EIP-7702 delegated EOA), per the API's own notes.
- **`tokenBalances` is not an exhaustive inventory.** It covers the well-known tokens the API checks on Ethereum (`knownTokensChecked`) — non-zero balances only. No public RPC can enumerate every token an address holds, and this template does not pretend otherwise.
- **`transactionCount` is the outgoing count.** It is the account nonce: transactions sent *from* the address. Incoming transfers are not counted by any RPC read.
- A name with no resolver, or a resolver whose address is the zero address, answers `resolved: false` with `address: null`. That is the not-found branch, and it is a successful execution, not a failure.
- A missing `name` (and no `address`) in the webhook body fails at the API with a 400 (the parameter is required), which fails the execution at the **GET /ens** node. This template does not pre-validate the payload; send a lookup value on every call.
- This template does not retry failed API calls, cache results, or deduplicate submissions. Add those nodes yourself if your process needs them.
