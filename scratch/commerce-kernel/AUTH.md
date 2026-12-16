# Auth: who may change store state (and why money isn't part of it)

Mechanism spec for the open question in [DATA](./DATA.md) ("write auth model") that blocks [issue 01](./issues/01-inventory-contract.md) acceptance. No implementation here — the mechanism and its boundaries only.

## The founding constraint

**App auth gates state; rails gate money.** What the composition's auth protects is inventory and order integrity — items, statuses, fulfillment. What it never touches is money movement: buyers sign transfers in their wallets, adapters submit what the buyer signed, treasuries receive under NEAR Business multisig. The composition holds **no private keys** and is never a signatory on any transfer.

Two consequences worth stating plainly:

1. The worst outcome of a full hosting compromise is defacement and downtime of one store — never theft, never treasury loss, never unauthorized publishes (publishes are NEAR-signed; that authority lives at the account/contract level, not in the app).
2. **The server verifies, never signs.** No keys at rest anywhere in the storefront. Human convenience is preserved with minted capability sessions (below), not with server-held credentials.

## Principals

| Principal | What it is | Authority |
|---|---|---|
| **Owner** | The NEAR account (or the Treasury Contract acting through its proposal flow) | Full: items, config, agent registry, fulfillment |
| **Registered agent** | A NEAR keypair the owner generated for a coding agent, registered in store config with an explicit role | Scoped by role, revocable instantly |
| **Buyer** | Unauthenticated until payment; the paying wallet is the buyer identity for everything that matters afterward | Checkout initiation (bounded); cancel via wallet signature |
| **Machine** | The composition's internal calls (`orders` → `inventory`/`payment` via `pluginsClient`) | Trusted by transport boundary; recorded as `actor: machine` in the event log |
| **Multisig** | NEAR Business Treasury Contract | Publishes and funds at the NEAR level, natively — not an app-layer mechanism |

Agent roles are additive and per-key: `listing` (create/edit items, submit drafts for approval), `fulfillment` (order transitions, in-person mark-sold, refunds), `checkout` (may drive buyer-side flows; spending limits live at the rail, in the Intents agent-connect wallet — store auth never grants money movement). Unregistered keys are anonymous.

**MVP scope cut for team stores:** members hold registered agent keys with roles; threshold-governed *publishes* happen at the NEAR/multisig level. Threshold-governed *in-app data proposals* are post-MVP — members-as-agents is the bridge, and it's honest about it.

## Credential flavors

1. **Signed requests (agents, API clients).** Every authenticated write carries: principal account, role claim, nonce, issued-at, expiry, and the digest of the exact request payload (canonical JSON per [DATA](./DATA.md)). The server verifies the ED25519 signature against the principal's current NEAR key, checks the window and nonce, and recomputes the digest from the bytes it actually received. Stateless, replay-proof, tamper-evident. Signing software is a coding agent's native mode — no ceremony needed.
2. **Capability sessions (human dashboard).** A human cannot sign every click, and the server must not hold keys to do it for them. So: the owner signs **one** handshake ("mint dashboard session"); the server returns a short-lived bearer capability — role-scoped, minutes-not-hours expiry, bound to the config generation. Clicks carry the capability; the server checks it. Sessions die on expiry, on revocation, or on any config-generation bump.
3. **Status tokens (order links).** A random 128-bit token in the order link, stored hashed, scoped to one order, valid while the order is unresolved. Read-only. Link forwarding is accepted read exposure for MVP.
4. **Wallet signatures (buyer, destructive acts).** Buyer cancel/refund-eligibility requires a signature from the **paying wallet** (recorded on the payment intent). Possession of the key that moved the money is the authorization to un-move it. Fiat adapters inherit the processor's verification instead (post-MVP).

## Authorization matrix

| Action | Owner | Agent `listing` | Agent `fulfillment` | Agent `checkout` | Buyer | Machine |
|---|---|---|---|---|---|---|
| Create / edit item | ✓ | ✓ | — | — | — | — |
| Submit listing draft | — | proposes only | — | — | — | — |
| Approve listing draft | ✓ | — | — | — | — | — |
| Fulfill / mark shipped | ✓ | — | ✓ | — | — | ✓ (guarded) |
| Mark sold (in-person sale) | ✓ | — | ✓ | — | — | ✓ (via settlement) |
| Checkout initiation | ✓ | — | — | ✓ | ✓ anonymous, bounded | — |
| Buyer cancel (pre-fulfillment) | ✓ | — | ✓ | — | paying-wallet signature | — |
| Refund (post-payment) | ✓ | — | ✓ | — | — | — |
| Store config / agent registry | ✓ | — | — | — | — | — |
| Theme edits | ✓ (proposable in team stores) | — | — | — | — | — |
| Publish / upgrade | NEAR-level (multisig if Treasury) | — | — | — | — | — |

