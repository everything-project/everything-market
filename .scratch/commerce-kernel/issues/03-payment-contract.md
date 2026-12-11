# 03 — payment contract v0 + the reference Intents adapter

Status: needs triage (refund semantics, second adapter).
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.3.

The platform's payment artifact is the contract, its docs, and a reference adapter — never settlement. Each store is the merchant of record; this project is not a party to any sale.

## Contract v0

```ts
methods() → Array<{ id, label, currencies: string[], agentUsable: boolean }>
initiate({ orderId, amount, currency, methodId?, authority?: unknown })
  → { intentId, state: "pending", redirectUrl?, agentInstructions? }
status(intentId) → { state: "pending" | "paid" | "failed" | "refunded", paidAt? }
refund(intentId, { amount?, reason? }) → { state }
```

- `authority` stays opaque in v0 — the slot for delegated-agents mandates (Intents wallets today; fiat mandates when they standardize).
- Refund and dispute/cancel states are **v0**, even though escrow is not: the afterlife of a payment is where stores die.
- **Escrow is deferred**, and store-deployed if it ever lands — this project never holds buyer funds.

## Conformance is composition-time type checking

Adapters implement the same contract shape; the storefront's checkout compiles against *whatever* adapter is composed. Swapping adapters is a composition edit, not a runtime gamble.

## The reference adapter: `payment-intents`

- NEAR Intents settlement; buyer pays via `agent-connect` wallets or any Intents flow; merchant receives directly.
- Cheapest first adapter because credentials are self-custodied — no per-store processor onboarding.
- A `payments` capability recipe prints exactly what the merchant must configure.

## Decisions before implementation

- Refund semantics v0: full only, or partial?
- Dispute state in v0 or v1?
- The second adapter (fiat) — which processor, and its merchant-onboarding story.

## Acceptance

- [ ] Contract published with types; conformance checklist documented for adapter authors
- [ ] `payment-intents` passes the checklist; a fixture store completes initiate → settle → `paid` and refund → `refunded` through the orders machine
- [ ] The `payments` recipe lands
