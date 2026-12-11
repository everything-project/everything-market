# 02 — orders: the state machine

Status: ready for an agent.
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.2.

The storefront's own state machine, on the house machine pattern (pure `enabled`/`step` + serialized `dispatch`/`receive`, tagged errors, `Context.Service`, PGlite layer with `acquireRelease`).

## Machine v0

- **States**: `pending → paid → fulfilling → fulfilled`, with `canceled` and `refunded` branches (`disputed` is v1).
- **Events** (Schema-tagged): `payment.initiated`, `payment.settled`, `item.reserved`, `shipment.scheduled` (tracking optional), `order.canceled`, `order.refunded`.
- **Pure core**: `step(state, event)` total and exhaustive; `enabled(state, event)` guards. No I/O in the core.
- **Serialized dispatch** per order (keyed `Semaphore`): append to the event log + project state in one transaction; idempotent replay by `eventId` (duplicate is a no-op success).
- **Tagged errors**: `InvalidTransition`, `OrderAlreadyPaid`, `DuplicateEvent`, `OrderNotFound`.
- **Orchestration** through `pluginsClient`: `payment.initiated` → inventory `reserved`; `payment.settled` → order `paid`, item `sold`.
- **v0 boundaries**: webhooks defer to the everything-dev event surface (#928); consumers poll `status`. Auto-cancel timers are v1 (they need a scheduled-job home). Policy (SLAs, windows) is plugin configuration, not contract.

## Non-goals

Payment processing (the `payment` contract's job), cross-store anything, refunds execution (the adapter's job — orders models the state).

## Acceptance

- [ ] Exhaustive transition-table unit tests (every event × every state)
- [ ] Idempotent replay: same `eventId` twice is one transition
- [ ] Serialized concurrent dispatch: two racing `payment.settled` produce one `paid`, one refusal
- [ ] Orchestration proven with fixture inventory + payment plugins
- [ ] `bos typecheck` + plugin suite green
