# Data: conventions and structures

Contracts live in the [issues](./); this doc fixes the cross-cutting conventions they all share and specifies what no issue has specified yet. No shared database anywhere: each store's plugins own their own persistence, the directory owns its own index.

## Identity and cursor conventions

| Concept | Shape | Notes |
|---|---|---|
| Local item ID | `itemId: string` (uuid v7) | Unique inside a store; time-ordered |
| Global item ID | `${storeAccount}/${itemId}` | What directories, deep links, and claims reference ([WHITEPAPER](../../WHITEPAPER.md) §6) |
| Type ID | `<namespace>/<name>@<major>` | e.g. `everything.market/used-guitar@1` |
| Type hash | `sha256:<hex>` | Exact schema artifact content hash, carried on items for provenance |
| Product key | `pkey:sha256:<hex>` | Content hash of canonical descriptor bytes (issue 05) |
| Sync cursor | `rev: number` | **Monotonic per-store revision**, incremented on every item write. `updatedSince` filters `rev > cursor`; far simpler and race-free than timestamp comparisons |
| Event ID | uuid v4 | Idempotency key for orders dispatch; duplicate = no-op success |
| Money | `{ amountMinor: number, currency: string }` | ISO 4217 or canonical token code; MVP ships USDC |

**Canonical JSON rule.** Anything content-hashed (schema artifacts, product descriptors, published compositions) serializes as canonical JSON: sorted keys, no whitespace, UTF-8, array order significant. Without this, two agents computing the "same" hash disagree. It's a one-page utility and a conformance test — write it once, use it everywhere.

## Store-side persistence (per plugin, PGlite)

Plugins don't share tables. `orders` reaches `inventory` and `payment` only through typed `pluginsClient` calls (issue 02).

```sql
-- inventory plugin
items(
  id text primary key,             -- itemId (uuid v7)
  rev bigint not null unique,      -- monotonic; powers updatedSince
  type_id text not null,           -- canonical major-version ID
  type_hash text not null,
  root text not null,              -- 'physical' | 'digital'
  title text not null,
  description text,
  price_minor bigint not null,
  currency text not null,
  status text not null,            -- available | reserved | sold | draft
  media jsonb not null,            -- string[] URLs
  location jsonb,                  -- typed Location | null
  royalties jsonb,                 -- RoyaltyPolicy | null
  product_identity jsonb,          -- ProductIdentity | null (issue 05)
  updated_at timestamptz not null
)

-- orders plugin (house machine)
order_events(
  event_id text primary key,       -- idempotency: duplicate insert = no-op success
  order_id text not null,
  seq int not null,                -- per-order monotonic; state version = max(seq)
  type text not null,              -- Schema-tagged event name
  payload jsonb not null,
  actor text not null,             -- buyer | seller | agent | machine
  at timestamptz not null
)
order_state(
  order_id text primary key,
  state text not null,             -- projected; persisted in the same tx as the event append
  version int not null             -- == max(seq); optimistic-concurrency guard
)

-- payment plugin
intents(
  intent_id text primary key,
  order_id text not null,
  state text not null,             -- PaymentStatus union (issue 03)
  amount_minor bigint not null,
  captured_minor bigint not null default 0,
  splits jsonb,                    -- PaymentSplit[] | null
  expires_at timestamptz,          -- authorization expiry (null under charge semantics)
  rail_ref jsonb                   -- rail-specific refs, typed per adapter
)
```

Rules: every write appends/updates through the plugin's typed procedures — no raw SQL paths from UI code; `items.rev` and `order_events.seq` are the only ordering primitives anyone may depend on.

## Registry artifacts (content-addressed, data-only)

Published to the everything.dev registry like schema artifacts ([WHITEPAPER](../../WHITEPAPER.md) §5):

```jsonc
{
  "id": "everything.market/used-guitar",        // namespace/name, no version in the doc itself
  "major": 1,
  "hash": "sha256:…",                           // canonical JSON hash of this document
  "kind": "schema",                             // schema | trait | descriptor (05)
  "schema": { /* Effect Schema document, JSON-encodable, closed */ },
  "traits": ["everything.market/SecondHand"],   // embedded fragments, pinned by hash
  "supersededBy": null                          // redirect pointer on merges/retirements
}
```

A composition pins exact hashes; the registry's additive-only check (no removals/renames/narrowed enums inside a major) is a mechanical publish-time gate. Derived JSON Schema is emitted for non-TS readers — read-only, never authoritative.

## Directory index (the aggregator's own DB)

```sql
stores(
  account text primary key,        -- NEAR account / Treasury Contract
  endpoint text not null,          -- public inventory URL
  type_ids jsonb not null,         -- observed composed types
  last_rev bigint not null default 0,
  degraded_until timestamptz,      -- set on timeout/invalid payload for one cycle
  allowlisted boolean not null
)
items_index(
  global_id text primary key,      -- account/itemId
  store_account text not null references stores,
  type_id text not null,
  root text not null,
  title text not null,             -- from typed core; full-text indexed
  price_minor bigint not null,
  currency text not null,
  status text not null,            -- availability honesty: cached + freshness age shown
  facet_condition text,            -- from SecondHand trait when composed, else null
  product_key text,                -- when present; equality groups listings (05)
  deep_link text not null,
  updated_at timestamptz not null
)
```

Uncomposed types index on core fields only (that *is* the `CoreOnlyItem` fallback — degradation is at decode time, so the index doesn't need per-type tables). Facet tables derive from `type_id` + known traits at sync time. Availability is cache-with-TTL; **double-sell prevention lives at the store**, and checkout re-validates against the source of truth.

## SSE envelope (shared by store surfaces)

One envelope everywhere ([FLOWS](./FLOWS.md) defines topics and auth):

```jsonc
{ "topic": "order:8f3a…", "seq": 4, "at": "…", "type": "order.paid", "data": { } }
```

`seq` is per-topic monotonic and drives `Last-Event-ID` resume. Typed on the store's contract like everything else — no ad-hoc JSON.

## Open questions (need runtime answers)

- **Asset storage for item photos**: everything.dev hosting bucket? IPFS pinning? Determines `media` URL stability guarantees and directory thumbnail policy.
- **Runtime SSE surface**: does the event surface (#928) expose SSE fan-out natively, or does the storefront ship a thin per-store broadcaster? [FLOWS](./FLOWS.md) assumes a per-store broadcaster is acceptable.
- **PGlite operational envelope**: backup/restore, size limits per store, migration story when a schema artifact adds optional fields (should be zero-migration; confirm).
- **Write auth model**: resolved — see [AUTH](./AUTH.md). Signed request envelopes for agents/owner, minted capability sessions for the human dashboard, status tokens on order links, wallet-signed buyer cancels. The composition never holds keys; machine calls trust composition-private mounts (runtime confirmation still open, tracked there).
