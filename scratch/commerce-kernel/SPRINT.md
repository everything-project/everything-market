# commerce kernel scratch issues

Everything commerce lives in this project rather than in everything-dev. Spec: [WHITEPAPER.md](../../WHITEPAPER.md).

Framework dependencies tracked in `everything-project/everything-dev`:
- `#1498` (typed clients to another composition's deployed contracts)
- `#1501` (discovery query by composed capability)
- `#1232` (wildcard certs for `*.everything.market`)
- First-class schema artifacts in the registry + `bos` build-time codegen into discriminated unions (`bos types search`, registry-enforced additive-only major-version compatibility, derived JSON Schema output)
- Registry of Marketplaces discovery metadata (directories and multi-inventory storefronts publishing indexed schemas and curation policy)

| Issue | What | Ready for |
|---|---|---|
| [01-inventory-contract](./issues/01-inventory-contract.md) | inventory contract v0 over composed first-class schema artifacts (zero `unknown`, shared traits, typed `RoyaltyPolicy`, typed `CoreOnlyItem` directory fallback) | agent (after schema artifacts + codegen land in everything-dev) |
| [02-orders-machine](./issues/02-orders-machine.md) | orders state machine on the house machine pattern (with referrer attribution and deterministic `PaymentSplit[]` calculation) | agent |
| [03-payment-contract](./issues/03-payment-contract.md) | payment contract v0 (fully typed, programmable `splits`, no `authority?: unknown`) + Intents reference adapter | triage (refund semantics, second adapter) |
| [04-storefront-recipe](./issues/04-storefront-recipe.md) | storefront starter composition with federated UIs (route merging, federated components, swappable remote modules), canonical types, and multisig ownership | triage (depends on 01 through 03) |

## Decision log

- **First-class schema artifacts (settled, Candidate b).** Item types and shared traits publish to the everything.dev registry as pure, data-only, immutable schema documents, separate from runtime plugins and UI. `bos` compiles composed types into generated TypeScript discriminated unions and Effect Schema runtime validators at build time, while emitting JSON Schema as a derived read-only artifact for polyglot aggregators and MCP tools.
- **Zero `unknown` across the commerce kernel.** No `attributes: Record<string, unknown>`, no runtime `describeType` RPC, no `generic` catch-all type, and no `authority?: unknown` slot on `payment.initiate`. Concrete roots (`everything.market/physical@1`, `everything.market/digital@1`) carry closed empty extensions for one-off items. Directories decode uncomposed types into strictly typed `CoreOnlyItem` records (stripping uncomposed extension payloads) instead of exposing raw attribute bags.
- **Type convergence mechanics.** Two-tier namespaces (`everything.market/*` canonical catalog natively faceted by the main directory, plus `<account>/*` permissionless community namespaces with adoption-driven promotion and `supersededBy` pointers), shared composable traits (`SecondHand`, `Branded`, `Shippable`, `ApparelSizing`), registry-enforced additive-only evolution within major versions (`<namespace>/<name>@<major>`), and search-first agent tooling (`bos types search`).
- **Inventory of Everything, Registry of Marketplaces, and royalties.** Public typed inventories across stores form an open supply layer. Sellers can launch a free default store and set an optional typed `RoyaltyPolicy` (`referrerBps`, optional `creatorRoyalties`, optional `allowedReferrers`), while specialized SEO/marketing storefronts and vertical marketplaces build over those same inventories, list in the Registry of Marketplaces, and earn programmable splits at checkout.
- **Federated frontend customizability.** Plugins ship dedicated UIs with typed route merging and export federated components. Default UIs support schema-typed theming, while custom storefronts can publish and swap any remote UI module with full standard frontend freedom verified by `bos typecheck`.
- **Multisig business ownership (`business.near.com`).** Solo sellers can start with a single NEAR account; teams, brands, and community stores own storefronts via self-custodial multisig Treasury Contracts aligned with NEAR Business (`business.near.com`), unifying role-based publish approvals with confidential multichain treasury management.
- **No `kind` enum.** Fulfillment and shipping behavior keys on statically typed `root` (`"physical" | "digital"`) and composed traits at compile time.
- **No mandatory platform take rate, escrow deferred.** Checkout stays store-local, voluntary royalties settle directly on the payment rail, and escrow (if ever needed) ships as a store-deployed plugin so the platform never holds buyer funds.
