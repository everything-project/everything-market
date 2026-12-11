# 02: orders state machine

Status: ready for an agent.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.2 and §6.

The storefront's own state machine, built on the house machine pattern (pure `enabled`/`step` plus serialized `dispatch`/`receive`, tagged errors, `Context.Service`, and a PGlite layer with `acquireRelease`).

## Machine v0

- States: `pending -> paid -> fulfilling -> fulfilled`, with `canceled` and `refunded` branches (`disputed` is v1).
- Events (Schema-tagged): `payment.initiated`, `payment.settled`, `item.reserved`, `shipment.scheduled` (tracking optional), `order.canceled`, `order.refunded`.
- Pure core: `step(state, event)` is total and exhaustive; `enabled(state, event)` handles guards. No I/O in the core.
- Serialized dispatch per order (keyed `Semaphore`): append to the event log and project state in one transaction, with idempotent replay by `eventId` (a duplicate `eventId` is a no-op success).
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
- [ ] Referrer attribution and deterministic `PaymentSplit[]` calculation (including rounding and `allowedReferrers` enforcement) proven by unit test
- [ ] Orchestration proven with fixture inventory + payment plugins (including compile-time `root` / trait routing)
- [ ] `bos typecheck` + plugin suite green
