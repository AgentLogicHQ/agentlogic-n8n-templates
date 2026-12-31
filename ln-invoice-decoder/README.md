# LN Invoice Decoder — n8n Template

An n8n workflow template for AgentLogic's Chain Data API. Send it a
BOLT11 Lightning invoice, and it returns the decoded fields — payment
hash, destination public key, amount, expiry, and description — as the
webhook response. The API decodes the invoice locally (no external
service is consulted by the API), so the answer is exactly the
invoice's own contents.

This is a staged template file. It is not published, deployed, or
connected to a live account. No credentials are embedded.

## What it does

1. Receives a POST on a webhook carrying a BOLT11 invoice string.
2. Calls Chain Data: `GET https://chain-data-api.agentlogic.workers.dev/ln-decode`
3. Formats the decoded fields in a Code node.
4. Responds to the webhook caller with those fields as JSON.

Only core n8n nodes are used: Webhook, Set, HTTP Request, Code,
Respond to Webhook, and Sticky Note. There are no custom or community
packages and no credentials stored in the workflow.

## Import and set up

1. In n8n, import `ln-invoice-decoder.json` (Workflows → Import from
   File).
2. Open the **Config — EDIT ME** node and set the one setting described
   below.
3. Activate the workflow.
4. POST to the webhook path `ln-invoice-decoder` on your n8n instance.

## What it does, step by step

1. **Webhook — LN Invoice Decoder** starts the run (POST, path
   `ln-invoice-decoder`, response mode: response node).
2. **Config — EDIT ME** supplies the API key and merges it with the
   incoming webhook body (it keeps the other input fields), so the
   rest of the workflow can use the payload and the setting together.
3. **Build Decode Query** builds the query string: `invoice` is set
   from the webhook body's `invoice`, URL-encoded by
   `URLSearchParams`.
4. **GET /ln-decode** calls the API with the `X-API-Key` header taken
   from Config.
5. **Format Result** shapes the API response into the response field
   set below (every decoded field, `null` where the API returns
   `null`).
6. **Respond — Decoded** returns that JSON to the webhook caller.

## Webhook payload

Method: `POST`
Path: `ln-invoice-decoder`
Content type: `application/json`

| Field | Required | Notes |
|---|---|---|
| `invoice` | Yes | A BOLT11 payment request: `lnbc...` for mainnet or `lntb...` for testnet, bech32 checksum-validated by the API. Sent to the API as the required `invoice` query parameter. |

Example:

```bash
curl -X POST "https://YOUR-N8N-INSTANCE/webhook/ln-invoice-decoder" \
  -H "Content-Type: application/json" \
  -d '{
    "invoice": "lnbc2500u1pvjluez..."
  }'
```

(The invoice value above is truncated exactly as the API's own
documentation example shows it; send a complete, real invoice from
your wallet or node — a truncated one fails the bech32 checksum and
answers 400, as the limits below describe.)

## Config fields

The one setting lives in the **Config — EDIT ME** Set node. Edit it
directly in that node; nothing else in the workflow needs editing.

| Field | Default in template | What it is |
|---|---|---|
| `apiKey` | `al1_REPLACE_ME` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It is sent on the decode call as the `X-API-Key` header. Replace the placeholder; never commit or share a real key. |

## How the API call is built

The **Build Decode Query** Code node builds the query string:

- `invoice` is always set, from the webhook body's `invoice`,
  URL-encoded via `URLSearchParams`.

The **GET /ln-decode** HTTP Request node then calls:

```text
https://chain-data-api.agentlogic.workers.dev/ln-decode?<query>
```

with header:

```text
X-API-Key: <your apiKey from Config>
```

Note the shape the API itself imposes: `/ln-decode` is a **GET**
endpoint whose only parameter is `invoice` in the **query string**
(verified in the API source: route handler and
`decodeBolt11({ invoice })` in `bitcoin.js`). There is no POST variant
and no JSON-body variant, so this template passes the invoice as an
encoded query parameter even though the webhook receives it in a JSON
body. A side effect is that very long invoices make for long URLs,
which is inherent to the API's design, not something the template can
change.

The API response shape, exactly as the source returns it:

```json
{
  "ok": true,
  "network": "bitcoin",
  "currency": "bc",
  "amountSats": "250000",
  "amountMsat": "250000000",
  "timestamp": 1496314658,
  "timestampIso": "2017-06-01T10:57:38.000Z",
  "expirySeconds": 3600,
  "expiryIsDefault": false,
  "expiresAt": 1496318258,
  "expiresAtIso": "2017-06-01T11:57:38.000Z",
  "paymentHash": "<64 hex chars>",
  "paymentSecretPresent": false,
  "destinationPubkey": "<66 hex chars>",
  "destinationSource": "signature recovery",
  "description": "coffee",
  "descriptionHash": null,
  "minFinalCltvExpiryDelta": 9,
  "durationMs": 0
}
```

