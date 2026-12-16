# 01: inventory contract v0

Status: ready for an agent once first-class schema artifacts and build-time union codegen land in everything-dev.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.1, §5, and §6.

## Contract v0 (public reads under the `public` mount)

```ts
type RootKind = "physical" | "digital"
type ItemStatus = "available" | "reserved" | "sold" | "draft"

type Money = {
  amountMinor: number
  currency: string // ISO 4217 or canonical token code, validated by schema
}

type Location = {
  country: string
  region?: string
  city?: string
}

type CreatorRoyalty = {
  recipient: string // NEAR account or multisig Treasury Contract
  bps: number // validated integer 1..10000
}

type RoyaltyPolicy = {
  referrerBps: number // basis points offered to a referring storefront (0..10000)
  creatorRoyalties?: CreatorRoyalty[] // sum of referrerBps + creator bps validated <= 10000
  allowedReferrers?: string[] // optional allowlist of referring storefront accounts
}

type CoreItem = {
  id: string
  typeId: string // canonical major-version ID, e.g. "everything.market/used-guitar@1"
  typeHash: string // exact schema content hash recorded for publish provenance
  root: RootKind
  title: string
  description?: string
  price: Money
  status: ItemStatus
  media: string[]
  location?: Location
  royalties?: RoyaltyPolicy
  updatedAt: string
}

// Storefront side: generated at build time from the composition's declared schema artifacts.
// Example for a guitar store composing physical@1 + used-guitar@1:
type StoreItem =
  | (CoreItem & { typeId: "everything.market/physical@1"; root: "physical" })
  | (CoreItem & { typeId: "everything.market/used-guitar@1"; root: "physical"; data: UsedGuitarData })

// Directory / multi-inventory storefront side: decodes known composed types into typed union
// members and strips uncomposed payloads into CoreOnlyItem (never Record<string, unknown>).
type CoreOnlyItem = CoreItem & { _tag: "coreOnly" }
type DirectoryItem<TComposed extends CoreItem> =
  | (TComposed & { _tag: "known" })
  | CoreOnlyItem

// Public read procedures (StoreItem is generated per storefront composition)
list({ typeId?, root?, status?, updatedSince?, cursor?, limit? })
  -> { items: StoreItem[]; nextCursor: string | null }
get(id: string) -> StoreItem
```

## Rules

- **No `Record<string, unknown>`, no `describeType` RPC, no `generic` catch-all.** Storefronts declare the item types they sell in their composition manifest (`bos types search` first). `bos` compiles those first-class schema artifacts into generated TypeScript discriminated unions and Effect Schema validators at build time.
- **Concrete roots and shared traits.** `everything.market/physical@1` and `everything.market/digital@1` are concrete root schemas with closed empty extensions for one-off items. Cross-category traits (`SecondHand`, `Branded`, `Shippable`, `ApparelSizing`) are published as reusable typed schema fragments so condition, branding, and shipping fields stay consistent across categories.
- **Additive-only evolution inside major versions.** Types converge on `<namespace>/<name>@<major>`. The registry rejects breaking changes inside the same major version (only optional additive fields are allowed; removals, renames, or narrowed enums require a new major version). `typeHash` stays on items for auditability without splitting compatible `@1.x` versions.
- **Two-tier namespaces and promotion.** Canonical types live under `everything.market/*` and are faceted natively by the main directory. Community types publish freely under `<account>/*` and can be promoted into `everything.market/*` with a `supersededBy` deprecation pointer.
- **Typed royalties on the Inventory of Everything.** Sellers can optionally declare a `RoyaltyPolicy` on items (or store defaults projected onto items) so third-party storefronts and marketplaces can discover referral terms programmatically. Effect Schema validates basis-point ranges and ensures total splits stay within bounds.
- **Typed reader fallback.** A directory or multi-inventory storefront client validates incoming items against its composed types and yields `{ _tag: "known", ... }` for matches or `{ _tag: "coreOnly", ... }` (dropping uncomposed fields) for unknown types while logging demand for `typeId`. Malformed payloads that fail their declared schema are rejected as typed parse errors.
- **`updatedSince` cursor from day one.** Incremental indexing is a v0 requirement.
- **Auth boundary and state transitions.** Reads are public and unauthenticated. Writes require store authentication (merchant account, multisig Treasury Contract approval via `business.near.com`, authorized agent, or applied proposal) — mechanism in [AUTH](../AUTH.md): signed request envelopes, capability sessions for the human dashboard, wallet-signed buyer cancels; the composition never holds keys. Status transitions are driven by the `orders` plugin through `pluginsClient` (composition-local, typed); inventory exposes the transition while orders owns the policy.

## Non-goals

Cross-store search (the aggregator's job), payment execution (separate contract), reservation policy (orders owns it), and runtime schema reflection (`describeType`).

## Acceptance

- [ ] `list` and `get` are public and unauthenticated; writes are authenticated; `updatedSince` cursor is proven by test
- [ ] Storefront `inventory` compiles to a closed discriminated union over its composed schema artifacts with zero `unknown` or `any`
- [ ] Write-time Effect Schema validation rejects malformed item payloads and invalid `RoyaltyPolicy` basis-point totals
- [ ] Directory client decodes composed types into narrowed union members and degrades uncomposed types into `CoreOnlyItem` without exposing raw extension fields
- [ ] Every write procedure enforces the [AUTH](../AUTH.md) matrix from session context; machine-only procedures gate on the in-process `actor: machine` context marker that HTTP callers cannot forge; public reads (`list`, `get`, SSE topics) are explicitly enumerated
- [ ] Additive minor-version compatibility (`@1.0` item decoded by `@1.1` consumer and vice versa) is proven by test
- [ ] `bos typecheck` + plugin suite green
