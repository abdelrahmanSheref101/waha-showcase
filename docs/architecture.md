# Architecture

One page on how the system fits: three frontends, one API, one database.

## System map

![System architecture](diagrams/system-architecture-diagram.svg)

## Three frontends, one API

- **Customer web** talks through a server-side relay. The browser holds only
  cookies; the relay holds tokens and translates them on every call. Tokens
  never touch browser code, and a future mobile app can consume the API
  directly without changing the backend.
- **Staff dashboard** talks direct. Staff are trusted, and the dashboard is
  desktop-first and browser-heavy — an extra translation layer would add
  nothing to that flow.
- **Driver app** is an installable, phone-light PWA. Every backend call runs
  server-side, so nothing sensitive lives in the phone's browser storage;
  the phone only receives push and reports position.

All three hit the same API and the same database, each applying the same
session rules in its own way — see
[`auth-and-security.md`](auth-and-security.md).

## Inside the API

About seventeen focused areas: menu and branches, ordering with frozen
prices, delivery (zones, assignments, live tracking), rewards with tiers,
staff and invitations, notifications, content, media. One database, one
persistence layer, no per-domain repository sprawl.

- **Side effects hang off events.** When an order changes state, the order
  core announces it and moves on; notifications and rewards subscribe.
  Swapping the in-process bus for a real queue is configuration, not a
  rewrite.
- **Time-based work hangs off schedules.** Pending orders expire every 20
  minutes, "most ordered" suggestions recompute nightly, cleanup runs weekly.
  The scheduler owns timing only; business logic stays inside its own area.
- **Maps render from self-hosted tiles.** Egypt vector tiles and a bilingual
  style are built once, uploaded to object storage, and fetched by the
  dashboard — no third-party map billing per view.
- **Messages fan out over channels.** One notification core dispatches to
  in-app inbox, web push, SMS, and email — see
  [`notifications.md`](notifications.md).

## Points beyond this page

- Data model whys → [`data-model.md`](data-model.md)
- Identity, sessions, access → [`auth-and-security.md`](auth-and-security.md)
- Ordering flows & state machine → [`order-lifecycle.md`](order-lifecycle.md)
- Delivery: coverage, assignment, tracking → [`delivery.md`](delivery.md)
- Decision log → [`decisions.md`](decisions.md)
