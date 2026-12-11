# The Federated Market

**A commerce architecture for everything.market**

Draft — December 11, 2026

---

## Abstract

Marketplaces today concentrate power: the platform owns the catalog, the checkout, the customer relationship, and the rules — and takes a cut for the privilege. Sellers rent their own storefronts from the company that competes with them, and leaving means losing everything.

This paper proposes the opposite arrangement for everything.market. Sellers run autonomous storefronts as *compositions* on the everything.dev runtime — deployable in minutes by an agent, upgradable by the platform, exportable as plain code. A directory at everything.market indexes their items through a shared, typed inventory contract and deep-links out; buyers transact directly with sellers; and the platform's entire role reduces to three things it is uniquely positioned to do: **define the contracts, host the stores, operate the index.**

No shared catalog. No seller onboarding. No platform payouts. No mandatory escrow. The market becomes liquid not because one company built it, but because every storefront speaks the same three small contracts — inventory, orders, payment — and anyone, human or agent, can read them.

---

## 1. The problem

Multi-vendor marketplaces fail in a predictable way. Before the first transaction, the operator must build seller onboarding, catalog management, checkout, payouts, escrow, dispute resolution, and moderation — because the platform has inserted itself as the party to every sale, it must be responsible for every sale. The result is a years-long build before liquidity, and a permanent regulatory and operational weight (money transmission, merchant vetting, content liability) that grows with success.

Sellers feel the other side of the same wall. Closed storefront platforms charge rent on the merchant's own customers, own the merchant's data, decide which features exist, and can change the rules or the price at any time. Developers who want out roll their own stack — Stripe plus a framework plus hosting plus uptime — and re-learn why the platform existed.

What neither model offers: **a store the seller truly owns, that agents can operate, that appears in a shared market the moment it lists, and whose platform cannot hold it hostage.** That is the product proposed here.

## 2. The idea: stores are compositions; the market is a reader

On the everything.dev runtime, an application is a *composition* — a small authored document that names published units (plugins) and how they mount. A storefront is one composition. The market directory is another. They differ only in what they read and render:

