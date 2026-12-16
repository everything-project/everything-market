# The Federated Market

Architecture proposal for everything.market
Draft, December 11, 2026

## Abstract

Say you want to clear out a closet: you take pictures and then it's as easy as drag & drop to upload, maybe you give the item a note. Then, a free default storefront is already showing them to the market. You can prompt your agent or clone the code to customize this site yourself, or naturally, let's say a vintage-sports-coat storefront with better SEO lists your coat too, sells it, and sends 95% to your treasury and 5% to itself, automatically. All you did was upload your things, and specify the terms of sale you'd agree to. 

That is the shape of everything.market. Your store is yours: the inventory, the checkout, the customer relationships, the treasury, and the code. It runs as a composition on the everything.dev runtime, owned by your account or a multisig Treasury Contract through NEAR Business (`business.near.com`), deployable in minutes by a coding agent, and exportable as plain code whenever you want.

Every storefront exposes the same small typed inventory contract, and read together those inventories form an Inventory of Everything: an open supply layer spanning independent stores. The directory at everything.market (FastKV registry) indexes it, and anyone can build more on top: specialized, high-craft storefronts and vertical marketplaces over other sellers' inventories, with full federated frontend freedom and end-to-end TypeScript safety. Sellers set optional referral and creator royalties in their inventory contract, so distribution becomes a market of its own.

The platform's job narrows to three things: defining the core contracts and canonical item schemas, hosting the stores, and running the index. There is no shared catalog, seller onboarding queue, payout pipeline, or escrow. Liquidity comes from independent stores speaking three small, strictly typed contracts (inventory, orders, and payment) and sharing item types that both humans and agents can read and build against.

```mermaid
flowchart LR
  Runtime["everything.dev runtime<br/>typed contracts, schema registry,<br/>discovery, hosting"]

  subgraph Supply["Supply"]
    Stores["Seller storefronts<br/>own their inventory, orders,<br/>and checkout"]
  end

  subgraph Market["Distribution"]
    Dir["everything.market directory<br/>+ specialized storefronts<br/>and vertical marketplaces"]
  end

  Buyer["Buyers & agents"]

  Stores -->|"public typed inventory"| Dir
  Dir -->|"deep links"| Buyer
  Buyer -->|"checks out on the seller's store,<br/>pays directly (optional royalty splits)"| Stores
  Runtime -.-> Stores
  Runtime -.-> Dir
```

*Stores own supply. Directories and specialized storefronts compete on distribution. Checkout and funds stay with the seller.*

## 1. The problem

Multi-vendor marketplaces tend to stall before their first real transaction. Because the operator inserts itself as a party to every sale, it has to build seller onboarding, catalog management, checkout, payouts, escrow, dispute handling, and content moderation up front. That means years of engineering before any liquidity shows up, followed by permanent regulatory and operational overhead (money transmission, merchant vetting, content liability) that scales linearly with success.

Sellers hit the other side of the same wall. Hosted storefront platforms charge rent on a merchant's own customers, lock up their data, gate which features exist, and change pricing or policies unilaterally. Developers who try to escape end up assembling Stripe, a web framework, hosting, and monitoring by hand, only to rediscover why hosted platforms existed in the first place. Meanwhile, a casual seller who just wants to clear out a few items shouldn't have to become an SEO specialist or UI designer to find a buyer.

Merchants end up choosing between platform lock-in and rebuilding commodity infrastructure from scratch. Neither option gives them a store they own, can hand to a coding or shopping agent with full type safety, can customize down to every UI module, and can expose to an entire network of specialized storefronts and marketplaces right away.

## 2. Stores are compositions, the market is a reader

On the everything.dev runtime, an application is a composition: a small authored document declaring which published units (plugins) to include and how they mount. Storefronts, vertical marketplaces, and the main directory are all compositions on the same runtime, differing only in which units and inventories they compose and render.

A standard storefront composes the commerce kernel (inventory, orders, and one or more payment adapters) along with federated UI modules and theme data. It serves buyers on `yourstore.everything.market` or a custom domain. It is the merchant of record and owns its inventory, orders, checkout, customer data, and treasury directly.

Directories and multi-seller storefronts sit on the reader side. They compose an aggregator that reads public inventory endpoints across participating stores, renders listings through their own UI, and routes buyers to each originating store's checkout. Because supply and distribution are decoupled, a casual seller can upload items into a free default storefront while independent operators build focused, search-optimized storefronts over the exact same public inventories and earn seller-configured referral royalties on completed sales.

Bringing a new seller into the market means spawning a storefront composition, usually with an AI coding agent guiding setup in a few minutes. There is no merchant underwriting or platform approval step, aside from each directory's own curation policy.

## 3. The everything.dev runtime

Five capabilities already exist in the everything.dev runtime and make this design practical today.

