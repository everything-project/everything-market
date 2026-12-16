# Deploy: a new store in under 30 minutes

The MVP bar (MVP.md item 1) is deployment time, so the pipeline is a product surface, not an ops afterthought. Default path requires **zero code**; every step after `init` is data.

## Pipeline

```mermaid
flowchart TB
  A["NEAR account<br/>(or Treasury Contract via business.near.com)"] --> B["bos init storefront<br/>spawn from starter composition"]
  B --> C["Compose<br/>bos types search -> pin schemas<br/>kernel plugins + Intents adapter"]
  C --> D["Configure (typed)<br/>treasury address, currency, identity, royalty defaults"]
  D --> E["bos typecheck<br/>compile gate: closed unions, typed config"]
  E --> F["bos publish<br/>signed on NEAR, content hashes, public history"]
  F --> G["Runtime deploy<br/>build + *.everything.market wildcard cert (#1232)"]
  G --> H["Discovery<br/>registry indexes composition (#1501)"]
  H --> I["Directory allowlist<br/>first updatedSince sync"]
  I --> J["Smoke test<br/>fixture order: initiate -> paid -> refund"]
  J --> K["Live<br/>first real listing; deep link works"]
```

## Step rules

- **`init` gives you a working store.** The starter composition runs with concrete roots (`physical@1`/`digital@1`) before any vertical typing — the seller can list one-offs immediately, then compose `used-guitar@1` when they want directory facets.
- **`typecheck` is the only gate that can block a publish.** If it's green, the store is safe to run — that's the whole point of typed compositions. Journey evals join the gate once WebMCP ships (P3).
- **`publish` is signed and append-only.** Content hashes land on NEAR: what shipped, when, by whom, composed with what. This is the provenance story (§8) — no hidden step after it.
- **Configuration is typed output, not a form over untyped fields.** The payments recipe prints the exact config (Treasury Contract address, default currency); paste-and-confirm, never free-text.
- **Smoke test is scripted, not manual.** A fixture order against the composed adapter (issue 03's checklist) proves the money path before the first real listing. Skipping it should require a flag loud enough to shame.

## Ownership paths

| Path | Publish | Funds |
|---|---|---|
| Solo (NEAR account) | single key signs | proceeds land in the account |
| Team/community (Treasury Contract) | multisig proposal + threshold | role-based approvals; confidential receipts via NEAR Business |

The composition's `owner` decides everything else. Upgrading a solo store to a Treasury Contract is an ownership transfer — the storefront itself doesn't change.

## Upgrade / rollback

- Edit composition (swap adapter, add a schema, change theme data) -> `typecheck` -> `publish` a new version. Storefronts pin exact hashes, so a directory or UI pack compiled against an older storefront version keeps working ([WHITEPAPER](../../WHITEPAPER.md) §14, "contract evolution").
- Rollback = republish the previous composition hash. Nothing platform-side to unwind.
- Breaking kernel-contract changes never arrive silently in a patch — majors only (issue 01 rules).

## Timing budget (the 30 minutes)

| Step | Budget |
|---|---|
| Account + `init` | 5 min |
| Compose + configure (default path) | 10 min |
| `typecheck` + `publish` + runtime | 5 min |
| Smoke test + first listing | 10 min |

If any step blows its budget, the pipeline is the bug — fix the pipeline, not the documentation.

## Open questions

- **Custom domains**: paid-tier feature post-MVP (§9.1); wildcard subdomain only for launch (#1232).
- **Hosting tiers/build quotas**: free tier limits per store (build minutes, PGlite size, asset storage) — needs numbers before open listing.
- **Treasury Contract attach flow**: at `init` or as a later ownership transfer? (Affects S8 story sequencing.)
- **CI for sellers**: does the runtime run `typecheck` server-side on publish as defense-in-depth, or is local-only acceptable for MVP? (Recommend: server-side check, same binary.)