- A **storefront** composes the commerce kernel — inventory, orders, a payment adapter — plus its own theme and content. It serves buyers at its own domain (`yourstore.everything.market`, or the seller's own). It is the merchant of record. It owns its inventory, its orders, its checkout, and its customer data.
- **The directory** composes an aggregator that reads storefronts. It indexes items through each store's public, typed inventory contract, and renders them as listings that deep-link back to the store. It never transacts. It is a search engine over independent stores, not a party to any sale.

Adding a seller to the market is not "onboarding." It is *spawning a composition* — a loop measured in minutes, driven by an agent, with no platform approval step beyond the directory's curation policy. The marketplace arrives without being built; it is the aggregate of stores that already exist.

## 3. The runtime in one page

Four properties of the everything.dev runtime make the rest of this paper work. They exist today; nothing in this section is aspirational.

1. **Units, not apps.** A unit is a deployable module with an optional API (a typed oRPC contract) and an optional UI (a federated frontend). A storefront composes units by reference; the types of every composed unit are generated into the storefront at build time. Composition is type-checked, not stringly configured.
2. **Contracts are published artifacts.** A deployed unit ships its contract with types and a content hash. Anything on the internet can read the contract, and anything written against it is type-checked against the deployed reality.
3. **Provenance is structural.** Every publish is signed by the store's NEAR account and recorded: what was published, when, by whom, with which content hashes, in an append-only history. A seller's identity and track record are not a platform database row; they are a public chain-anchored trail.
4. **Discovery is an index, not a walled garden.** Published compositions are discoverable — which apps exist, which units they compose, with which contract versions. A directory finds its participants by asking the registry, not by contracting with them.

## 4. The commerce kernel

Three contracts and a storefront template. All three are small, versioned, and implemented by plugins; the template composes them and wires the orchestration. The contracts are deliberately boring — they describe states and transitions, not cleverness.

### 4.1 `inventory` — universal items

One contract serves anything sellable. Every item declares its **type** — a reference into the published types registry — and that is the only classification the contract carries: no category field, no kind enum. The market's first types are the roots (`physical`, `digital`) and a `generic` catch-all with no required attributes, so a casual seller can list without learning a taxonomy while a power seller conforms to `used-guitar`. What every item shares is a small normalized core — identity, title, price and currency, availability status, media, location, timestamps — plus attributes validated against its declared type and a public read interface with an incremental-sync cursor. Reads require no authentication: aggregation, agents, and search all work against public data, and writes (listing, editing, reserving, marking sold) are authenticated to the store.

### 4.2 `orders` — the store's own state machine

A checkout is a small, strict machine, and it deserves a strict implementation: a pure transition function over a tagged event log, serialized per order, with idempotent replay. The states are few — `pending → paid → fulfilling → fulfilled`, with `canceled` and `refunded` branches — and every transition is guarded, persisted, and auditable. The machine composes the other two contracts as orchestration: a payment intent reserves the item; settled payment moves the order to `paid` and the item to `sold`. The store's policies (cancellation windows, fulfillment SLAs) are configuration; the state model is contract.

### 4.3 `payment` — adapters, not a rail

The platform defines the shapes money moves through; plugins carry the money. A payment adapter implements one small interface — *what methods the store accepts, initiate a payment, poll its status, refund it* — and storefronts compose whichever adapters they want: NEAR Intents (crypto and agent wallets, self-custodied credentials), card processors for fiat, or anything else. A slot in `initiate` carries an opaque *authority* context — the slot where delegated-payment mandates ride as they standardize. Conformance is checked the same way everything here is: the storefront's checkout compiles against whatever adapter is composed, so swapping adapters is a configuration change verified by the type system, not a runtime gamble.

Refund and dispute states are part of the contract from the first version — the afterlife of a payment is where stores actually die. **Escrow is explicitly deferred**: if it ever exists, it is a store-deployed plugin, so the platform never sits in the middle of anyone's funds.

## 5. Universal inventory: one mechanism — the published types registry

The tension in any shared market is between expressiveness and indexability: sellers must describe goods their own way, buyers must compare like with like. The inventory contract resolves it with a single mechanism — **every item references a published type**, and published types are distributed schema documents in the types registry.

- **A type** is a content-addressed schema document (`{ id, version, hash, root, schema }`): the attributes its items must carry, their value types, and the **root** it descends from (`physical`, `digital`). Roots are the market's behavioral vocabulary — fulfillment and shipping key on ancestry — and are few, stable, and governed by the everything.market project. Subtypes (`used-guitar`, `sneaker`, `digital-download`) are distributed freely; anyone can publish one.
- **A generic catch-all** (physical root, no required attributes) keeps the promise that a casual seller can list without learning a taxonomy, while a power seller conforms to `used-guitar`.
- **Validation is local**: the store validates `attributes` against the referenced schema at listing time; aggregators fetch the same schema by hash to index facets.

The consequence is a market that gets more liquid as it grows, without a schema committee: items of an adopted type are deeply comparable across every seller (condition, size, specs — faceted search across the whole market), while unusual items remain visible immediately and become deeply indexed when someone publishes a type for them. Adoption is the governance.

The pattern is deliberately borrowed from what already works: JSON-LD's `@type` plus `additionalType` (a base shape with open refinement), Google's versioned product taxonomy (few, centrally-governed roots), Shopify's metafield definitions (seller-declared, schema-validated attributes), and ERC-721's open trait bags (aggregators index the traits they know). What is *not* borrowed is a closed `kind` enum in the contract: closed discriminators route behavior, and here behavior routes on ancestry — so the vocabulary lives entirely in the registry, and the commerce contracts carry none of it. The schema format is JSON Schema, so aggregators in any language — and agents of any harness — can read it without importing our world.

## 6. Indexing and listing: how the market becomes liquid

The directory's aggregator is a reader with six mechanics:

1. **Participants.** The registry's discovery index answers "which compositions compose the inventory contract?" — filtered, versioned, and paginated. v0 runs on a curated allowlist (the operator's own communities); open listing arrives with a report/takedown flow.
2. **Fetch.** The aggregator calls each storefront's public inventory reads — typed, fan-out, with an incremental cursor (`updatedSince`) so indexing a market is cheap after the first pass. One slow or broken store is dropped from that cycle and marked; it never fails the directory.
3. **Normalize and index depth.** Core fields are always indexed. For items whose type schema the aggregator knows, attributes become cross-seller facets. Unknown types render as listings but stay shallow until a type for them is adopted.
4. **Identity and provenance.** Every item's global identity is its storefront plus its local id — and behind that, a NEAR account with a signed publish history. Listings are attributable in a way no hosted marketplace can fake.
5. **Deep links, local checkout.** The directory never transacts. Clicking through lands on the store's own item page, where the store's own orders machine and payment adapter close the sale.
6. **Freshness honesty.** Availability is the store's word; the index caches with a time-to-live and shows its age. Double-sell prevention is the store's state machine, never the directory's problem.