Applications assemble from units instead of monoliths. A unit is a deployable module with an optional typed oRPC API and an optional federated frontend. A storefront composes units by reference, and the build step generates the exact TypeScript types for every composed unit directly into the storefront so composition errors show up at compile time.

Frontends compose with the same modularity as APIs. Plugins can ship dedicated UIs whose routes merge into a single application with statically typed route paths, and they can export federated components (such as product cards, condition badges, buy buttons, or cart drawers) that other apps mount directly. Default plugin UIs support schema-typed theming for quick edits, while teams that want a bespoke storefront can build any standard web UI, publish their own remote UI module, and swap just that piece in the composition manifest without losing type safety against the underlying contracts.

Every deployed unit publishes its contract along with types and content hashes. Any external reader can inspect a deployed contract, and any code compiled against it is type-checked against what is actually running.

Publishing is signed on NEAR and appended to a public history recording what shipped, when, by whom, and with which content hashes. A solo seller can publish from a single NEAR account, while a brand, team, or community store can own its storefront through a self-custodial multisig Treasury Contract aligned with NEAR Business (`business.near.com`), putting role-based approval thresholds around both deployments and business funds.

The registry indexes published compositions for discovery. Anyone can query which apps exist, which units they compose, and which contract versions they pin, so directories and storefronts can find participants directly.

## 4. The commerce kernel

The commerce kernel consists of three small, versioned contracts plus a starter storefront composition that wires them together. All three contracts stay strict about types and avoid `unknown` escape hatches, because most storefront authoring and maintenance in this ecosystem will be AI-assisted. When `bos typecheck` catches every field mismatch before deployment, coding agents get a fast, reliable feedback loop instead of guessing at runtime payloads.

```mermaid
flowchart TB
  Owner["Store Owner<br/>Multisig Treasury Contract (business.near.com)<br/>Roles, thresholds, confidential treasury"]

  subgraph Storefront["Standard Storefront Composition (yourstore.everything.market)"]
    direction TB

    subgraph UI["Federated Frontend Layer"]
      Routes["Merged Plugin Routes<br/>/catalog, /items/:id, /checkout"]
      Comps["Federated Components + Custom UI<br/>Swappable remote modules, full UI freedom,<br/>optional schema-typed theming"]
    end

    subgraph Types["Build-Time Generated Types (bos typecheck)"]
      Union["StoreItem Discriminated Union<br/>physical@1 | used-guitar@1 | ...<br/>Effect Schema validators"]
    end

    subgraph Kernel["Commerce Kernel Plugins (oRPC)"]
      Inv["inventory<br/>Typed items, updatedSince,<br/>optional RoyaltyPolicy"]
      Ord["orders<br/>Serialized state machine,<br/>referrer attribution + split calc"]
      Pay["payment adapter<br/>NEAR Intents / fiat rails,<br/>typed PaymentSplit execution"]
    end
  end

  Owner -->|"signs publishes & upgrades"| Storefront
  UI -->|"typed calls & routes"| Kernel
  Types -.->|"compile-time check"| UI
  Types -.->|"compile-time check"| Kernel
  Ord -->|"reserve / mark sold"| Inv
  Ord -->|"initiate / poll / refund"| Pay
  Pay -->|"direct settlement"| Owner
```

### 4.1 `inventory`

One contract serves anything sellable, without a category column, a `kind` enum, or an untyped `attributes: Record<string, unknown>` bag.

Each storefront declares the item types it sells inside its composition by referencing published schemas from the types registry (for example, `everything.market/used-guitar@1` alongside `everything.market/physical@1`). At build time, `bos` generates the storefront's inventory contract as a closed discriminated union over those exact composed types, paired with Effect Schema runtime validators. Listing an item, rendering a product page, or writing an import script is statically checked from end to end.

Every item shares a typed core: local ID, canonical type ID and content hash, root (`"physical" | "digital"`), title, optional description, typed price and currency, availability status (`"available" | "reserved" | "sold" | "draft"`), media URLs, optional structured location, optional typed `royalties` (`RoyaltyPolicy` specifying referral basis points and any upstream creator splits), and `updatedAt`. Each composed subtype adds its own strictly typed fields on top of that core. If a seller wants to list a one-off item that doesn't match a specialized schema yet, they list it under the concrete root type (`everything.market/physical@1` or `everything.market/digital@1`), which carries only the core and root fields with no open attribute bag.

Public reads (`list`, `get`) require no authentication and include an `updatedSince` cursor for cheap incremental sync. Writes (creating, editing, reserving, and marking items sold) require store authentication, whether from the merchant, their agent, or an approved multisig or community proposal.

### 4.2 `orders`

Checkout is modeled as a small, deterministic state machine: a pure transition function over a Schema-tagged event log, serialized per order, with idempotent replay keyed by `eventId`.

Orders move through `pending -> paid -> fulfilling -> fulfilled`, with `canceled` and `refunded` branches (`disputed` arrives in v1). Every transition is guarded, persisted alongside the projected state in a single transaction, and auditable from the event log.

