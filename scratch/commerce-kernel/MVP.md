# MVP: the liquidity demo

The MVP is [WHITEPAPER.md](../../WHITEPAPER.md) §6's demo bar, minus product keys. It is the smallest build that proves the whole thesis: **supply lives at stores, distribution competes over it, checkout and funds never touch the platform.**

## The bar

1. A seller goes from NEAR account to selling store on `*.everything.market` in **under 30 minutes**, without writing code.
2. A buyer searches a directory for **used guitars under $500 across every indexed store**, filters by `SecondHand` condition, opens listings from **two different stores**, and pays each directly with USDC via NEAR Intents.
3. The paying buyer watches the order status page update **live** (`paid -> fulfilling -> fulfilled`) without refreshing.
4. A referring storefront's deep link attributes a sale and the **95/5 split settles on-rail** into both treasuries — no platform code in either checkout path.
5. A refund path works end to end: buyer cancels before fulfillment, funds return, the item returns to `available`.
6. `bos typecheck` + plugin suite + fixture-store tests are green; no `unknown` or `any` anywhere.

## Assumptions (flag if wrong)

- Intents adapter ships **charge semantics** (`supportsAuthCapture: false`) first — contract already carries the lifecycle, the adapter capability question is issue 03 triage.
- Directory v0 runs on an **allowlist** (roadmap item 3); open listing waits for takedown tooling.
- `ProductIdentity` is **GTIN-only** in the MVP (deterministic, cheap); `ProductKeyClaim` inbox and brand royalties are post-MVP (issue 05 stays as spec).
- Payments: **USDC via NEAR Intents** only; fiat adapter post-MVP. `Money.currency` is a string from day one, so nothing to migrate.
- WebMCP/UCP emission lands with the starter composition's build step (roadmap item 2) but **agent buyer journeys are a phase, not a blocker** for the demo bar.
- English-only, single locale.

## Scope

| In MVP | Deferred (with home) |
|---|---|
| Kernel contracts + Intents adapter (issues 01–03) | Partial captures / fiat adapter (03 triage) |
| Starter storefront composition + default UIs (04) | Reputation, reviews, disputes (§8 plugins) |
| Directory v0 over allowlist + Registry of Marketplaces (§6) | ProductKeyClaim inbox + brand royalties (05) |
| `physical@1`, `digital@1`, `used-guitar@1`, `SecondHand` traits (05 types) | Featured/sponsored placements (§9.2) |
| Referral royalties end to end (§6) | Tax, accounting exports (§11 plugins) |
| SSE order/availability updates ([FLOWS](./FLOWS.md)) | Custom domains, paid hosting tiers (§9.1) |
| Multisig ownership path (§8) | Open directory listing beyond allowlist (roadmap 5) |
| Agent-**merchant** flows: assisted listing, agent checkout w/ escalation (§7) | Agent-*buyer* benchmarking at scale; ShopGym-style sandbox |
| Fixture store + kernel tests in CI | Journey-based agent evals in CI (with WebMCP) |

## User stories

### Casual seller

| # | Story | Acceptance |
|---|---|---|
| S1 | Spawn my store from a NEAR account | `bos init` -> deployed on `*.everything.market` with default composition; no code written |
| S2 | Pick what I sell | `bos types search`, compose `used-guitar@1`; a mistyped field fails `bos typecheck` |
| S3 | List an item with a form | Photos, title, price, condition (`ConditionGrade`); typed validation; item visible on `/catalog` |
| S4 | Have my agent draft the listing | Agent proposes a complete, schema-valid listing from photos + a note; **nothing publishes without my approval** |
| S5 | Offer a referral royalty | Attach 5% `RoyaltyPolicy`; visible in public inventory reads; split computed at checkout |
| S6 | Run my orders | Seller dashboard lists orders + states; I mark `fulfilling` / `fulfilled` |
| S7 | Refund before fulfillment | Buyer cancel -> refund executes on-rail; item returns to `available` |
| S8 | Hand the store to my team | Attach NEAR Business multisig Treasury Contract; my single key can no longer publish or move funds alone |

### Buyer

| # | Story | Acceptance |
|---|---|---|
| B1 | Find goods across stores | Directory search `used guitar < $500`; facets: type, `SecondHand` condition, price |
| B2 | Open a listing | Deep link to seller store; item detail w/ condition, price, honest freshness age |
| B3 | Buy with my wallet | Cart -> checkout -> Intents transfer -> `paid`; confirmation + order link; **no platform account, no platform checkout** |
| B4 | Watch my order live | Status page updates `paid -> fulfilling -> fulfilled` over SSE, no refresh |
| B5 | Cancel before fulfillment | Typed cancel -> refund -> item `available` again |
| B6 | Buy through my agent | Agent checks out within my spending limit; buyer-only steps escalate to me with explicit consent |

### Federation builders (the distribution side)

| # | Story | Acceptance |
|---|---|---|
| F1 | Launch a curated storefront over other sellers' inventories | Aggregates typed inventories, renders its own UI, deep links out; attributed sale settles 95/5 on-rail |
| F2 | Index gracefully | Uncomposed niche types degrade to `CoreOnlyItem` — searchable by core fields, deep-linked, never `unknown` |
| F3 | Customize fully | Swap a custom published remote UI module into the composition; broken module degrades to default UI, store still functions |

### Directory operator

| # | Story | Acceptance |
|---|---|---|
| D1 | Allowlist a store | Store passes discovery filter; first sync indexes its items |
| D2 | Keep the index honest | `updatedSince` sync loop; slow/invalid stores marked degraded for the cycle, rest unaffected |
| D3 | Facet canonically | Only canonical types + traits (`used-guitar@1`, `SecondHand`) get facets |
| D4 | Remove a listing | Takedown hides the item from the index; the seller's store still serves it |

### Agent builders

| # | Story | Acceptance |
|---|---|---|
| A1 | Build a buying agent | Typed oRPC + generated WebMCP tools; escalation handoff surfaces for buyer-only steps |
| A2 | Test against a sandbox | Fixture store composition reproduces kernel states deterministically |

## Release gate = the demo script

Run the six bar items live, in order, on mainnet-equivalent config. Anything that needs a retry, a manual DB fix, or "wait a few minutes" fails the gate. This is the same standard as §6's "zero platform code in either checkout path" — the demo is the spec.

## Sequencing

| Phase | Ships | Demo bar items |
|---|---|---|
| P1 | Kernel contracts + Intents adapter + default storefront, single store E2E (issues 01–03, most of 04) | 1, 3, 5 |
| P2 | Directory v0, allowlist, royalties end to end (§6 aggregator, F1–F2) | 2, 4 |
| P3 | Agent-merchant flows, WebMCP + UCP emission, journey evals (§7, A1–A2) | hardens 1, 3 |
| P4 | `ProductIdentity` GTIN fast path + directory comparison card (05, GTIN slice) | differentiator, not gate |
