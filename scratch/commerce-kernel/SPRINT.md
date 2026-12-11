# commerce kernel — scratch issues

Everything commerce lives in this project, not in everything-dev. Spec: [WHITEPAPER.md](../../WHITEPAPER.md) (repo root).

Framework dependencies tracked in everything-project/everything-dev: #1498 (typed clients to another composition's deployed contracts), #1501 (discovery query by composed capability), #1232 (wildcard certs for `*.everything.market`).

| Issue | What | Ready for |
|---|---|---|
| [01-inventory-contract](./issues/01-inventory-contract.md) | inventory contract v0 — items reference published types; roots are the market's behavioral vocabulary | agent (after the types registry + index exist in everything-dev — mechanism is an **open decision**, see decision log) |
| [02-orders-machine](./issues/02-orders-machine.md) | orders state machine — the house machine pattern | agent |
| [03-payment-contract](./issues/03-payment-contract.md) | payment contract v0 + Intents reference adapter | triage (refund semantics, second adapter) |
| [04-storefront-recipe](./issues/04-storefront-recipe.md) | storefront starter composition composing the kernel | triage (depends on 01–03) |

## Decision log

- **No `kind` field.** Classification is the published types registry: every item references a type; roots (`physical`, `digital`) are few, governed, and published in this project; subtypes are distributed freely; a `generic` catch-all keeps casual listing friction-free. Behavior (fulfillment, shipping) keys on type ancestry, not on an enum.
- **No take rate.** Checkout is store-local; the directory is a reader. Revenue: hosting tiers, directory placement, merchant agent tooling.
- **Escrow deferred**, and store-deployed if it ever lands. The platform never holds buyer funds.
- **Open decision — how data types are published.** Candidates: (a) plugin-declared `dataTypes` + a registry resolution index (current lean, **not settled**); (b) types as first-class registry documents; (c) types as plugins. The standards survey (JSON-LD, Google taxonomy, Shopify metafields, ERC-721 trait bags) and the trade-offs live in the sprint conversation; the inventory ticket (01) depends on this — do not build until decided.