Agent-driven checkouts add an explicit collaboration branch instead of silent failure. When a guard can only be satisfied by the buyer (payment credentials, store policy, a regulated confirmation), the machine returns a typed `escalationRequired` result carrying a signed `continueUrl` into the storefront's own checkout; the buyer completes there and the same event log resumes the order. Transitions can also be flagged buyer-confirmable, so agent surfaces know to obtain explicit consent before firing them. The semantics follow UCP's escalation handoff, so agents built against the open standard get a familiar shape.

The orders plugin orchestrates `inventory` and `payment` through typed composition-local clients (`pluginsClient`). Initiating a payment reserves the item; settling payment moves the order to `paid` and marks the item `sold`. When a buyer arrives from an external storefront or marketplace with a `referrer` account, `orders` checks the item's `RoyaltyPolicy` — merging in the optional splits carried by the item's bound product key (§6) — and computes a concrete, typed `PaymentSplit[]` array before calling `payment`. Fulfillment and shipping flows key on the item's statically typed `root` (`"physical" | "digital"`) and composed traits (like `Shippable`) at compile time, avoiding runtime taxonomy lookups. Store policies such as cancellation windows and fulfillment SLAs live in typed plugin configuration while the state model stays fixed in the contract.

### 4.3 `payment`

The platform defines the payment contract and ships a reference adapter; individual plugins actually move money.

A payment adapter implements typed methods covering the full commerce lifecycle: listing accepted methods and currencies (including whether a method supports programmable `splits` and whether the rail can lock funds), initiating a payment intent with optional typed `PaymentSplit[]` instructions, capturing (fully or partially, per fulfillment), voiding an uncaptured intent, checking payment status, and issuing refunds. Status is a lifecycle, not a flag: `authorized -> paid -> refunded`, with `void` and authorization-expiry branches releasing locked funds back to the buyer — the authorize/capture discipline two-step card payments and Shopify's onchain payments protocol both exist to provide, because price, tax, and inventory all race settlement. Rails that cannot lock funds declare that in `methods()` and run charge semantics; stores needing the window on such rails compose the store-deployed escrow plugin rather than pretending the rail provides it. Storefronts compose whichever adapters they want, such as NEAR Intents for crypto and self-custodied agent wallets, or card processors for fiat. Because the storefront's checkout compiles against the composed adapter contract, swapping payment rails is a composition change verified by `bos typecheck`.

There are no opaque `unknown` slots in the payment contract. Delegated agent payments work through concretely typed adapter flows (such as NEAR Intents `agent-connect` wallets with owner-set spending limits today), and agent-facing payment negotiation aligns with UCP's payment-handler semantics so agents built against the open standard integrate with any storefront without bespoke work. Further mandate mechanisms enter the contract additively as typed union variants.

On programmable rails like NEAR Intents, settlement executes seller proceeds, referring-storefront royalties, and optional creator splits directly into each party's Treasury Contract without routing funds through an intermediary. Refund and failure states are part of v0, since post-payment edge cases are where real stores break. Escrow stays out of the platform entirely; if a store wants escrow for high-value second-hand trades, it composes a store-deployed escrow plugin so the platform never holds buyer funds.

## 5. The types registry: full type safety and convergence

Shared markets always run into the same tension: sellers want to describe what they sell accurately, and buyers want to filter and compare across stores. Traditional platforms solve this with a centralized catalog team. Open protocols often punt with `Record<string, unknown>` metadata bags and runtime JSON Schema, which breaks static typing and produces dozens of incompatible schemas for the same goods.

everything.market resolves this by adding first-class schema artifacts to the everything.dev registry and designing specifically for static type safety and convergence.

### First-class schema artifacts and build-time codegen

Item types are published to the registry as pure, versioned, content-addressed schema documents, kept separate from runtime plugins and UI modules. Separating data definitions from executable code avoids three real failure modes: importing a type never pulls in untrusted code or ties a store to someone else's backend, nobody forks an item type just to tweak a product card layout or a database query, and the registry can parse and check schemas mechanically at publish time.

Authors define schemas in a strict, closed subset (no `unknown`, no open `Record<string, unknown>` bags, no `additionalProperties: true`). A storefront declares the types it sells in its composition manifest, and `bos` compiles them at build time into generated TypeScript discriminated unions and Effect Schema validators. There is no runtime `describeType` RPC call. JSON Schema is emitted as a derived read-only build artifact so non-TypeScript aggregators and external MCP agent tools can still read every schema without weakening TypeScript safety inside the runtime.

### Keeping directories type-safe without tight coupling

A storefront always works with a closed union of the types it composed. A directory or multi-seller aggregator faces a different constraint: it crawls hundreds of independent stores, and some of them will sell niche types the reader hasn't composed yet.

