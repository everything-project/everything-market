# Tickets to file in everything-project/everything-dev

Researched December 2026 against the runtime source and the public issue tracker. The commerce kernel can start on [issues 01–04](./issues/) once D1 lands; everything else here is defense-in-depth or P2+.

## Filed (Dec 16, 2026)

| Draft | Issue |
|---|---|
| D1 epic — schema artifacts | [#1644](https://github.com/everything-project/everything-dev/issues/1644) |
| D1a storage + publish flow | [#1645](https://github.com/everything-project/everything-dev/issues/1645) |
| D1b version checker + redirects | [#1646](https://github.com/everything-project/everything-dev/issues/1646) |
| D1c build-time codegen | [#1647](https://github.com/everything-project/everything-dev/issues/1647) |
| D1d `bos types search` | [#1648](https://github.com/everything-project/everything-dev/issues/1648) |
| D2 expose allowlists | [#1649](https://github.com/everything-project/everything-dev/issues/1649) |
| D4 scheduled-job surface | [#1650](https://github.com/everything-project/everything-dev/issues/1650) |
| D5 marketplace metadata | [#1651](https://github.com/everything-project/everything-dev/issues/1651) |
| D3 context provenance | [#1652](https://github.com/everything-project/everything-dev/issues/1652) |

(The sub-issues API isn't available to the current token — the epic checklist and child bodies cross-reference each other instead.)

## Coverage map

| Kernel need | Status in everything-dev | Action |
|---|---|---|
| First-class schema artifacts + `bos` codegen + `types search` | **Nothing filed** (closest are #1475/#1524 — config resolution via Effect Schema, a different layer) | **D1 — file first, blocks 01 and 05** |
| Plugin API expose allowlist (fail-closed mounts) | Nothing — host mounts every router publicly at `/api/rpc/{key}` (verified in source) | **D2 — small, P1** |
| Context provenance guarantee (no client-forged context keys) | #1374 built the permission-matrix test pattern (closed); provenance rule not codified | **D3 — small, extends the #1374 suite** |
| Scheduled-job surface (timers) | Nothing — issue 02 defers auto-cancel timers for exactly this reason | **D4 — design session, v1** |
| Registry of Marketplaces metadata (indexed schemas, curation policy) | #1501 covers capability discovery only | **D5 — P2, extends #1501** |
| Typed clients to another composition's contracts | **#1498 — open, matches** | none |
| Discovery query by composed capability | **#1501 — open, matches** | none |
| Wildcard certs for `*.everything.market` | **#1232 — tracked** | none |
| Event surface (events/outbox/listeners) | **#928 — open design session** | participate, don't duplicate (our [FLOWS](./FLOWS.md) SSE design is input) |
| Rate-limit knobs for anonymous procedures | #1123 closed ("enforce or delete the dead `rateLimit` field") — outcome unverified | check the #1123 resolution before filing; may be already served |
| SSE fan-out across replicas | Native `eventIterator` + in-process `MemoryPublisher` exist; multi-replica pub/sub does not | post-MVP, paid tiers — no ticket yet |
| WebMCP/UCP emission from `bos` builds | Depends on D1 codegen | P3 — file after D1 lands |

## D1 — feat(registry): first-class schema artifacts — published, versioned, queryable item schemas with build-time codegen

**Why now.** The commerce kernel (issues 01, 05) composes item types the way it composes plugins, and the directory facets on them. Nothing in the registry today publishes data-only schema documents; contracts live inside plugin bundles.

**Body sketch.** The registry gains a new artifact class, separate from plugins and UI: pure, versioned, content-addressed schema documents (kinds: schema, trait, descriptor). Properties the commerce market depends on: canonical-JSON content hashing (sorted keys, no whitespace) so two independent publishers of the same schema get the same hash; registry-enforced additive-only evolution inside a major version (adding optional fields allowed; removals, renames, narrowed enumerations require a new major); a `supersededBy` redirect pointer; canonical versus account-owned namespaces with adoption-based promotion. Tooling: `bos types search` ranked by active store count and directory indexing; `bos` compiles a composition's declared schemas at build time into generated TypeScript discriminated unions plus Effect Schema runtime validators; derived JSON Schema emitted read-only for non-TypeScript consumers. Acceptance: publish → hash stable across publishers; breaking publish rejected inside a major with a named-field error; a storefront composition generates a closed union over declared schemas; unknown-type consumers degrade to the typed core (see issue 01's `CoreOnlyItem`). **Size: epic — split into storage/publish, version checker, codegen, search.**

## D2 — feat(host): per-plugin expose allowlists — declare public procedures, fail closed at the mount

**Why now.** Verified in source: `setupApiRoutes` registers every composed plugin's router publicly at `/api/rpc/{key}` with no per-plugin or per-procedure opt-out. The commerce kernel has machine-only procedures (`inventory.reserve`, `markSold`) whose correctness depends on not being anonymously callable; procedures guard themselves today, but one forgotten guard is a silent public write.

**Body sketch.** Let a plugin's manifest (or the composition) declare which procedures are public. Undeclared procedures return a typed not-found at the mount instead of reaching the handler — fail closed. Keeps today's default for existing plugins (opt-in strictness) or flips to opt-out with a migration note; commerce prefers fail-closed. Acceptance: an undeclared procedure is unreachable over HTTP but callable in-process via `pluginsClient`; the permission-matrix suite (#1374 pattern) covers the allowlist. **Size: S.**

## D3 — chore(host): context provenance guarantee — client input cannot set trusted oRPC context keys

**Why now.** The commerce auth model gates machine-only procedures on an in-process context marker (`actor: machine`) that "HTTP callers cannot forge" — which is only true if `buildPluginContext` derives context exclusively from the session and host config, never from request headers or body fields.

**Body sketch.** Codify the rule: context keys that plugins treat as trusted (`user`, `session`, future `actor`) are constructed solely from host-resolved state; add a test to the #1374 permission-matrix suite asserting that client-controlled input cannot populate them, and document the reserved-key namespace. Acceptance: adversarial test passes; reserved keys documented. **Size: S.**

## D4 — design: scheduled-job surface for plugins (timers, reapers, digests)

**Why now.** The orders machine defers auto-cancel timers, reservation reaping beyond lazy expiry, and notification digests because the runtime has no scheduled-job home. The boot seam (ADR 0048) supervises child processes — the natural place.

**Body sketch.** A design session (same shape as #928: decide before building) covering: declaration in plugin config, at-least-once semantics, idempotency expectations (commerce machines are already idempotent by `eventId`), single-writer-per-store constraints, and visibility (last-run status in the runtime inspector). Commerce's lazy-expiry workaround keeps the MVP unblocked; this is a v1 enabler, not a P1 blocker. **Size: M (paper first).**

## D5 — feat(registry): marketplace metadata — indexed schemas and curation policy on the discovery record

**Why now.** #1501 makes stores discoverable by composed capability; the commerce directory layer (Registry of Marketplaces, WHITEPAPER §6) needs the richer record: which item schemas a directory indexes, its curation/allowlist policy, and its status — so sellers, buyers, and agents can query "which marketplaces exist and what do they index."

**Body sketch.** Extend the discovery record (#1501's query surface) with optional marketplace metadata: declared indexed schema artifact hashes, curation policy summary, operator account, and allowlist status. Acceptance: a directory composition publishes metadata; the query returns it alongside capability matches. **Size: S–M. Depends on #1501.**

## Filing order

1. **D1** immediately — it gates the kernel epic; split into sub-issues on file.
2. **D2 + D3** together — small, same security theme, both P1.
3. **D5** when P2 (directory) starts; **D4** before v1 planning.
4. Check #1123's resolution before filing anything about rate-limit knobs; participate in #928's design session with [FLOWS](./FLOWS.md) as input rather than filing a competing ticket.
