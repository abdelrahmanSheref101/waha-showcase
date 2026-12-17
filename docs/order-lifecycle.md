# Order lifecycle

## States, and why they can't be skipped

`pending → confirmed → preparing → (ready for pickup | out for delivery) →
delivered`, with rejected / cancelled / failed exits from the early states.
No skipping steps. Finished orders freeze. A failed delivery can recover —
back to preparing for a recook, or straight back out for a redelivery — but
always through the map, never around it.

The map is a pure check used by *every* mover: the customer app, the staff
dashboard, the driver app, and the automatic expiry job all ask the same
question, so no path can invent a transition. Every move stamps its
timestamp and appends a history row — who moved it, why, and an optional
customer-facing message. Rejections and cancellations always carry a reason.
Orders are never deletable; there is no delete route by design.

## Customer flow

1. **Pick a branch** — menu, prices, and delivery all follow that branch.
2. **Browse** — dishes with photos, searchable in Arabic and English;
   unavailable dishes show as unavailable instead of hiding.
3. **Heart dishes** — favorites per branch, revisitable on a favorites page.
4. **Cart** — re-checks prices and availability live, so the checkout total
   is the real total.
5. **Delivery check** — drop a pin; the answer is deliverable or not, with
   the fee and time band. See [`delivery.md`](delivery.md).
6. **Place** — cash on delivery, one tap. A duplicate submit returns the
   *same* order, never a second one.
7. **Track** — the orders page polls every few seconds, so a staff action
   surfaces to the customer in seconds. Orders carry a friendly number
   (e.g. `WE-3F8A21`).

**Cancel window:** a fresh pending order can still be cancelled — a strict
three-minute edge, then the order is locked and only staff can act.

## Staff flow

Operators see their branches' boards and move orders in order: confirm
(with an optional kitchen ticket reference, unique), prepare, then dispatch
to a driver or mark ready for counter pickup — customers collect at the
counter instead of waiting for delivery. Views are scoped: an operator sees
only their assigned branches, and viewing an order never marks it read for
others.

## Rewards

Delivered orders earn points; cancelled or rejected orders give spent points
back. Earning is deferred to delivery so a refund path always exists. At
checkout, points buy discounts, fee cover, or free dishes — free items flow
through the same pricing machinery as normal items, just flagged as
complimentary. Redemption is confirmed *inside* the order transaction, so a
failed order can't strand a spent wallet. The ledger is append-only with
unique rows per order and type, so delayed or replayed events can't
double-count.

## Housekeeping

Pending orders expire automatically on a 20-minute schedule, and cheap reads
piggyback the same path so a stale order can't look confirmable. Nightly
suggestions and weekly cleanup are independent jobs that can't starve the
expiry tick.

Code sample → [`../code-samples/order-state-machine.md`](../code-samples/order-state-machine.md)