The reader's generated inventory client handles this without ever exposing `Record<string, unknown>` to application code. Every wire payload carries the typed core fields, the root (`"physical" | "digital"`), the canonical type ID and version, and the type-specific fields. When a directory decodes an item whose type is in its own composition, it validates the payload into that exact typed union member, giving full static typing for faceted filters and cards. When it encounters an uncomposed type, the decoder drops the uncomposed extension fields and returns a strictly typed `CoreItem` containing the core fields, root, canonical type ID, and store deep link.

That gives any aggregator safe degradation with zero `unknown` leaks. Unknown niche items still show up in search by title, price, root, and location, and they still deep-link to the seller's storefront. At the same time, the directory logs demand for that `typeId`. When enough stores adopt it, adding full faceted indexing to the directory is a single composition edit followed by `bos typecheck`, which immediately guides a developer or coding agent to wire up the new facets.

### How item types converge

Permissionless schema publishing on its own leads to sprawl, especially when AI coding agents spin up storefronts. Ask fifty agents to build vintage guitar stores without convergence rails and you'll get fifty incompatible `guitar` schemas with different condition enums and field names. That would break cross-store filtering before the market ever gets going.

Four mechanisms push the ecosystem toward shared types.

Canonical namespaces and directory gravity do most of the work. Core roots (`everything.market/physical@1`, `everything.market/digital@1`) and common verticals (`everything.market/used-guitar@1`, `everything.market/sneaker@1`) live in an open canonical namespace maintained through public pull requests and automated compatibility checks, and the main directory indexes and facets them out of the box. Anyone can still publish under their own account namespace (`<account>/*`) so niche markets aren't blocked by a committee. Once a community type gains real multi-store usage, it can be promoted into `everything.market/*`, and the registry supports a `supersededBy` pointer on the older type so CLI tools and coding agents prompt stores to migrate.

Shared composable traits keep cross-category fields aligned. Concepts like condition grading, branding, sizing, and shipping dimensions are published as small reusable schema fragments (`SecondHand`, `Branded`, `Shippable`, `ApparelSizing`). Both `used-guitar@1` and `used-camera@1` embed the same `SecondHand` fragment with the same canonical `ConditionGrade` union. Directories and buyer agents can filter on condition across categories, even when a brand-new niche subtype shows up, because the shared trait fields stay identical.

Registry-enforced additive versioning stops minor improvements from splitting the market. Types converge on a canonical major-version ID (`<namespace>/<name>@<major>`) instead of diverging on every content-hash change. Inside a major version (`@1.0` to `@1.1`), the registry mechanically rejects breaking publishes: minor updates can only add optional fields, while removals, renames, or narrowed enums require `@2`. Stores running `used-guitar@1.0` and `used-guitar@1.3` stay provably compatible with a directory compiled against `used-guitar@1`, while content hashes stay in publish provenance for auditability.

Search-before-define tooling makes reuse the default path for coding agents. Running `bos types search` returns canonical and community types ranked by active store count and directory indexing status. Reusing a canonical type takes one line in the composition; publishing a new type runs a similarity check and warns when an existing type already covers the category.

This also removes the need for a `generic` catch-all type. In a human-driven dashboard, `generic` existed so casual sellers wouldn't abandon a form over a taxonomy picker. When an agent helps list items, finding and composing a real schema takes seconds, and concrete root types (`physical@1` and `digital@1`) already handle genuine one-off items cleanly without opening an untyped escape hatch.

Section 6 applies these same registry mechanics one level down: product keys give individual products canonical, content-addressed identity (`ProductIdentity`) using the same promotion, redirect, and search-before-define tools.

## 6. The Inventory of Everything: aggregation, marketplaces, and royalties

When every storefront exposes the same public, typed inventory contract over shared item schemas, the combined supply becomes an open, queryable **Inventory of Everything**. Inventory lives with each seller, while discovery, curation, branding, and marketing can happen anywhere.

