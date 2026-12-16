# Flows: pages, SSE, and the wires between

The purchase is the only flow that touches money, so it gets the most scrutiny. Diagrams are normative for MVP; [ARCHITECTURE](./ARCHITECTURE.md) fixes who may call whom.

## 1. Purchase (happy path)

```mermaid
sequenceDiagram
  actor B as Buyer
  participant UI as checkout-ui
  participant O as orders
  participant I as inventory
  participant P as payment (Intents)
  B->>UI: confirm cart
  UI->>O: initiateOrder(items, referrer?)
  O->>I: reserve(items)
  O->>P: initiate(orderId, amount, splits?)
  P-->>O: intentId + wallet instructions
  O-->>UI: order `pending` + redirect
  B->>P: sign USDC transfer (wallet)
  P-->>O: settled (adapter poll / rail callback)
  O->>I: markSold(items)
  Note over O: event: payment.settled -> state `paid`
  O-->>UI: SSE order:{id} = paid
  UI-->>B: confirmation + order link
```

Failure branches, all typed: adapter refuses (method/chain mismatch) -> order stays `pending`, cart intact; wallet rejection -> `payment.initiated` stays unresolved, auto-cancel is v1; rail settles after reserve timeout -> serialized dispatch resolves it deterministically (one `paid`, refusals for the rest).

## 2. Escalation (agent co-browsing)

```mermaid
sequenceDiagram
  actor B as Buyer
  participant A as Agent (co-browse)
  participant UI as Storefront (WebMCP tools)
  participant O as orders
  A->>UI: create/update cart, initiate checkout
  O-->>A: escalationRequired + signed continueUrl
  Note over O: guard only the buyer can satisfy
  A->>B: hands off (buyer's own browser opens continueUrl)
  B->>UI: completes consent + payment in merchant UI
  B->>O: buyer.confirmed
  Note over O: same event log resumes; no orphaned checkout
  O-->>A: SSE order:{id} = paid (agent stays in the loop)
```

`buyerConfirmable` transitions refuse agent-context dispatches without a confirmation token — that's the typed counterpart of UCP's `consequentialHint`.

## 3. Cancel / refund before fulfillment

```mermaid
sequenceDiagram
  actor B as Buyer
  participant UI as order page
  participant O as orders
  participant P as payment
  participant I as inventory
  B->>UI: cancel order
  UI->>O: cancel(orderId)
  O->>P: refund(intentId, full)
  P-->>O: refunded
  O->>I: release(items)  // back to `available`
  Note over O: state `refunded`; SSE pushes final state
```

Post-fulfillment refunds: seller-initiated only in MVP (buyer disputes are §8-plugin territory, not kernel).

## 4. Seller lists an item

```mermaid
sequenceDiagram
  actor S as Seller
  participant SU as seller-ui
  participant I as inventory
  S->>SU: photos + note (form or agent draft)
  SU->>SU: agent proposes schema-valid draft (S4)
  S->>SU: approve
  SU->>I: createItem(validated StoreItem)
  Note over I: rev++ ; status `available`
  I-->>SU: SSE item:{id} (optional; form reads back)
  Note over I: directory picks it up on next updatedSince poll
```

Agent-proposed drafts are proposals only — publish requires the seller's approved call (multisig proposal in team stores).

## 5. Directory sync loop

```mermaid
sequenceDiagram
  participant R as Registry discovery
  participant D as directory
  participant ST as store (inventory)
  D->>R: query compositions exposing inventory (allowlisted)
  loop each store, every N min
    D->>ST: list({ updatedSince: last_rev })
    alt ok
      ST-->>D: typed items (union decode or CoreOnlyItem)
      D->>D: upsert index, derive facets, clear degraded
    else slow / invalid
      D->>D: mark degraded_until (rest of index unaffected)
    end
  end
```

Availability honesty: index caches with short TTL and displays freshness age; the store's serialized machine is the only double-sell authority ([WHITEPAPER](../../WHITEPAPER.md) §6).

## 6. New store deployment

See [DEPLOY](./DEPLOY.md). Everything above assumes the composition is deployed, discovered, and allowlisted.

## SSE design

**Why SSE, not websockets:** every MVP need is server->client (order transitions, availability changes), it survives proxies, and per-store scale is tiny. One envelope everywhere ([DATA](./DATA.md)): `{ topic, seq, at, type, data }`, `seq` per-topic monotonic, `Last-Event-ID` resume, 15s heartbeats.

| Topic | Producer | Consumers | Auth |
|---|---|---|---|
| `order:{orderId}` | orders machine (post-dispatch hook) | order status page, seller dashboard, co-browsing agent | unguessable `orderId` + status token in the order link |
| `item:{itemId}` | inventory writes | item detail (availability), open carts (re-validate on `reserved`/`sold`) | public |

Rules: SSE is **read-only projection** — it never carries commands; clients re-validate cart contents against `inventory.get` on any `item:*` change; a dropped stream degrades to polling `status` endpoints (same typed shapes). The seller dashboard may multiplex all store topics on one connection behind store auth.

### Open questions (need runtime answers)

- ~~Native SSE?~~ **Resolved at the contract level:** oRPC `eventIterator` routes are native SSE with `lastEventId` resume, and the runtime ships a `MemoryPublisher` recipe with `resumeRetentionSeconds` for serverless resume — the envelope and topics here map onto it directly. Remaining: `MemoryPublisher` is in-process per host instance, so multi-replica paid tiers need a shared pub/sub; single-writer-per-store is fine for MVP.
- Heartbeat/timeout behavior behind the wildcard-cert edge (#1232) — confirm idle timeouts don't kill long-lived streams.
- Seller dashboard multiplexing: one connection vs per-topic — perf trivial at MVP scale, decide by taste when wiring.
