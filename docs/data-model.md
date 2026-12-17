# Data model

The tables that carry the design, and why they look the way they do. A full
ERD is omitted on purpose — each entry is the purpose plus the fields whose
*existence* is a decision.

## Orders freeze their world

An order stores what was true at placement: item names in both languages,
unit prices, selected options with their prices, the winning delivery zone's
name, fee, and time band, and the delivery address as text. Menu edits and
zone edits never rewrite history — live data stays free to change because
orders don't point at it.

**Money is integer piastres everywhere.** Every amount in the database and
inside services is an integer; the only conversion to pounds lives in one
place. Floating money is miserable to debug; a single choke point makes the
"which unit is this?" question unaskable.

**Every order carries an idempotency key.** A double-tap or a flaky network
returns the *same* order, never a second one — the key is unique, checked
before the write, and race-recovered inside the transaction.

**Fees and payment are declared at the schema level.** Payment is cash-only
today — the enum holds exactly one member until a provider exists. The fee
type pre-declares route-based pricing next to the live zone-flat pricing,
so what's real and what's awaited are both visible in the schema.

## History is a table, not a diff

Every status move appends a history row: who moved it, why, an optional
customer-facing message. Milestone timestamps (confirmed at, delivered at)
sit on the order itself. Orders are never deletable — there is no delete
path by design.

## Identity separate from credentials

One table is the person. Another holds login methods — channel, method type,
identifier, unique together — so adding a sign-in method adds a row, not a
migration. Sign-up codes and reset proofs live in their own table with full
lifecycles: expiry, attempt counts, single-use enforcement.

**Sessions are refresh-token families.** Refresh tokens are stored hashed,
grouped per login; every use rotates within the family. Reusing a rotated
token after the grace window revokes the whole family — a stolen token kills
itself.

## Access as data, not code

Roles are rows: bilingual names, an editable permission set, archiveable.
Exactly one built-in role is immutable and grants everything; every other
role is runtime data. A permission profile is separate from the staff
profile — one person can hold different permission bundles on different
branches, because assignments carry their own coverage (one branch, all
branches, or global). Per-person extras exist too: a single grant with a
required reason and duration. There is no deny anywhere — held permissions
union, and "slightly less than an existing role" means creating that new
role, not adding exceptions.

## Delivery: zones, links, tickets, trail

- **Zones** are shared geometry — polygon, fee, time band — reused across
  branches through a link table that carries its own active flag. The same
  area serves two branches without being copied.
- **Tickets** carry one delivery run: driver, state, timestamps. One
  component owns all ticket writes so cancel/reassign/deactivate paths never
  race.
- **Position trail** keeps the driver's reported points, deduplicated to the
  useful ones; the dashboard reads live/stale/lost from freshness, and a
  weekly job rebuilds and prunes it.

## Rewards: an append-only ledger

One wallet per person; every earn, redeem, and refund is an appended row,
unique per order and type — so delayed or replayed events can't double-count.
Points are earned on delivery (deferred, so a refund path always exists) and
redeemed inside the order transaction, so a failed order can't strand a spent
wallet. Order-level changes (discounts, free items) are recorded as
adjustments whose types already reserve a slot for promo codes tomorrow.

## Notifications: message vs channel vs delivery

The message is one row per recipient; each channel attempt (in-app, push,
SMS, email) is a separate row with its own state. See
[`notifications.md`](notifications.md).
