# Notifications

A notification is the message. How it travels, and whether it arrived, are
separate records from the message itself.

## Two flavors

- **Info** — read it and it's done: "your order was confirmed".
- **Action needed** — reading marks it *seen*, but it stays lit on the badge
  until the work is done: a new order, an assigned ticket. Resolving the
  work clears it for everyone it reached — opening it is not the same as
  handling it.

## Two reaches

- **Targeted** — one named person: your order was confirmed, your ticket was
  assigned.
- **Fanned out** — one event to everyone on duty at that branch: a new order
  lights the badge of every order-taker there. Other branches see nothing,
  and read-only viewers get nothing — the badge is a worker signal, not an
  everything-bell. Confirming the order resolves the whole fan-out at once,
  even for people who never opened it.

Badges are written in the same transaction as the business change, so the
first poll already shows them — no race where the badge lags the board.
Replays and re-runs deduplicate by key, so an event processed twice lights
the badge once.

## Channels underneath

Each message fans out to channels — in-app inbox, web push, SMS, email — and
each channel attempt is its own row with its own pending / sent / failed
state and retries. A send failure strands recoverably and never kills
anything downstream; a bad provider configuration degrades loudly instead of
crashing boot.

**Push is real web push:** the driver app subscribes per device; dead
subscriptions are cleaned up on send. What the user sees as a badge is
simply the unread count of their inbox — mark one read, mark all read, and
resolved rows stay listed for history. Old finished notifications purge on a
schedule so the inbox stays clean without losing what's pending.

Today the apps poll their inboxes; the design keeps the door open for
server-sent updates later without rewriting any caller.