**The liquidity bar**, stated as a demo: a buyer lands on everything.market, finds "used guitars under $500 across every store," filters by condition, clicks through to two different storefronts, and pays each directly — with no platform code involved in either transaction.

## 7. Agentic commerce

Agents are not a feature here; they are the default clients, on both sides.

- **Agents as buyers.** Every storefront's catalog is a typed contract exposed over a machine interface, its orders and payment flows are methods on that interface, and its payment adapters include agent-capable rails (wallets with owner-set spending limits). An agent can browse, compare across the whole market via the index, and purchase — with the human's authority carried in the payment call, not assumed.
- **Agents as merchants.** The same contracts let an agent spawn a storefront, list items, watch orders, and coordinate fulfillment. Community-run stores go further: new designs and prices arrive as *proposals* that the community approves in the app, and the store's own key publishes the result — governance and commerce on one rail.

Closed platforms must decide whether to admit agents; here the question is malformed. The surface is contracts, and contracts do not discriminate between clients.

## 8. Trust and provenance

Marketplace fraud is the industry's unsolved tax. A federated market cannot promise to eliminate it, and honesty about that is part of the design. What it can offer is a different trust substrate:

- **Sellers are accounts, not rows.** A storefront's identity is a NEAR account with a public, signed publish history — when it appeared, what it shipped, what it changed. Provenance is auditable without trusting the directory.
- **Curation is explicit and local.** The directory starts allowlisted and says so. Takedown and report flows precede open listing.
- **Reputation is a plugin.** Buyer reviews, seller scores, insurance — each is an independent module that reads the same public contracts, so reputation innovations compete instead of waiting for a platform roadmap.

## 9. Revenue

The architecture refuses the classic take rate: checkout is local, funds never route through the platform, so there is nothing to skim and no payment intermediary role to defend. Revenue arrives through the layers the platform genuinely provides:

1. **Hosting tiers** (recurring). The free tier lives on market subdomains; paid tiers add custom domains, higher limits, and priority builds. This is the existing hosting product with a storefront-shaped customer.
2. **Directory placement.** Featured and sponsored slots on everything.market. Clean — placement is advertising, not a cut — and the only monetization that touches the directory at all.
3. **Merchant agent enablement** (later). Premium tooling for agentic storefronts: listing agents, fulfillment coordination, agent-affiliate analytics.
4. **Paid plugin distribution** (much later, optional): licensed adapters in the registry, if the ecosystem asks for it.

If the operation ever wants a transaction fee, the door is an operated escrow service — and that door deliberately changes the legal posture. It stays closed in this proposal.

## 10. The legal posture

The leanness is not just aesthetic; it is the liability strategy:

