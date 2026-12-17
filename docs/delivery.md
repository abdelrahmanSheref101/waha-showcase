# Delivery

Delivery answers three questions: do we deliver there, who carries it, and
where is it now.

## Coverage: do we deliver there?

Managers draw their branch areas as polygons on a map, each with a fee and a
time band. New areas can't overlap existing ones on the same branch (shared
edges are fine), and the same area can serve several branches without being
copied. Deactivating a zone removes coverage instantly; editing a fee or
time band reprices live coverage at once. Zone names are checked for
near-duplicates at import, and geometry is validated before it ever reaches
the database.

At checkout, the customer's pin is tested against that branch's active areas
in **one spatial query** — a hit returns the fee and time band; a miss says
"not covered" and, when the pin falls in another active branch's area, names
that branch instead of leaving the customer guessing. If overlapping zones
ever match, the cheapest one wins. The fee is never invented client-side.

Code sample → [`../code-samples/postgis-coverage.md`](../code-samples/postgis-coverage.md)

## Assignment: who carries it?

Dispatched orders become delivery tickets. **One component owns all ticket
writes**, so staff cancellation, driver deactivation, and reassignment can't
race each other into a broken state.

- Drivers are assigned with push notifications; reassigning mid-delivery
  swaps the driver without touching the order.
- Closing a ticket — delivered, failed with a reason, cancelled — always
  leaves a trail.
- A run left open expires on its own after a few hours.
- **Stuck tickets are first-class:** an expired run or a released driver
  leaves a ticket that needs action, and staff resolve it deliberately to
  delivered, failed, or cancelled — always with a reason. Nothing gets stuck
  silently.

## Tracking: where is it now?

Drivers share their position roughly once a minute straight from their
phones — a tracking app publishes to a dedicated endpoint with its own
credentials, so the phone, the tracker, and the API are three separate
parties and identity comes only from the token.

The dashboard watches every delivery as **live, stale, or lost**, judged
from freshness, with caching so five-second polling stays cheap. Staff see
the delivery move on the map; the finished trail is kept for review and
pruned weekly.

No map lives on the driver's phone — staff watch positions; drivers just
drive.
