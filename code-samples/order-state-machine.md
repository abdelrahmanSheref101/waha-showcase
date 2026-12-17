# Order state machine

The whole transition map as one pure function. Every mover — customer app,
staff dashboard, driver app, automatic expiry — asks the same map, so no
path can invent a transition.

```ts
const ORDER_TRANSITIONS: Record<OrderStatus, OrderStatus[]> = {
  PENDING:          ["CONFIRMED", "REJECTED", "CANCELLED"],
  CONFIRMED:        ["PREPARING", "REJECTED", "CANCELLED"],
  // Kitchen handoff: driver pickup only accepts READY orders — the plate
  // must be marked ready before it can leave.
  PREPARING:        ["READY_FOR_PICKUP", "REJECTED", "CANCELLED"],
  READY_FOR_PICKUP: ["OUT_FOR_DELIVERY", "PREPARING", "REJECTED", "CANCELLED"],
  OUT_FOR_DELIVERY: ["DELIVERED", "FAILED", "CANCELLED"],
  // FAILED recovery: recook, or straight back out for redelivery.
  FAILED:           ["PREPARING", "OUT_FOR_DELIVERY", "CANCELLED"],
  DELIVERED: [],    // terminal
  CANCELLED: [],    // terminal
  REJECTED: [],     // terminal
};

export function canTransition(from: OrderStatus, to: OrderStatus): boolean {
  return ORDER_TRANSITIONS[from]?.includes(to) ?? false;
}
```

**Why it matters:** no skipping steps, finished orders freeze, and a failed
delivery recovers through the map — never around it. The check is pure and
cheap, so it runs identically at every call site; each executed move also
stamps its timestamp and appends a history row in the same transaction.

*Proven by:* `test/staff-orders.e2e-spec.ts` (kitchen walk, skip/backward
moves 422, finished frozen) and `test/customer-orders.e2e-spec.ts`
(cancel window edges).