```mermaid
flowchart TB
  subgraph Registry["everything.dev Registry"]
    Schemas["First-Class Schema Artifacts<br/>Roots: physical@1, digital@1<br/>Traits: SecondHand, Branded, Shippable, ProductIdentity<br/>Canonical: everything.market/* | Community: account/*"]
    MktReg["Registry of Marketplaces<br/>Discoverable directories & curated storefronts"]
  end

  subgraph Supply["The Inventory of Everything (Independent Seller Stores)"]
    S1["Casual Seller Default Store<br/>Free store, uploads items,<br/>sets 5% referral royalty"]
    S2["Specialty Guitar Shop<br/>Custom remote UI + inventory"]
    S3["Community Brand Store<br/>Multisig-governed catalog"]
  end

  subgraph Distribution["Directories & Specialized Storefronts"]
    Dir["everything.market Directory<br/>Indexes canonical types & traits,<br/>CoreOnlyItem fallback"]
    Niche["Curated SEO Storefront<br/>Custom federated UI & marketing<br/>built over multiple inventories"]
    Vert["Vertical Marketplace<br/>Independent category index"]
  end

  Buyer["Buyer or Shopping Agent"]
  Pay["Casual Seller Checkout & Payment Rail<br/>(Seller orders + NEAR Intents splits)"]
  SellerT["Seller Treasury Contract<br/>(95% proceeds)"]
  RefT["Referring Storefront Treasury<br/>(5% referral royalty)"]

  Schemas -.->|"bos codegen"| Supply
  Schemas -.->|"bos codegen"| Distribution
  Distribution -.->|"registered in"| MktReg

  S1 -->|"public typed inventory"| Dir
  S2 -->|"public typed inventory"| Dir
  S3 -->|"public typed inventory"| Dir
  S1 -->|"public typed inventory"| Niche
  S2 -->|"public typed inventory"| Niche
  S2 -->|"public typed inventory"| Vert
  S3 -->|"public typed inventory"| Vert

  Buyer -->|"1. discovers item"| Niche
  Buyer -->|"2. checks out on seller store"| Pay
  Pay -->|"direct settlement"| SellerT
  Pay -->|"programmable split"| RefT
```

### Multi-storefront distribution and royalties

This split between supply and distribution creates a practical division of labor. Suppose you just want to clear out a closet or sell a few guitars. You upload your items and immediately get a free default storefront displaying your inventory. You don't need to invest in custom design, SEO, or paid acquisition.

Instead, you attach a typed `RoyaltyPolicy` (for instance, a 5% referral royalty) to your listings. Other builders who excel at editorial curation, search ranking, community building, or visual design can launch specialized storefronts over the same public inventories, filtering by `everything.market/used-guitar@1` and `SecondHand` condition across hundreds of independent sellers. When a buyer discovers your guitar on their curated storefront and checks out (either via an attributed deep link to your store or through a federated checkout component bound directly to your `orders` and `payment` contracts), the payment rail sends 95% to your treasury and 5% straight to the referring storefront's treasury. Creators and brands can use the exact same typed split structure for upstream creator royalties.

Because marketplaces and curated storefronts are also compositions on everything.dev, they publish into a **Registry of Marketplaces** alongside individual stores. Sellers, buyers, and agents can query which directories and vertical storefronts exist, which item schemas they index, and what curation policies they apply.

### How the aggregator works

Any directory or multi-inventory storefront runs a straightforward sync loop over the Inventory of Everything.

It starts by resolving participating inventories through the registry's discovery index, querying compositions that expose the inventory contract, filtered by version and paginated. In v0, everything.market layers a curated allowlist over that query (starting with initial partner communities). Open listing turns on once reporting and takedown workflows are in place.

Next, the aggregator fans out typed HTTP calls to each store's public inventory endpoint using the `updatedSince` cursor, keeping steady-state sync cheap after the initial crawl. If a storefront is slow, down, or returns invalid payloads, the aggregator marks it degraded for that cycle without disrupting the rest of the index.

During normalization, the generated client decodes items into the reader's composed type union or falls back cleanly to typed `CoreItem` records. Composed types and shared traits (`SecondHand`, `Branded`, `Shippable`) populate cross-seller facets automatically; uncomposed types remain searchable on core fields until adopted. Each item's global ID pairs its storefront identity with its local ID, anchored back to the store's owning account or multisig and signed publish history.

Clicking a listing routes straight to the originating store's checkout, where that store's orders state machine and payment adapter close the sale. Because availability is owned by the store, the index caches with a short TTL and displays freshness age honestly. Preventing double-sells belongs to the store's serialized orders machine, never to the directory cache.

The concrete bar for market liquidity is a single end-to-end demo: a buyer opens everything.market (or a specialized guitar storefront built on top of the same inventories), searches for used guitars under $500 across every indexed store, filters by `SecondHand` condition, compares the same model at three stores by product key, clicks through to two separate storefronts, and pays each store directly with zero platform code in either checkout path.

### The same item across stores: product identity

Cross-store search answers "what's available?" Buyers and agents also ask a sharper question: which of these listings are the same product? The same amp model at three stores, the same discontinued sneaker at five. Shopify answers this with a reconciliation stack — embeddings to retrieve candidates, LLM judges to decide them, mining and value-filling pipelines to recover what merchants never wrote down, distillation to make it affordable — because the platform never sees the item and must reconcile from merchant text after the fact. A federated market can write identity once, at listing time, from the strongest evidence it will ever have: the seller, usually through their agent, holding the good.

**Product keys are content-addressed descriptors.** Items gain an optional shared trait, `ProductIdentity`, carrying a typed `productKey` and an optional `gtin`. A key is the content hash of a closed descriptor document: the composed item type, brand, model, and variant attributes drawn from that type's schema vocabulary. No committee assigns keys. Two agents that agree on the facts produce identical descriptor bytes and therefore the same key, with no coordination. Early disagreement produces two keys, which is safe: when two keys are later shown to describe one product, the older gains a `supersededBy` pointer and readers resolve the redirect. Merging is metadata, not a rewrite; identity has to converge, not be right on first write.

