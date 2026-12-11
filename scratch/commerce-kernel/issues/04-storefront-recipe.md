# 04: storefront starter composition

Status: needs triage. Depends on 01 through 03.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §3, §4, §5, §6, §8, and §12.

A storefront is a composition: the kernel plugins (`inventory`, `orders`, and a `payment` adapter), declared item schemas from the types registry, federated frontend modules (merged routes, federated components, and schema-typed theme/content state), and an owning NEAR account or NEAR Business (`business.near.com`) multisig Treasury Contract.

## Mechanism decision (belongs to this project)

- **Default: a starter composition in this repo** that others spawn via `bos init` extending the everything.market composition. No framework changes are needed and commerce vocabulary stays out of everything-dev.
- Alternative: a framework capability recipe (`capability add storefront` in everything-dev), only if we decide commerce recipes belong in the framework. Default says no.

## What a spawned storefront ships

- Search-first item type workflow: setup guides merchants and coding agents to run `bos types search` and compose canonical types from `everything.market/*` (falling back to concrete roots `physical@1` / `digital@1` for one-off items) so generated inventory unions stay type-safe and aligned with the directory.
- Plugin-dedicated UIs and route merging: each kernel plugin exposes dedicated UI routes (catalog, item detail, cart, checkout, order status) that merge into one unified storefront with statically typed `to` paths via composed widening.
- Federated components and full UI freedom: plugins export reusable federated components (product cards, condition badges, buy buttons, cart drawer). Default plugin UIs support schema-typed theme and content edits without a bundle rebuild, while teams wanting a bespoke storefront can author and publish custom remote UI modules and swap them into the composition with full frontend freedom verified by `bos typecheck`.
- Free default seller mode and multi-inventory storefront support: casual sellers can upload items into a free default store and optionally attach a `RoyaltyPolicy` so specialized SEO/marketing storefronts built over the Inventory of Everything can market and sell their items and earn programmable referral splits at checkout.
- Multisig ownership and typed configuration output: prints the exact typed configuration required from the merchant (payment credentials, default currency, store identity, and optional NEAR Business `business.near.com` multisig Treasury Contract for role-based publish approvals and confidential treasury receipts).

## Acceptance

- [ ] Spawn a default store, compose a canonical type (e.g. `everything.market/used-guitar@1`), set a `RoyaltyPolicy`, list an item, take a test payment through the composed adapter, and confirm the orders machine reaches `paid`
- [ ] Swap a default plugin remote UI module for a custom published remote UI module (using federated components + merged routes) and verify `bos typecheck` catches contract mismatches
- [ ] A second composition (directory or curated multi-inventory storefront) indexes the item into its typed union, degrades an uncomposed type cleanly to `CoreOnlyItem`, and attributes a sale that settles seller + referrer splits directly
- [ ] Landing page and theme edits validate against the theme schema as data edits (proposable without a bundle rebuild, compatible with multisig approval)
- [ ] Spawning is idempotent and re-runnable
- [ ] `bos typecheck` green with zero `unknown` or `any` in generated contracts
