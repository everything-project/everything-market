# 03: payment contract v0 + reference Intents adapter

Status: needs triage (refund semantics, second adapter).
Spec: [WHITEPAPER.md](../../../WHITEPAPER.md), §4.3, §6, and §8.

The platform's payment artifact is the contract, its docs, and a reference adapter. Settlement stays local to each storefront; each store is the merchant of record and this project is never a party to a sale.

## Contract v0

```ts
type PaymentMethod = {
  id: string
  label: string
  currencies: string[]
  agentUsable: boolean
  supportsSplits: boolean
  supportsAuthCapture: boolean // rail can lock funds (authorize) before capture; false = charge semantics only
}

type PaymentSplit = {
  recipient: string // NEAR account or multisig Treasury Contract (business.near.com)
  amountMinor: number
  role: "seller" | "referrer" | "creator"
}

type PaymentStatus =
  | { state: "pending" }
  | { state: "authorized"; authorizedAt: string; expiresAt: string }
  | { state: "paid"; paidAt: string; capturedMinor: number } // terminal capture; capturedMinor <= amountMinor
  | { state: "voided"; voidedAt: string } // uncaptured locked funds released to the buyer
  | { state: "failed"; reason: string }
  | { state: "refunded"; refundedAt: string }

type InitiateResult = {
  intentId: string
  state: "pending"
  redirectUrl?: string
  agentInstructions?: {
    rail: string
    payload: string
    expiresAt: string
  }
}

type RefundResult =
  | { state: "pending"; refundId: string }
  | { state: "refunded"; refundId: string; refundedAt: string }
  | { state: "failed"; reason: string }

methods() -> PaymentMethod[]
initiate({
  orderId: string
  amountMinor: number
  currency: string
  methodId?: string
  splits?: PaymentSplit[]
}) -> InitiateResult
capture(intentId: string, { amountMinor? }) // full capture when amountMinor omitted; partial captures allowed while authorized
void(intentId: string) // release uncaptured locked funds; typed error on charge-semantics adapters
status(intentId: string) -> PaymentStatus
refund(intentId: string, { amountMinor?: number; reason?: string })
  -> RefundResult
```

- **Zero `unknown` slots.** There is no opaque `authority?: unknown` parameter in v0. Delegated agent payments use concrete typed adapter flows (such as NEAR Intents `agent-connect` wallets with owner-set spending limits), and agent-facing negotiation shapes align with UCP's payment-handler semantics so agents built against the open standard integrate without bespoke work. Further mandate mechanisms enter additively as typed union variants.
- **Programmable royalty splits.** When `orders` supplies `splits` (validated to sum to `amountMinor`), split-capable adapters (`supportsSplits: true`) settle directly into the seller's Treasury Contract, the referring storefront's Treasury Contract, and any creator recipients without platform custody. Adapters that don't support native splits declare `supportsSplits: false` so `orders` refuses split-requiring checkouts cleanly with a typed error.
- **The full lifecycle ships in v0.** `initiate` (authorize) -> `capture` (full or partial, per fulfillment) -> `paid`, with `void` and authorization expiry releasing locked funds to the buyer, and refunds after capture — the discipline that handles price, tax, and inventory racing settlement. Adapters whose rail cannot lock funds declare `supportsAuthCapture: false` and run charge semantics (`initiate` captures immediately); `orders` composes accordingly, and the authorize/capture window on such rails is the store-deployed escrow plugin's job — never the platform's.
- **Escrow stays deferred**, and ships as a store-deployed plugin if a use case ever demands it so the platform never holds buyer funds.

## Conformance is composition-time type checking

Adapters implement the exact same typed contract shape, and the storefront's checkout compiles against whichever adapter is composed. Swapping adapters is a composition edit verified by `bos typecheck`.

## Reference adapter: `payment-intents`

- Settles via NEAR Intents across supported chains and assets; buyers pay through `agent-connect` wallets or standard Intents flows, and proceeds land directly in the merchant's account or confidential NEAR Business (`business.near.com`) multisig Treasury Contract.
- Supports native `PaymentSplit[]` settlement (`supportsSplits: true`) so third-party storefronts and creators receive royalties atomically without a platform intermediary.
- Fastest first adapter because credentials are self-custodied with no per-store processor onboarding.
- A `payments` capability recipe prints the exact typed config the merchant needs (including Treasury Contract recipient address).

## Decisions before implementation

- Does NEAR Intents expose a lock-funds primitive for `supportsAuthCapture: true`, or does the reference adapter ship charge semantics (`supportsAuthCapture: false`) on day one?
- Partial-refund semantics: how do partial refunds interact with settled referral splits and partial captures?
- Dispute state in v0 or v1?
- Second adapter (fiat): which processor, whether it supports destination splits (`supportsSplits`) and authorize/capture (`supportsAuthCapture`), and what its merchant-onboarding flow looks like?

## Acceptance

- [ ] Contract published with full static types (zero `unknown`) and a conformance checklist for adapter authors
- [ ] `payment-intents` passes the checklist; a fixture store completes `initiate -> settle -> paid` (including a multi-recipient `PaymentSplit[]` to seller + referring storefront treasuries) and `refund -> refunded` through the orders machine
- [ ] Lifecycle proven on a fixture adapter: `initiate -> partial capture x2 -> paid` and `initiate -> void -> voided`, with authorization expiry returning funds to the buyer
- [ ] An adapter with `supportsAuthCapture: false` refuses `capture`/`void` with a typed error, and `orders` runs charge semantics end to end against it
- [ ] Journey-based agent evals cover checkout initiation against the fixture store in CI
- [ ] The `payments` recipe lands
- [ ] `bos typecheck` + plugin suite green
