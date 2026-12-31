# ENS Profile Lookup — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. Send it an ENS name, and it returns the address that name resolves to on Ethereum mainnet. Send it a 0x address instead, and it returns that address's primary ENS name (the reverse lookup the same API endpoint performs). A name that does not resolve is a normal answer, not an error: the workflow responds with `found: false` instead of failing the execution.

This is a staged template file. It is not published, deployed, or connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/ens`
3. Formats the response in a Code node, keying the branch on the API's own `resolved` field.
4. Responds to the webhook caller with either a `found: true` or a `found: false` result.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code, IF, Respond to Webhook, and Sticky Note. There are no custom or community packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `ens-lookup.json` (Workflows → Import from File).
2. Open the **Config — EDIT ME** node and set the one setting described below.
3. Activate the workflow.
4. POST to the webhook path `ens-lookup` on your n8n instance.

## What it does, step by step

1. **Webhook — ENS Lookup** starts the run (POST, path `ens-lookup`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the incoming webhook body (it keeps the other input fields), so the rest of the workflow can use the payload and the setting together.
3. **Build ENS Query** builds the query string: `name` is always set, and `chain` is added only when non-empty.
4. **GET /ens** calls the API with the `X-API-Key` header taken from Config.
5. **Format Result** reads the API response and sets `decision` to `found` when the API's `resolved` is `true`, otherwise `not_found`. It also carries the full raw response on its output as `ensResponse`.
6. **Resolved?** branches on `decision`:
   - True branch — **Found Output** shapes the response, then **Respond — Found** returns it.
   - False branch — **Not Found Output** shapes the response, then **Respond — Not Found** returns it.

## Webhook payload

Method: `POST`
Path: `ens-lookup`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | An ENS name to resolve (a bare label gets `.eth` appended by the API), or a 0x address for the reverse (primary name) lookup. Sent to the API as the required `name` query parameter. |
| `chain` | No | Sent to the API only when non-empty. The API only accepts `ethereum` for ENS — see the limits below. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/ens-lookup" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "vitalik.eth"
  }'
```

Reverse lookup example: send an address as `name`, for example `{ "name": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045" }`.

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the ENS call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

## How the API call is built

The **Build ENS Query** Code node builds the query string:

- `name` is always set, from the webhook body's `name`.
- `chain` is added only when non-empty.

The **GET /ens** HTTP Request node then calls:

```text
https://chain-data-api.agentlogic.workers.dev/ens?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

The API response shapes, exactly as the source returns them:

Forward lookup (name in, address out):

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

Reverse lookup (address in, primary name out): the same fields, with `address` carrying the address you sent and `name` carrying the primary name it resolved to.

Not resolved, in either direction: the API still answers 200 with `resolved: false`, and the field that did not resolve is `null` (`address: null` on a forward lookup, `name: null` on a reverse lookup). There is no `found` field and no error field in the API response — `resolved` is the signal, and this workflow's branch is built on it.

## Response shapes

Found branch — **Respond — Found** returns:

```json
{ "found": true, "name": "vitalik.eth", "address": "0x...", "chain": "ethereum", "chainId": 1, "resolved": true }
```

On a reverse lookup, `name` is the primary name found and `address` is the address you sent.

Not-found branch — **Respond — Not Found** returns:

```json
{ "found": false, "name": "nope-not-real.eth", "address": null, "chain": "ethereum", "chainId": 1, "resolved": false }
```

The workflow adds the `found` boolean itself, mirroring the API's `resolved`; both are present in both branch outputs so a caller can key on either. The full raw ENS response is also carried on the **Format Result** output as `ensResponse`, if you want to extend the workflow to log or forward it.

## Cost per run

US$0.003 per `/ens` call. Each webhook execution makes one ENS call, so each lookup costs **US$0.003**, subject to your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid key bypasses the x402 payment challenge on the Chain Data API and counts the call against that key's monthly quota instead of charging per call through x402. An invalid, revoked or expired key returns 401 and an over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real key is embedded, and no n8n credentials are stored in the workflow file. Keep your key private: anyone with it can spend your quota.

API base used by the call: `https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /ens?name=<ENS name or 0x address>` — ENS forward resolution on Ethereum mainnet, or reverse (primary name) resolution when `name` is an address (`{ok, chain, chainId, name, resolved, address, durationMs}`). Optional `chain` parameter exists on this endpoint, but only the value `ethereum` is accepted.

## Notes and limits

- ENS is Ethereum mainnet only in this API. The endpoint accepts a `chain` parameter, but any value other than `ethereum` is rejected with a 400 validation error ("ENS is only available on ethereum"), and the HTTP Request node will fail the execution on that error. Leave `chain` empty, or set it to `ethereum`.
- This endpoint returns the resolved address (or the primary name, in reverse) only. It does not return ENS text records (avatar, email, URL, etc.) — the source performs a resolver `addr` lookup (and a `name` lookup in reverse) and nothing more, so this template cannot surface records the API does not return.
- A name with no resolver, or a resolver whose address is the zero address, answers `resolved: false` with `address: null`. That is the not-found branch, and it is a successful execution, not a failure.
- A missing `name` in the webhook body fails at the API with a 400 (the parameter is required), which fails the execution at the **GET /ens** node. This template does not pre-validate the payload; send `name` on every call.
- This template does not retry failed API calls, cache results, or deduplicate submissions. Add those nodes yourself if your process needs them.
