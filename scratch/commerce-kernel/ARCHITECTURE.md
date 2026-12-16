# Architecture: plugins, UIs, and the composition

How an everything.dev storefront app is structured. The kernel contracts are specified in [issues 01–03](./); this doc fixes the plugin/UI layout, the route map, and what each piece is allowed to call.

## Composition manifest (illustrative)

Exact DSL is everything-dev's; the shape is what matters:

```ts
// composition.ts — the whole store is this file + theme data
export default defineComposition({
  owner: "guitarshop.near", // NEAR account or Treasury Contract (business.near.com)
  units: [
    // Kernel (server, oRPC)
    unit("everything.market/inventory@1", {
      schemas: ["everything.market/physical@1", "everything.market/used-guitar@1"],
    }),
    unit("everything.market/orders@1"),
    unit("everything.market/payment-intents@1", {
      config: { treasury: "guitarshop.near", defaultCurrency: "USDC" },
    }),
    // UI plugins (routes + federated components + theme schema)
    unit("everything.market/catalog-ui@1", { mount: ["/catalog", "/items/:id"] }),
    unit("everything.market/checkout-ui@1", { mount: ["/cart", "/checkout", "/orders/:id"] }),
    unit("everything.market/seller-ui@1", { mount: ["/seller"] }),
  ],
  theme: "./theme.json", // schema-typed data edits; no bundle rebuild
})
```

Build output, all derived from this one manifest:

1. **Generated TS clients** — typed oRPC clients for every composed unit, checked by `bos typecheck` (#1498)
2. **Generated `StoreItem` union** — closed discriminated union + Effect Schema validators over the composed schemas
3. **Merged route table** — statically typed `to` paths from every mounted UI plugin
4. **WebMCP tool manifests + UCP capability profile** — emitted from the same contracts (§7; agent-callable by default)

## The rule: one direction of dependencies

```mermaid
flowchart LR
  B["Buyer / Agent browser"] -->|routes| UI["UI plugins<br/>catalog · checkout · seller"]
  UI -->|"typed clients only"| K["Kernel plugins<br/>inventory · orders · payment"]
  O["orders"] -->|pluginsClient| I["inventory"]
  O -->|pluginsClient| P["payment"]
  P -->|settle / refund| T["Treasury (on-rail)"]
  K --- DB["PGlite (per plugin)"]
  UI -.->|"SSE read-only"| SSE["order:… item:… topics"]
```

- **UI never calls `payment` directly.** Checkout UI calls `orders`; `orders` orchestrates `inventory` and `payment`. The only thing that leaves the composition is the buyer's wallet interaction via the adapter's redirect/instructions.
- **UI never writes the DB.** All writes go through typed oRPC procedures guarded by store auth.
- **Kernel plugins never call UI.** State reaches the buyer over SSE topics fed by the machine/event log.

## Plugin anatomy

A plugin is a unit with any of: typed oRPC API, mounted UI routes, exported federated components, a theme schema slice, and (for kernel plugins) its own PGlite database ([DATA](./DATA.md)).

| Plugin | Server surface | UI surface | Notes |
|---|---|---|---|
| `inventory` | `list`, `get` (public), item writes (store auth), `updatedSince` | seller dashboard routes | Generates its union from composed schemas at build time |
| `orders` | checkout initiation, status, cancel/refund, escalation | order status route | House machine; serialized dispatch; idempotent by `eventId` |
| `payment` | `methods/initiate/capture/void/status/refund` | none (wallet redirect lives in checkout UI) | Adapters declare `supportsSplits`, `supportsAuthCapture` |
| `catalog-ui` | — | `/catalog`, `/items/:id`; exports `ProductCard`, `ConditionBadge` | Reads `inventory` public reads + SSE `item:*` |
| `checkout-ui` | — | `/cart`, `/checkout`, `/orders/:id`; exports `BuyButton`, `CartDrawer` | Calls `orders`; renders adapter redirect; subscribes `order:*` |
| `seller-ui` | — | `/seller` (listings + orders dashboard) | Calls item writes + order transitions |

## Route map (MVP)

| Route | Served by | Data |
|---|---|---|
| `/catalog` | catalog-ui | `inventory.list` + facets from composed types/traits |
| `/items/:id` | catalog-ui | `inventory.get`, SSE `item:{id}` for availability |
| `/cart` | checkout-ui | local cart state (client) validated against `inventory.get` |
| `/checkout` | checkout-ui | `orders.initiate` -> adapter redirect -> SSE `order:*` |
| `/orders/:id` | checkout-ui | `orders.status` + SSE `order:{id}`; link carries a status token |
| `/seller` | seller-ui | item CRUD, order dashboard, `RoyaltyPolicy` editor |

## Federated components (typed against the generated union)

```ts
// catalog-ui exports; any composition can mount them
ProductCard({ item: StoreItem, onOpen: (item) => void })
ConditionBadge({ grade: ConditionGrade })            // from SecondHand trait
BuyButton({ itemId: string, referrer?: string })     // dispatches into orders
CartDrawer({ store: CompositionRef })
```

Third-party UI packs compile against the same generated types — a marketplace operator's custom card gets full static typing over `used-guitar@1` fields without touching the seller's store ([WHITEPAPER](../../WHITEPAPER.md) §12).

## Theme data

Schema-typed document per composition: brand colors, font stack, hero copy, store identity. Editable as data (proposable through multisig, no rebuild). Plugin UIs read it through a typed accessor; custom remote modules may ignore it entirely — that's the full-freedom boundary.

**Exposure reality (verified against the runtime source, Dec 2026).** `pluginsClient` calls are in-process router invocations — sibling plugins compose into one host process, so machine-to-machine traffic never touches the network. But the host mounts **every composed plugin's router publicly** at `/api/rpc/{key}` (session middleware resolves callers; procedures receive the resolved context; no mount-level private flag). The mount is public; the procedure is the gate — write procedures enforce the [AUTH](./AUTH.md) matrix from context, machine calls carry an explicit machine context that HTTP callers cannot forge. The host also mounts `/api/mcp` for the composed API, so server-side MCP is free; the WebMCP emission in §7 is the browser-side half.

## Everything-dev dependencies (tracked in everything-dev)

- #1498 typed clients to another composition's deployed contracts
- #1501 discovery query by composed capability (directory finds stores)
- #1232 wildcard certs for `*.everything.market`
- #928 event surface (SSE topic fan-out hangs off this; see [FLOWS](./FLOWS.md) open question)
- First-class schema artifacts + `bos` build-time codegen (types search, additive-only major versions, derived JSON Schema)
- Registry of Marketplaces discovery metadata (indexed schemas + curation policy)

## What is deliberately absent

No shared catalog service, no platform cart, no cross-store checkout session, no server-side sessions for buyers (wallet + order tokens suffice), no CMS. Anything that smells like a platform service gets re-read against §15's non-goals.