- **Each storefront is the merchant of record.** The payment adapter's processor decides the exact mechanics; the platform is never the seller.
- **The platform never holds buyer funds.** Settlement runs between buyer and store through the composed adapter. Escrow, when demanded, is a store-deployed contract — not a platform service.
- **The directory is an intermediary.** It indexes public data and links out; it does not price, transact, fulfill, or warrant. Content moderation is a store-level matter, with the directory's curation policy applying only to the directory's own surface.
- **The drift levers are named.** Curation and featured placement are exactly the activities that can pull an intermediary toward operator duties in some jurisdictions. They are designed as advertising and safety, not as gatekeeping of the market's terms — and operating the directory at scale warrants real legal review in the target jurisdictions. This paper is engineering, not counsel.

## 11. What others build

Because the seam is a public contract, one integration reaches every storefront at once — which is the invitation to other projects and startups:

- **Fulfillment adapters** — print-on-demand and shipping for merch; label and tracking flows for second-hand.
- **Tax and compliance** — calculation and remittance plugins.
- **Reputation and insurance** — reviews, seller scores, shipping insurance.
- **Payment adapters** — new rails, new regions, new agent protocols.
- **Vertical aggregators** — a competitor directory over the same public reads is allowed and even healthy; the market's liquidity does not belong to us.

Every one of these would otherwise be a platform roadmap negotiation. Here it is a plugin, distributable to every store in the market simultaneously.

## 12. Store freedom

Everything above depends on stores being freely customizable, so it is worth stating what guarantees that:

- A storefront is a composition: units are swapped by editing the composition and re-typechecking — inventory implementations, payment adapters, the entire UI.
- The landing page and theme are content, not code: merchants (and community proposals) edit them without a developer or a deployment.
- A store can fork the whole thing — take the composition, extend it, and run it elsewhere on the runtime.
- A store can export to a plain repository — real code, standard tools, no black box. The platform's leverage is the contracts and the market, never the lock-in.

## 13. Roadmap

1. **Kernel** — the inventory, orders, and payment contracts with reference implementations and one payment adapter.
2. **Storefront** — the capability recipe that composes the kernel into a working store, with content-as-data surfaces.
3. **Directory** — the aggregator and the everything.market page, allowlisted, on market subdomains.
4. **Second-hand** — listing kinds, condition facets, pickup/ship fields; escrow plugin only if a use case demands it.
5. **Open market** — open listing with reports and takedown; reputation plugins; agent-buyer enablement.

## 14. Risks and limits

- **Cold start.** A directory over five stores is a boring page. The wedge communities supply the first stores; the kernel and the template are the work that makes them cheap.
- **Fraud and spam.** Curated listing v0; report/takedown before open listing; provenance raises the cost of scams without eliminating them.
- **Staleness.** An index caches; a sold item can linger. Deep links are authoritative, and the store's machine owns double-sell prevention.
- **The canonical inventory implementation becomes critical infrastructure.** Stores and the directory pin its versions; upgrades are deliberate, not automatic.
- **Schema sprawl.** Competing type schemas for the same goods are possible without a committee. Accepted: aggregators index what is adopted; the market converges on usefulness.
- **Disputes without escrow** have no platform remedy on second-hand sales. The terms say so plainly.
- **The intermediary drift.** Curation and placement must remain advertising and safety, never market gatekeeping — and the posture needs jurisdiction-specific legal review at scale.
- **Contract evolution is money-adjacent.** Kernel contract changes must be additive and version-pinned; stores upgrade by composition change.

## 15. Non-goals

- A marketplace monolith: shared catalog, seller onboarding, platform payouts, cross-store carts.
- Platform custody of buyer funds, operated escrow, or a transaction take rate.
- Platform-run checkout. The directory never transacts.
- Exclusivity. Competing directories over the same contracts are a feature of the design, not a threat.

---

*The market is not a place we build and fill. It is a property of stores that speak the same language — and the language is small enough to learn in an afternoon.*
