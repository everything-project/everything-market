# 04 — the storefront starter composition

Status: needs triage. Depends on 01–03.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4 and §12.

A storefront is a composition: the kernel plugins (inventory, orders, a payment adapter) plus a content/theme surface that is **data**, plus catalog listing and item pages, plus cart + checkout wired to `orders`.

## Mechanism decision (belongs to this project)

- **Default: a starter composition in this repo** that others spawn — `bos init` extending the everything.market composition. No framework change; commerce vocabulary stays out of the framework.
- Alternative: a framework capability recipe (`capability add storefront` in everything-dev) — only if we decide commerce recipes belong in the framework. Default says no.

## What a spawned storefront ships

- Catalog listing + item pages (public routes; typed `to` paths via the composed widening).
- **Content/theme-as-data** — the landing page and theme are content state, not components, so merchant edits (or community proposals) are data edits, not bundle rebuilds.
- Cart + checkout wired to `orders` (initiate reserves; settle sells).
- Required config printed for the merchant (payment credentials, currency, store identity).

## Acceptance

- [ ] Spawn → list an item → take a test payment through the composed adapter → the orders machine reaches `paid`
- [ ] A second composition's read-only client indexes the item (the federation loop closes end to end)
- [ ] Landing page edits are data edits (proposable without a bundle rebuild)
- [ ] Spawning is idempotent and re-runnable