Field notes from the source:

- `amountSats` / `amountMsat` are strings, and both are `null` for an
  amountless invoice (one whose human-readable part carries no
  amount) — that is a valid decode, not an error.
- `description` and `descriptionHash` are alternatives: an invoice
  carries one or the other, and the unused one is `null`.
- `expirySeconds` falls back to the BOLT11 default (3600) when the
  invoice has no expiry field, with `expiryIsDefault: true` saying so.
- `destinationPubkey` comes from the invoice's payee (`n`) field when
  present (`destinationSource: "payee field"`), otherwise it is
  recovered from the invoice signature
  (`destinationSource: "signature recovery"`); it can be `null` if
  neither yields a key.
- `paymentSecretPresent` is a boolean flag only — the secret itself is
  never returned.

## Response shape

**Respond — Decoded** returns the decoded fields (the API's `ok` and
`durationMs` bookkeeping fields are dropped by **Format Result**;
everything else is carried through unchanged):

```json
{
  "network": "bitcoin",
  "currency": "bc",
  "amountSats": "250000",
  "amountMsat": "250000000",
  "timestamp": 1496314658,
  "timestampIso": "2017-06-01T10:57:38.000Z",
  "expirySeconds": 3600,
  "expiryIsDefault": false,
  "expiresAt": 1496318258,
  "expiresAtIso": "2017-06-01T11:57:38.000Z",
  "paymentHash": "<64 hex chars>",
  "paymentSecretPresent": false,
  "destinationPubkey": "<66 hex chars>",
  "destinationSource": "signature recovery",
  "description": "coffee",
  "descriptionHash": null,
  "minFinalCltvExpiryDelta": 9
}
```

## Cost per run

US$0.002 per `/ln-decode` call. Each webhook execution makes one
decode call, so each invoice decoded costs **US$0.002**, subject to
your API key's monthly quota when a key is used (see below).

## API-key auth

Every API call in this template sends your own AgentLogic API key as
the `X-API-Key` header, in the form `al1_<keyId>_<secret>`. A valid
key bypasses the x402 payment challenge on the Chain Data API and
counts the call against that key's monthly quota instead of charging
per call through x402. An invalid, revoked or expired key returns 401
and an over-quota key returns 429.

The template ships with the placeholder `al1_REPLACE_ME` only. No real
key is embedded, and no n8n credentials are stored in the workflow
file. Keep your key private: anyone with it can spend your quota.

API base used by the call:
`https://chain-data-api.agentlogic.workers.dev`

Endpoint used:

- `GET /ln-decode?invoice=<BOLT11 payment request>` — local BOLT11
  decode (`{ok, network, currency, amountSats, amountMsat, timestamp,
  timestampIso, expirySeconds, expiryIsDefault, expiresAt,
  expiresAtIso, paymentHash, paymentSecretPresent, destinationPubkey,
  destinationSource, description, descriptionHash,
  minFinalCltvExpiryDelta, durationMs}`).

## Notes and limits

- **Malformed invoices are an error, not a result.** The API answers
  400 for an invoice that does not start with `lnbc`/`lntb`, fails
  its bech32 checksum, has a malformed amount, or lacks the payment
  hash field (all verified in `decodeBolt11Invoice` in
  `bitcoin.js`). The HTTP Request node fails the execution on that
  400, so the webhook caller gets an n8n execution error rather than
  a decoded-fields response. There is no `found: false` shape on this
  endpoint to branch on — unlike `/ln-node`, absence is not a concept
  here, so this template deliberately has no not-found branch.
- **A missing `invoice` in the webhook body fails the same way:** the
  query builder sends an empty `invoice`, the API answers 400
  ("invoice is required"), and the execution fails at the
  **GET /ln-decode** node. This template does not pre-validate the
  payload; send `invoice` on every call.
- Decoding is purely local parsing of the invoice string: the API
  does not check whether the invoice has been paid, whether it is
  still unexpired at call time (compare `expiresAt` yourself), or
  whether the destination node exists. `expiresAt` / `expiresAtIso`
  are computed from the invoice's own timestamp plus its expiry.
- This template does not retry failed API calls, cache results, or
  deduplicate submissions. Add those nodes yourself if your process
  needs them.
