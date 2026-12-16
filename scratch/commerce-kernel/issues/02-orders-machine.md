# 02: orders state machine

Status: ready for an agent.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.2 and §6.

The storefront's own state machine, built on the house machine pattern (pure `enabled`/`step` plus serialized `dispatch`/`receive`, tagged errors, `Context.Service`, and a PGlite layer with `acquireRelease`).

## Machine v0

- States: `pending -> paid -> fulfilling -> fulfilled`, with `canceled` and `refunded` branches (`disputed` is v1). Agent-driven checkouts add an `escalation` branch: a guard only the buyer can satisfy emits typed escalation with a signed handoff URL, and the order resumes on the same event log when the storefront's own checkout completes.
- Events (Schema-tagged): `payment.initiated`, `payment.settled`, `item.reserved`, `shipment.scheduled` (tracking optional), `checkout.escalated` (signed `continueUrl` payload), `buyer.confirmed`, `order.canceled`, `order.refunded`.
- Pure core: `step(state, event)` is total and exhaustive; `enabled(state, event)` handles guards. No I/O in the core.
- Serialized dispatch per order (keyed `Semaphore`): append to the event log and project state in one transaction, with idempotent replay by `eventId` (a duplicate `eventId` is a no-op success).
- **Escalation and buyer confirmation (UCP-aligned).** Transitions can be flagged `buyerConfirmable`; agent-facing surfaces must obtain explicit consent before dispatching them (the counterpart of UCP's `consequentialHint`). Guard failures that only the buyer can resolve (payment credentials, store policy, regulated confirmation) return a typed `escalationRequired` result carrying a signed `continueUrl` into the storefront's own checkout; resumption replays the same event log, so no checkout is ever orphaned.
- Tagged errors: `InvalidTransition`, `OrderAlreadyPaid`, `DuplicateEvent`, `OrderNotFound`, `UnauthorizedReferrer`, `SplitUnsupportedByMethod`.
- Referrer attribution and split calculation: checkout accepts an optional typed `referrer?: string` account ID (from a deep link or an embedded federated checkout component). When an item carries a `RoyaltyPolicy`, `orders` checks `allowedReferrers` (if configured), deterministically computes the exact `PaymentSplit[]` (seller treasury remainder, referrer split, and any creator royalties summing exactly to `amountMinor`), and passes those typed splits to `payment.initiate`.
- Typed orchestration through `pluginsClient`: `payment.initiated` reserves the item in `inventory`; `payment.settled` moves the order to `paid` and marks the item `sold`. Fulfillment and shipping behavior checks the item's statically typed `root` (`"physical" | "digital"`) and composed traits (such as `Shippable`) at compile time instead of querying a runtime taxonomy.
- v0 boundaries: webhooks defer to the everything-dev event surface (`#928`); consumers poll `status`. Auto-cancel timers are v1 (they need a scheduled-job home). Store policies (SLAs, cancellation windows, store-level referrer allowlists/blocklists) live in typed plugin configuration outside the contract.

## Non-goals

Payment processing (the `payment` contract's job), cross-store coordination, and refund execution (the payment adapter's job; orders only models the state).

## Acceptance

- [ ] Exhaustive transition-table unit tests (every event x every state)
- [ ] Idempotent replay: dispatching the same `eventId` twice applies one transition
- [ ] Serialized concurrent dispatch: two racing `payment.settled` events produce one `paid` transition and one typed refusal
- [ ] Escalation proven: a buyer-only guard failure yields typed `escalationRequired` + signed `continueUrl`; completing in the storefront resumes the same order idempotently through the event log
- [ ] `buyerConfirmable` transitions are refused from agent-context dispatches without a confirmation token
- [ ] Journey-based agent evals (fixture store, expected dispatch sequences) run in CI beside the unit tests
- [ ] Referrer attribution and deterministic `PaymentSplit[]` calculation (including rounding and `allowedReferrers` enforcement) proven by unit test
- [ ] Orchestration proven with fixture inventory + payment plugins (including compile-time `root` / trait routing)
- [ ] `bos typecheck` + plugin suite green
