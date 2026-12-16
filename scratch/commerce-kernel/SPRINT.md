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
| [03-payment-contract](./issues/03-payment-contract.md) | payment contract v0 (fully typed, programmable `splits`, full authorize/capture lifecycle, no `authority?: unknown`) + Intents reference adapter | triage (partial capture/refund interaction, Intents lock-funds capability, second adapter) |
| [04-storefront-recipe](./issues/04-storefront-recipe.md) | storefront starter composition with federated UIs (route merging, federated components, swappable remote modules), canonical types, and multisig ownership | triage (depends on 01 through 03) |
| [05-product-identity](./issues/05-product-identity.md) | `ProductIdentity` trait, content-addressed product keys + descriptor artifacts, `ProductKeyClaim` protocol, `supersededBy` key redirects, brand royalty merge into `PaymentSplit[]` | agent (after schema artifacts + codegen land in everything-dev; composes with 01 and 02) |

## Build-out docs

| Doc | What |
|---|---|
| [MVP](./MVP.md) | Scope, assumptions, the six-item demo bar, user stories by actor, P1–P4 sequencing |
| [DATA](./DATA.md) | ID/cursor conventions (`rev`, canonical JSON hashing), per-plugin table shapes, registry artifact envelope, directory index, SSE envelope |
| [ARCHITECTURE](./ARCHITECTURE.md) | Composition manifest shape, plugin anatomy, route map, one-direction dependency rule, everything-dev dependency list |
| [AUTH](./AUTH.md) | Principal model, credential flavors (signed requests, capability sessions, status tokens, wallet signatures), authorization matrix, revocation; server verifies, never signs |
| [FLOWS](./FLOWS.md) | Sequence diagrams: purchase, escalation, refund, listing, directory sync; SSE topics/auth/resume |
| [DEPLOY](./DEPLOY.md) | `init -> compose -> typecheck -> publish` pipeline, ownership paths, upgrade/rollback, the 30-minute budget |

## Decision log

- **First-class schema artifacts (settled, Candidate b).** Item types and shared traits publish to the everything.dev registry as pure, data-only, immutable schema documents, separate from runtime plugins and UI. `bos` compiles composed types into generated TypeScript discriminated unions and Effect Schema runtime validators at build time, while emitting JSON Schema as a derived read-only artifact for polyglot aggregators and MCP tools.
- **Zero `unknown` across the commerce kernel.** No `attributes: Record<string, unknown>`, no runtime `describeType` RPC, no `generic` catch-all type, and no `authority?: unknown` slot on `payment.initiate`. Concrete roots (`everything.market/physical@1`, `everything.market/digital@1`) carry closed empty extensions for one-off items. Directories decode uncomposed types into strictly typed `CoreOnlyItem` records (stripping uncomposed extension payloads) instead of exposing raw attribute bags.
- **Type convergence mechanics.** Two-tier namespaces (`everything.market/*` canonical catalog natively faceted by the main directory, plus `<account>/*` permissionless community namespaces with adoption-driven promotion and `supersededBy` pointers), shared composable traits (`SecondHand`, `Branded`, `Shippable`, `ApparelSizing`), registry-enforced additive-only evolution within major versions (`<namespace>/<name>@<major>`), and search-first agent tooling (`bos types search`).
- **Inventory of Everything, Registry of Marketplaces, and royalties.** Public typed inventories across stores form an open supply layer. Sellers can launch a free default store and set an optional typed `RoyaltyPolicy` (`referrerBps`, optional `creatorRoyalties`, optional `allowedReferrers`), while specialized SEO/marketing storefronts and vertical marketplaces build over those same inventories, list in the Registry of Marketplaces, and earn programmable splits at checkout.
- **Federated frontend customizability.** Plugins ship dedicated UIs with typed route merging and export federated components. Default UIs support schema-typed theming, while custom storefronts can publish and swap any remote UI module with full standard frontend freedom verified by `bos typecheck`.
- **Multisig business ownership (`business.near.com`).** Solo sellers can start with a single NEAR account; teams, brands, and community stores own storefronts via self-custodial multisig Treasury Contracts aligned with NEAR Business (`business.near.com`), unifying role-based publish approvals with confidential multichain treasury management.
- **No `kind` enum.** Fulfillment and shipping behavior keys on statically typed `root` (`"physical" | "digital"`) and composed traits at compile time.
- **No mandatory platform take rate, escrow deferred.** Checkout stays store-local, voluntary royalties settle directly on the payment rail, and escrow (if ever needed) ships as a store-deployed plugin so the platform never holds buyer funds.
- **UCP alignment (settled).** Agent-facing shapes follow the Universal Commerce Protocol's published semantics — capability profiles at well-known paths, payment-handler negotiation, `requires_escalation`/`continue_url` handoff, buyer-confirmable transitions (`consequentialHint` counterpart) — entering kernel contracts additively as typed variants instead of bespoke vocabulary. External validation: Shopify converged on composition, negotiation, and permissionless namespacing for the same interface.
- **Payment lifecycle (settled).** The payment contract models the full authorize/capture lifecycle (`authorized -> paid` with partial captures, `void`/expiry reclaim, refunds), with per-method `supportsAuthCapture` capability declaration. Rails without lock-funds primitives run charge semantics; the authorize/capture window on such rails is the store-deployed escrow plugin's job, never the platform's. (Prior art: Shopify/Coinbase's 6-operation Commerce Payments Protocol.)
- **Agent surface via codegen (settled).** WebMCP tool manifests and UCP capability profiles are emitted by the same build step as typed oRPC clients, derived from kernel contracts. Tools are full-state and idempotent (event-log semantics — Shopify found tool shape beats description for agent reliability). One implementation serves every storefront; there is no per-store integration layer.
- **Evaluation harness (settled).** Kernel issues ship fixture stores and journey-based agent evals in CI (expected tool calls against expected contract states) — the lightweight counterpart of Shopify's judge-calibrated stack. Listing-label accuracy, descriptor convergence, and directory ranking quality remain unmeasured until plugins exist to measure them; WHITEPAPER §14 says so plainly.
- **Product identity: descriptor artifact home (open, two candidates).** Product keys are content hashes of closed descriptor documents. Candidate a (whitepaper text, issue 05): descriptors publish to the same registry as item schemas as a new artifact class, so `bos products search` sits beside `bos types search` and namespaces/promotion mechanics are shared. Candidate b: a parallel product registry so descriptor promotion never contends with type promotion. Lean (a) until descriptor volume forces a split.
- **Product identity: brand key royalty enforcement (open, two candidates).** Candidate a (whitepaper text, issue 05): binding a brand's canonical key is an explicit composition-time opt-in to the brand's `RoyaltyPolicy` split, checked by `bos typecheck` and executed by the payment adapter. Candidate b: canonical brand keys carry mandatory splits the adapter always executes — stronger for brands, but adds store friction and may suppress binding (and invites a "canonical vs. free" key fork). Lean (a); revisit if brand adoption stalls.
- **Product identity: brand namespace proof (open, two candidates).** Candidate a (whitepaper text): NEAR account proof claims `<brand>/*`; impersonation and trademark disputes are handled by directory curation and takedown. Candidate b: registry-level verification (traditional trademark check at claim time) — stronger protection, but reintroduces an approval queue and platform posture the architecture avoids. Lean (a) at launch with directories as the enforcement layer.