**GTINs are the fast path.** Anything sold new-in-box usually carries a UPC, EAN, or ISBN. There the key is derived from the barcode: deterministic, global, and requiring no matching step at all. The listing agent photographs the label while the item is in hand, and the trait fills itself.

**Labeling happens where the evidence is.** The listing agent drafts the descriptor, runs `bos products search`, and either binds an existing key — one line, like composing a schema — or mints a new one, warned by a similarity check when an existing descriptor already covers the product. One write at the point of maximum evidence replaces a standing platform effort to re-derive meaning from free text forever.

**Missing keys are recovered by claims, not a mining pipeline.** Anyone — a buyer's agent, an aggregator, the brand — can submit a typed `ProductKeyClaim`: item global ID, key, and evidence hashes (photos, receipts, listing text). The store approves or rejects the claim through its existing auth path (merchant, agent, or multisig proposal), and approval updates the item. Permissionless evidence, local approval; no central service decides what an item "really is."

**Brands publish the truth because truth pays.** A brand proves a NEAR account, claims its namespace, publishes canonical descriptors for its own catalog, and attaches an upstream creator royalty using the same `RoyaltyPolicy` split structure as referral royalties. Binding a brand's canonical key is an explicit composition choice that opts the store into that split, checked by `bos typecheck` and executed by the payment adapter alongside referral splits. Every sale of the brand's products, at any storefront, can pay the brand — turning the canonical catalog of its own SKUs from overhead into revenue, an incentive no reconciliation pipeline has ever had.

**Fuzziness is never load-bearing.** Exact layers close transactions: GTIN match, descriptor-hash match, redirect-resolved keys. Directories may additionally cluster near-identical descriptors for display — "same product, 4 stores" — using embeddings, but that grouping only reorders search results; it never touches payments, availability, or what an item is. A listing with no key still sells and still indexes on its typed fields. Identity enriches, never blocks. And this is an open identity layer, not a platform catalog: descriptors are content-addressed documents anyone can mirror, keys carry no price or availability, and no checkout depends on the platform holding anything.

The payoff shows up in one place buyers notice: the directory renders a single comparison card for the same product across stores — condition, price, and freshness per store — and buyer agents compare with plain typed equality, `a.productKey === b.productKey`, instead of a similarity score.

## 7. Agentic commerce

Agents sit on both sides of this architecture, both at build time and at transaction time.

At build time, coding agents assemble and customize storefronts against generated TypeScript contracts. Because the inventory union, orders state machine, payment adapter, federated routes, and theme data all compile through `bos typecheck`, an agent can scaffold a working niche storefront, compose canonical item types, swap in custom UI modules, and validate every field locally before deploying.

As buyers, agents query the directory index and the Registry of Marketplaces to compare structured items across stores, then interact directly with a storefront's typed oRPC inventory, orders, and payment endpoints. Payment adapters include agent-capable rails like NEAR Intents wallets with owner-configured spending limits, so an agent can complete purchases within explicit bounds set by its user.

Agent surfaces are generated, not hand-built. The same build step that compiles typed oRPC clients also emits WebMCP tool manifests from the composed contracts, registered by the storefront's UI so co-browsing agents act on catalog, cart, and checkout with structured results instead of screen-scraping. Tools inherit their semantics from the kernel: full-state, idempotent calls over the event log rather than imperative verbs — Shopify's WebMCP deployment found that tool shape steers agents far more reliably than descriptions, and the event log gives every store that shape by default. Each storefront also publishes a generated UCP capability profile at a well-known path, so external agents negotiate capabilities identically across stores. When an agent hits a guard it cannot satisfy, the orders machine's escalation branch hands the buyer a continue URL into the merchant's own checkout, with buyer-confirmable transitions enforcing explicit consent.

Correctness is measured, not assumed. The kernel ships fixture stores and journey-based agent evals in CI — expected tool calls against expected contract states — the lightweight counterpart of Shopify's judge-calibrated evaluation stack, which exists because its reconciliation pipelines can be measured; a write-time system can be checked at the source.

As merchants, agents spawn storefronts, search and compose existing item types, list inventory, set royalty terms, watch order status, and coordinate fulfillment through the same typed interfaces. In team or community-run stores, an agent can act as a requestor: proposing new items, pricing updates, storefront UI changes, or supplier payouts that human signers approve through the store's multisig before anything publishes or moves funds.

## 8. Trust, provenance, and multisig business ownership

A federated market can't eliminate fraud, so the design avoids promising what it can't enforce. What it can provide is a verifiable ownership and treasury layer that scales from a single seller to a full business.