Anonymous checkout is **bounded, not free**: per-item pending-order cap, reservation lazy-expiry (below), hosting-level rate limits. A reserve without a payment attempt is a lease, not a lock.

## Replay protection and lazy expiry

- **Nonce cache** per principal; window equals the signature expiry (minutes); duplicates rejected. At MVP scale the cache is the orders plugin's own persistence — single writer per store, no coordination.
- **Reservations expire without a scheduler.** Reservations carry an `expiresAt`; expiry is enforced **lazily** — any later dispatch touching the order, or a conflicting reserve on the same item, reclaims expired reservations first. This keeps the MVP consistent with "auto-cancel timers are v1": no scheduled-job dependency anywhere.

## Composition-privacy: what the runtime actually guarantees (verified in source)

Verified against `everything-project/everything-dev` (host + every-plugin packages), December 2026:

**Internal calls are private by construction.** `pluginsClient` siblings are **in-process router invocations** — the host loads all composed plugins into one process via Module Federation, and a sibling's `client` is `createRouterClient(router, …)` invoked directly on the live router object (host/src/services/plugins.ts: "in-process typed client"; every-plugin runtime `createClient`). No socket, no HTTP hop, no network path exists between `orders` and `inventory`. **The fifth flavor — loopback credentials for machine calls — is not needed.**

**But mounts are the opposite of private.** The host mounts **every composed plugin's router publicly** at `/api/rpc/{pluginKey}` (plus OpenAPI at `/api/*` and MCP at `/api/mcp`), behind body-limit, timeout, and a session middleware that resolves the caller into the oRPC context. There is no per-plugin "private" flag at the mount level. **The procedure is the gate**: every write procedure must enforce the matrix above from the session context, and every public read must be deliberate.

Three working rules fall out of this:

1. **Machine calls declare themselves.** Internal calls pass an explicit machine context (`actor: machine`) via the in-process client's context parameter. On the HTTP path, context is constructed by the host from the session — public callers cannot forge a context key. So machine-only procedures (e.g. `inventory.reserve`) gate on a marker the internet cannot set, and logs can distinguish internal invocation from anonymous traffic.
2. **Public reads are enumerated, not assumed.** `list`, `get`, and the SSE topics are the deliberate public surface of `inventory`; everything else in the union is guarded. An unguarded write is a bug, not a configuration gap.
3. **Upstream hardening worth requesting (optional, not MVP):** a per-plugin *expose allowlist* in runtime config — declare which procedures are public so an accidentally unguarded write fails closed at the mount. Related hardening check: confirm the host's `buildPluginContext` does not forward client-controlled fields (headers/body) into context keys plugins treat as trusted.

## Revocation and recovery

- **Agent key leaks:** remove from the registry (owner-signed config write) — effective on the next request; bump the config generation to kill any minted sessions. 
- **Owner key leaks:** NEAR-native key rotation on the account. Treasury-governed stores were never exposed at the app layer — this is the argument for upgrading to multisig early (MVP story S8).
- **Lost dashboard session:** expiry plus generation bump; there is nothing else to revoke, because the server holds nothing.
- **Blast radius, once more:** state tampering on one store, correctable from signed history; never funds, never publishes, never other stores.

## What this deliberately does not cover

- Money-movement authorization — that's buyer wallets + Intents spending limits + treasury multisig, by construction.
- Buyer identity and reputation — no buyer accounts exist; reputation is §8-plugin territory.
- Fiat buyer-cancel verification — processor-side, with the fiat adapter (post-MVP).
- Threshold-governed in-app proposals — post-MVP; the members-as-agents bridge covers team stores for now.

## Open questions

1. ~~Composition-private mounts~~ **Resolved** — see "Composition-privacy" above: `pluginsClient` is in-process (private by construction); public procedure-level authz is mandatory because all routers mount publicly.
2. Key-rotation propagation: how quickly does "the principal's current NEAR key" reflect a rotation (RPC caching)? A short verification-cache TTL is the assumed answer; confirm behavior.
3. Hosting-level rate limits for anonymous checkout: whose knob — the runtime's or the composition's typed plugin config? Assume composition config, verify the runtime enforces it before open listing.
4. Paid-tier multi-writer persistence (if it ever exists) moves the nonce cache out of single-writer PGlite; note for later, not MVP.
5. Hardening check on the host: confirm `buildPluginContext` forwards only session-derived fields into the oRPC context (no client-controlled header/body fields under trusted keys). One afternoon of reading + a test.
