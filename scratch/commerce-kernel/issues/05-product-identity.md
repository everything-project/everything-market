# 05: product identity (`ProductIdentity`, keys, claims)

Status: ready for an agent once first-class schema artifacts land in everything-dev. Embeds the trait into item schemas from [01](./01-inventory-contract.md); the split merge rides on [02](./02-orders-machine.md).
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §6 ("The same item across stores: product identity"), §4.2, roadmap item 4.

## Artifacts and types

```ts
// Registry artifact class: product descriptor — content-addressed, data-only,
// published like schema artifacts (same publish flow, same two-tier namespaces).
type ProductDescriptor = {
  typeId: string // descriptor is validated against this schema artifact at publish time
  brand: string // brand-namespace ref when claimed, else normalized brand string
  model: string
  variant: object // closed subset of typeId's declared fields; unknown fields rejected at publish
}

type ProductKey = string // "pkey:<sha256 of canonical descriptor bytes>"; GTIN-derived when a GTIN exists

// Shared composable trait embedded by item schemas (SecondHand, Branded, Shippable, ...)
type ProductIdentity = {
  productKey?: ProductKey // optional until bound; keyless items sell and index normally
  gtin?: string // GTIN-8/12/13/14 (UPC/EAN/ISBN); checksum-validated, deterministic key derivation
}

// Claim protocol: permissionless submission, store-local approval
type ProductKeyClaim = {
  itemId: string // global item ID (store account + local ID)
  productKey: ProductKey
  gtin?: string
  evidence: string[] // content hashes: photos, receipts, listing text
  submittedBy: string // NEAR account of a buyer agent, aggregator, or the brand
  note?: string
}

// Merge metadata: readers resolve redirect chains; no item rewrites required
type KeyRedirect = { fromKey: ProductKey; supersededBy: ProductKey }
```

## Rules

- **Descriptors are closed and registry-checked.** Publish-time validation requires `typeId` to reference a composed schema artifact and rejects any `variant` field the referenced schema does not declare. `productKey` is the content hash of canonical descriptor bytes: two agents that agree on the facts mint the same key with no coordination, and early disagreement yields two keys that a redirect later reconciles. Identity has to converge, not be right on first write.
- **GTINs are the fast path.** When `gtin` is present, the key derives from it deterministically — no matching step. The listing agent photographs the label at listing time and the trait fills itself.
- **`bos products search` before mint.** Descriptors rank by active store bindings and directory faceting; minting runs the same similarity warning as schema publishing. Binding an existing key is a one-line edit; community keys publish under `<account>/*` with adoption-driven promotion into `everything.market/*`.
- **Claims are permissionless, approval is local.** Anyone submits a `ProductKeyClaim` to the store's claim endpoint with evidence hashes. The store approves through its existing auth path (merchant, agent, or multisig Treasury Contract proposal); approval is a typed inventory write that sets `productIdentity.productKey`. No central service decides what an item "really is."
- **Brand royalties merge at orders.** Canonical brand descriptors may carry a `RoyaltyPolicy`. Binding a brand's canonical key is an explicit composition choice that opts the store into that split, checked by `bos typecheck`; `orders` merges key splits with the item's `RoyaltyPolicy` and validates totals ([02](./02-orders-machine.md) owns the computation).
- **Fuzziness stays out of the contract.** Embedding grouping is directory-side display only. The contract returns exact key equality or a redirect-resolved key — never a similarity score.
- **Identity enriches, never blocks.** Items without the trait sell, sync, and index on their typed fields. Directories facet and compare only what carries keys.

## Non-goals

Cross-store clustering of keyless listings (display-only, the aggregator's job), trademark adjudication and brand-namespace verification mechanics (open decision, see SPRINT decision log), payment execution, and any platform-side matcher service.

## Acceptance

- [ ] Descriptor publish validates `typeId` and closed `variant` fields against the referenced schema artifact; unknown fields are rejected
- [ ] Two accounts minting identical descriptor bytes get identical keys, proven by test
- [ ] GTIN checksum validation and deterministic GTIN-derived keys, proven by test
- [ ] `bos products search` ranks canonical and community descriptors by bindings; near-duplicate mint triggers the similarity warning
- [ ] Claim submit → store approval → typed item write sets `productIdentity.productKey`; rejections are recorded
- [ ] `supersededBy` chains resolve; key equality through a redirect compares equal for reader agents
- [ ] `orders` merges descriptor royalty splits with item `RoyaltyPolicy` and rejects totals above 10000 bps
- [ ] Keyless items pass the full sync/facet/deep-link path unchanged
- [ ] `bos typecheck` + plugin suite green
