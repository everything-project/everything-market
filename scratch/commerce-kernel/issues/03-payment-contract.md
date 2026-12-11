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
}

type PaymentSplit = {
  recipient: string // NEAR account or multisig Treasury Contract (business.near.com)
  amountMinor: number
  role: "seller" | "referrer" | "creator"
}

type PaymentStatus =
  | { state: "pending" }
  | { state: "paid"; paidAt: string }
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
status(intentId: string) -> PaymentStatus
refund(intentId: string, { amountMinor?: number; reason?: string })
  -> RefundResult
```

- **Zero `unknown` slots.** There is no opaque `authority?: unknown` parameter in v0. Delegated agent payments use concrete typed adapter flows (such as NEAR Intents `agent-connect` wallets with owner-set spending limits). If cross-rail mandate standards settle later, they enter additively as typed union variants.
- **Programmable royalty splits.** When `orders` supplies `splits` (validated to sum to `amountMinor`), split-capable adapters (`supportsSplits: true`) settle directly into the seller's Treasury Contract, the referring storefront's Treasury Contract, and any creator recipients without platform custody. Adapters that don't support native splits declare `supportsSplits: false` so `orders` refuses split-requiring checkouts cleanly with a typed error.
- **Refund and failure states ship in v0.** Post-payment edge cases are where real stores break.
- **Escrow stays deferred**, and ships as a store-deployed plugin if a use case ever demands it so the platform never holds buyer funds.

## Conformance is composition-time type checking

Adapters implement the exact same typed contract shape, and the storefront's checkout compiles against whichever adapter is composed. Swapping adapters is a composition edit verified by `bos typecheck`.

## Reference adapter: `payment-intents`

- Settles via NEAR Intents across supported chains and assets; buyers pay through `agent-connect` wallets or standard Intents flows, and proceeds land directly in the merchant's account or confidential NEAR Business (`business.near.com`) multisig Treasury Contract.
- Supports native `PaymentSplit[]` settlement (`supportsSplits: true`) so third-party storefronts and creators receive royalties atomically without a platform intermediary.
- Fastest first adapter because credentials are self-custodied with no per-store processor onboarding.
- A `payments` capability recipe prints the exact typed config the merchant needs (including Treasury Contract recipient address).

## Decisions before implementation

- Refund semantics in v0: full refunds only, or partial refunds too (and how refunds interact with settled referral splits)?
- Dispute state in v0 or v1?
- Second adapter (fiat): which processor, whether it supports destination splits (`supportsSplits`), and what its merchant-onboarding flow looks like?

## Acceptance

- [ ] Contract published with full static types (zero `unknown`) and a conformance checklist for adapter authors
- [ ] `payment-intents` passes the checklist; a fixture store completes `initiate -> settle -> paid` (including a multi-recipient `PaymentSplit[]` to seller + referring storefront treasuries) and `refund -> refunded` through the orders machine
- [ ] The `payments` recipe lands
- [ ] `bos typecheck` + plugin suite green