A casual solo seller can start with a lightweight NEAR account in minutes. Once a storefront becomes a real business, brand, or community operation, sharing a single private key is an unacceptable risk. Storefronts align directly with **NEAR Business (`business.near.com`)**, using a self-custodial **multisig Treasury Contract** to own the store and manage its finances.

That single contract unifies storefront governance and treasury operations. Teams configure explicit roles and approval thresholds (requestor, finance, governance) with Ledger hardware signing so no individual key or platform operator can unilaterally deploy malicious store code or move funds. Store publishes remain public and verifiable on NEAR (showing when the store launched, which contracts it composed, and every upgrade over time), while financial operations on NEAR Business (balances, supplier payouts, payroll, cross-chain swaps across 35+ chains via NEAR Intents, and confidential receipts) stay private from public chain watchers and competitors while remaining audit-ready for the team and its accountants.

At the directory layer, curation is explicit and local. Launch runs on a published allowlist, and report and takedown tooling ships before open listing. Everything beyond baseline provenance and directory curation (buyer reviews, seller scoring, dispute mediation, shipping insurance) belongs in independent plugins that read the same public contracts, letting reputation systems compete and evolve in parallel instead of waiting on a single platform roadmap.

## 9. Revenue

Because checkout is local to each storefront and funds never pass through the platform, there is no mandatory transaction take rate to skim and no payment-intermediary posture to maintain. Revenue comes directly from the infrastructure and distribution the platform runs:

1. Recurring hosting tiers cover the core infrastructure. A free tier runs default storefronts on `*.everything.market` subdomains; paid tiers add custom domains, higher resource limits, and priority builds, extending the existing everything.dev hosting business to storefronts and marketplaces.
2. Clearly labeled featured and sponsored placements monetize directory visibility on everything.market as advertising, with no mandatory cut of sales.
3. Paid merchant agent tooling (later) covers listing automation, fulfillment coordination, and agent-channel analytics.
4. Licensed plugin distribution (optional, later) supports paid payment, tax, fulfillment, or premium federated UI modules in the registry if ecosystem demand justifies it.

Seller-configured referral and creator royalties are voluntary splits set by individual stores and executed directly by the composed payment rail; the platform doesn't mandate or custody them. Leaving mandatory platform transaction fees off the table avoids operating escrow or transmitting funds.

## 10. Legal posture

Keeping the platform out of checkout sets a clear liability boundary.

Each storefront is the merchant of record under whichever payment processor its composed adapter uses; the platform is never the seller. Buyer funds settle directly between buyer, seller, and any seller-authorized royalty recipients through the composed payment rail, and any future escrow runs as a store-deployed contract, never as a platform service.

The directory operates as a search and indexing intermediary. It reads public contract data and links out; it does not set prices, run checkout, fulfill orders, or warrant goods. Content moderation stays at the store level, while each directory's curation policy governs only what appears on its own surface.

Two activities can pull an intermediary toward marketplace-operator duties in certain jurisdictions: active curation and paid placement. Both stay scoped to safety and advertising with no control over merchant terms, and scaling the directory requires real jurisdiction-specific legal review.

## 11. Ecosystem surface

Because every store implements the same public contracts and shares converging item schemas, a single integration works across the whole market at once. Third-party developers, agencies, and startups can build directly on the Inventory of Everything:

- Specialized storefronts and SEO/marketing channels built over other sellers' inventories, earning seller-configured referral royalties automatically at checkout.
- Independent vertical directories and community marketplaces listed in the Registry of Marketplaces.
- Custom federated UI packs, storefront themes, and drop-in checkout or catalog components.
- Fulfillment adapters for print-on-demand, shipping labels, and second-hand pickup or carrier tracking.
- Tax calculation, accounting export, and compliance remittance plugins.
- Reputation, verified reviews, seller scoring, and shipping insurance modules.
- Regional and agent-native payment adapters.

## 12. Store freedom and frontend customizability

Merchants and builders only invest in an open ecosystem when they aren't trapped in a rigid template or a proprietary host.

At the UI layer, everything.dev's federated frontend model gives stores full design freedom without breaking type safety. A casual seller can launch on the default plugin UIs and tweak copy, layout, and colors through schema-typed theme and content data without a rebuild. A brand, agency, or curated storefront operator can go as far as they want: merge custom routes alongside plugin routes, pull individual federated components (like a buy button or cart drawer) into bespoke pages, or author and publish a completely custom remote UI module and swap it in via the composition manifest. Building a storefront UI works just like building any normal web frontend, with `bos typecheck` verifying every prop, route, and API call against the store's generated item union and contracts.

At the infrastructure layer, swapping an inventory plugin, orders policy, or payment adapter is also a composition edit checked by `bos typecheck`. A merchant can fork their composition and run it independently on the runtime, or export the entire storefront to a standard code repository with ordinary tooling and no proprietary runtime trap.

