# Lightning Network Digest — AgentLogic Chain Data (n8n template)

Once a week, fetch Lightning Network totals through the AgentLogic
Chain Data API — and, if you configure one, a snapshot of a single
Lightning node — compile them into one digest message, and post it to
your alert webhook. This template is a **digest**: every run always
sends its one compiled message. It is not a change alert, so there is
no baseline and no silent first run.

Built with core n8n nodes only (Schedule Trigger, Set, HTTP Request,
IF, Code, Sticky Note). No custom or community packages, and no
credentials stored in the workflow.

## Import and set up

1. In n8n, import `lightning-network-digest.json` (Workflows → Import
   from File).
2. Open the **Config — EDIT ME** node and fill in every field below.
3. Make sure your alert webhook exists (see "Setting the alert
   webhook").
4. The schedule ships as a weekly interval (Mondays at 09:00 in your
   n8n instance's timezone, in the **Schedule — Weekly** node); edit
   that node to pick a different day or time.
5. Activate the workflow.

## What it does, step by step

1. **Schedule — Weekly** starts the run (Mondays, 09:00 by default).
2. **Config — EDIT ME** supplies all settings as workflow data.
3. **Get LN Stats** calls `GET /ln-stats` (no parameters).
4. **Has Node Pubkey?** — if `nodePubkey` in Config is non-empty,
   **Get LN Node** calls `GET /ln-node` for it; if it is empty, that
   call (and its cost) is skipped and the run goes straight to the
   digest step.
5. **Build Digest** compiles one message: the network totals section
   (channels, nodes, total / average / median capacity, and the
   clearnet / Tor / unannounced node counts), plus — only when a
   pubkey was configured — a watched-node section. An unknown pubkey
   is a normal result (the API answers `found: false`), and the
   digest says "Not found" for it instead of failing.
6. **Send Alert** POSTs `{"text": "<digest>"}` to your alert webhook.
   This happens on **every** run, unconditionally — exactly one
   message per run.

## Config fields

Edit these in the **Config — EDIT ME** node. Nothing else in the
workflow needs editing.

| Field | What to put in it |
| --- | --- |
| `apiKey` | Your own AgentLogic API key, in the form `al1_<keyId>_<secret>`. It ships as the placeholder `al1_REPLACE_ME` — replace it. This is the only place the key appears; the workflow stores no n8n credentials. |
| `nodePubkey` | Optional. One Lightning node public key to watch: a compressed secp256k1 key, 66 hex characters starting `02` or `03` (the form the API requires). Ships empty — leave it empty to skip the `/ln-node` call, or fill it in to add the watched-node section. Example of the form: `03864ef025fde8fb587d989186ce6a4a186895ee44a926bfc370e2c366597a3f8f`. |
| `alertWebhookUrl` | Full URL of your incoming alert webhook. Ships as `https://REPLACE_ME/alert-webhook` — replace it. See the next section. |

## Setting the alert webhook

The **Send Alert** node POSTs JSON `{"text": "..."}` to
`alertWebhookUrl`. Any service that accepts an incoming webhook with a
`text` field works:

- **Discord:** Server Settings → Integrations → Webhooks → New Webhook,
  pick a channel, copy the webhook URL, paste it as `alertWebhookUrl`.
  Discord accepts a `content` field rather than `text`; either rename
  the body field in the Send Alert node from `text` to `content`, or
  use a Slack-compatible webhook bridge. The digest text itself is
  unchanged.
- **Slack:** Create an Incoming Webhook for a channel (Slack app
  settings → Incoming Webhooks), copy its URL, paste it as
  `alertWebhookUrl`. Slack accepts the `{"text": "..."}` body as sent.
- **Any similar service:** any endpoint that accepts a POST with a JSON
  `text` field works the same way.

You can also swap the webhook out entirely: replace the **Send Alert**
HTTP Request node with an n8n Telegram node, Email node, or another
notification node you prefer, and feed it the `alertText` output of the
**Build Digest** node.

## How the API calls are built

Both HTTP Request nodes send the header
`X-API-Key: <apiKey from Config>`:

```text
GET https://chain-data-api.agentlogic.workers.dev/ln-stats
GET https://chain-data-api.agentlogic.workers.dev/ln-node?pubkey=<node pubkey>   (only when nodePubkey is set)
```

`/ln-stats` takes **no parameters at all** — verified in the API
source (route handler and `getLnStats()` in `bitcoin.js`) — so the
template sends none. `/ln-node` takes exactly one required parameter,
`pubkey`.

The API response shapes, exactly as the source returns them:

- `GET /ln-stats` — `{ok, network, channelCount, nodeCount,
  totalCapacitySats, totalCapacity, avgCapacitySats,
  medianCapacitySats, torNodes, clearnetNodes, unannouncedNodes,
  snapshotAdded, durationMs}`, with `network` always `"lightning"`.
  Capacity figures in sats are strings; `totalCapacity` is the same
  total in BTC. Any figure the upstream snapshot lacks is `null`, and
  the digest shows it as `n/a` rather than inventing a value.
- `GET /ln-node` (found) — `{ok, network, found, pubkey, alias,
  capacitySats, capacity, channelCount, openedChannelCount,
  closedChannelCount, firstSeen, firstSeenIso, updatedAt, updatedAtIso,
  city, country, countryCode, durationMs}`. `city`, `country`, and
  `countryCode` are `null` when the node does not announce a location;
  the digest then says "not announced".
- `GET /ln-node` (unknown pubkey) — `{ok, network, found: false,
  pubkey, durationMs}` only: no alias, capacity, or channel fields
  exist in that response, and the digest's watched-node section
  reports the not-found result instead of formatting missing fields.

## Cost per run

| Call | Price |
| --- | --- |
| `GET /ln-stats` | US$0.002 |
| `GET /ln-node` (only if `nodePubkey` is set) | US$0.002 |

- Per run, no watched node: **US$0.002**
- Per run, with a watched node: US$0.002 + US$0.002 = **US$0.004**
- At the default weekly schedule: **US$0.002–0.004 per week** (about
  US$0.104–0.208 per year)

With an API key these calls count against the key's monthly quota; the
figures above are the underlying per-call prices for reference.

## API-key auth

Every API call in this workflow sends the header:

```
X-API-Key: al1_<keyId>_<secret>
```

using the `apiKey` value from Config. A valid AgentLogic API key
bypasses the x402 payment challenge on the Chain Data API, and calls
count against that key's monthly quota instead of being paid per call
at call time. Keep your key private: anyone with it can spend your
quota. The template only ever contains the placeholder
`al1_REPLACE_ME`.

API base used by all calls:
`https://chain-data-api.agentlogic.workers.dev`

## First-run baseline behaviour

None — and that is deliberate. This template is not stateful: it keeps
no snapshot in workflow static data, and **every run sends its full
digest**, including the first. There is no week-over-week change
comparison in the digest; it reports the network as the API returns it
that week. If you want a trial run before the schedule takes over,
execute it manually once and expect one digest at your webhook.

## Notes and limits

- **One node only.** `/ln-node` looks up exactly one pubkey per call,
  so the digest watches at most one node. To watch more nodes, copy
  the **Get LN Node** + digest pattern per node yourself — each extra
  node is another US$0.002 call per run.
- The digest step reads the earlier HTTP nodes' outputs by node name,
  so it tolerates the node call being skipped. Do not rename the HTTP
  nodes or the Config node without updating the expressions and the
  Code node to match.
- `snapshotAdded` is carried into the digest header exactly as the API
  returns it (the upstream snapshot's own timestamp value); the
  template does not reinterpret it.
- This template is provided as a starting point: test it with a manual
  execution and a webhook you control before relying on its digests.
