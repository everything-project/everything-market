# 01 — inventory contract v0

Status: ready for an agent, after the types registry + resolution index exist in everything-dev (framework plumbing: plugin-declared `dataTypes` + a types resolution index).
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.1 and §5.

## Contract v0 (public reads under the `public` mount)

```ts
list({ typeId?, root?, status?, updatedSince?, cursor?, limit? })
  → { items: Item[], nextCursor: string | null }
get(id) → Item
describeType(typeId) → { id, version, hash, root, schema }   // resolved from the types registry

// Item
{ id, type: { id, hash }, title, description?, price: { amount, currency },
  status: "available" | "reserved" | "sold" | "draft",
  media: string[], location?, attributes: Record<string, unknown>,
  updatedAt }
```

## Rules

- `type` is required and pinned to a **hash** — a schema republish never rewrites what an item means.
- **Roots** (`physical`, `digital`) and a **`generic` catch-all** (no required attributes) are published in this project; subtypes (`used-guitar`, `sneaker`, …) are distributed freely by anyone. There is no `kind` enum — behavior keys on type ancestry.
- `attributes` are validated against the referenced schema at listing time; the schema is resolved by hash through the types index.
- `updatedSince` cursor from day one — incremental indexing is a v0 requirement.
- Writes are authenticated (merchant, their agent, or an applied proposal). Reads are public.
- Status transitions are driven by the `orders` plugin through `pluginsClient` (composition-local, typed); inventory exposes the transition, orders owns the policy.

## Non-goals

Cross-store search (the aggregator's job), payment (separate contract), reservations policy (orders owns it).

## Acceptance

- [ ] `list`/`get` public and unauthenticated; writes authenticated; `updatedSince` cursor proven by test
- [ ] Write-time conformance against the referenced type schema; root ancestry resolved and recorded
- [ ] `describeType` returns the resolved schema for agents and aggregators
- [ ] `bos typecheck` + plugin suite green