## 13. Roadmap

1. Schema artifacts and commerce kernel. Add first-class schema artifacts and build-time codegen to the everything.dev registry; ship the typed `inventory` (with `RoyaltyPolicy`), `orders` (with referrer attribution, split calculation, and agent escalation handoff), and `payment` contracts (full authorize/capture lifecycle: partial captures, void, expiry reclaim) with reference implementations, concrete roots (`physical@1`, `digital@1`), and the NEAR Intents payment adapter with programmable splits — agent-facing shapes aligned with UCP semantics.
2. Storefront starter composition and federated UI. Ship the free default starter composition wired to the kernel, merged plugin routes, federated components, schema-typed theme/content data, `bos types search`, generated WebMCP tools with journey-based agent evals in CI, and optional NEAR Business multisig Treasury Contract ownership.
3. Directory v0 and Registry of Marketplaces. Launch the typed aggregator and everything.market on allowlisted stores under `*.everything.market` subdomains, plus the Registry of Marketplaces for discovering directories and multi-inventory storefronts.
4. Second-hand vertical and curated storefronts. Publish canonical second-hand traits (`SecondHand`, `Branded`, `Shippable`) and initial vertical types (`used-guitar@1`, etc.) with cross-store condition and pickup/shipping facets, prove the multi-storefront referral royalty loop end to end, and ship the `ProductIdentity` trait with the first canonical product keys so the directory can demo the same item across stores; build a store-deployed escrow plugin only if a concrete use case requires it.
5. Open market. Add reporting and takedown workflows, open directory listing beyond the initial allowlist, enable third-party reputation plugins, and expand agent-buyer tooling.

## 14. Risks and limits

- Cold start. A directory indexing five stores isn't compelling on its own. Partner communities supply the initial wave of storefronts, while the free default store and agent workflow drive listing setup down to minutes.
- Write-time labeling bets. There is no mining or reconciliation pipeline to fall back on: listing-time agents must label well enough, brands must adopt namespaces for canonical keys, and the royalty flywheel must actually spin. Shopify's catalog engineering posts document what it costs to fix these failures centrally at scale; here the burden sits on the bets, not on a standing platform team.
- Unmeasured quality. The platform runs no judge-calibrated evaluation layer. Journey-based agent evals over fixture stores bound kernel regressions, but listing-label accuracy, descriptor convergence, and directory ranking quality go unmeasured until plugins exist to measure them — stated plainly rather than implied away.
- Fraud and spam. Allowlisted launch and pre-open-listing takedown tooling bound early abuse. Signed NEAR provenance and multisig ownership raise the cost of throwaway scam stores, though they don't prevent fraud outright.
- Referral attribution abuse. Open royalty splits can attract click-stuffing or misleading third-party storefronts. Sellers bound exposure with explicit `RoyaltyPolicy` basis-point caps, optional referrer allowlists or blocklists, and checkout-side validation inside their own `orders` machine.
- Cache staleness. An index always lags live inventory slightly, so a recently sold item can linger briefly in search results. Checkout resolves against the authoritative storefront, and the store's serialized orders machine prevents double-sells.
- Critical-path reference plugins. The reference inventory implementation and canonical schema catalog become shared infrastructure. Storefronts and directories pin explicit major versions so upgrades happen intentionally through composition edits.
- Residual schema fragmentation. Even with canonical namespaces, shared traits, additive major versions, and search-first agent tooling, competing community schemas for emerging categories will still appear. Directories only promote types with genuine multi-store adoption, and `supersededBy` pointers let stores converge without manual rewrites.
- Product-key squatting and descriptor drift. Keys are permissionless, so misleading descriptors and brand-namespace impersonation are possible. Brand namespaces require NEAR account proof, directories choose which keys to facet, merges leave redirect trails, and binding claims are store-approved — enough to keep identity honest for the long tail, though it stays best-effort rather than adversarially proof.
- Disputes without escrow. Direct payments on second-hand goods offer no platform-level dispute remedy unless the store composes an escrow or card-processor rail that provides one. Storefronts and directories need to state that clearly.
- Intermediary drift. Curation and featured placements must stay narrow and transparent, backed by jurisdiction-specific legal review as transaction volume grows.
- Contract evolution. Kernel contracts sit close to money and live storefronts. Changes stay additive and version-pinned so existing stores never break silently.

## 15. Non-goals

- A centralized marketplace monolith with a shared catalog, seller onboarding pipeline, platform payouts, or cross-store carts.
- Platform custody of buyer funds, platform-operated escrow, or a mandatory platform transaction take rate.
- Platform-hosted checkout (the directory never transacts).
- Untyped metadata escape hatches (`Record<string, unknown>`, `generic` catch-all bags, or opaque `unknown` contract slots).
- Exclusivity over the Inventory of Everything; competing directories and specialized storefronts over the same public inventories are an explicit goal of the architecture.
