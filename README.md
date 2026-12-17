# Wahat Elyemen — Online Ordering System

Online ordering for **Wahat Elyemen**, a two-branch Yemeni restaurant in
Egypt. Built end-to-end as a paid freelance engagement — one developer: a
customer web app, a staff dashboard, a driver app, and the API behind them.
Currently in the user-testing phase ahead of live deployment.

Customers pick a branch, browse its menu, check delivery coverage by dropping
a pin, pay cash, and track the order to the door. Staff run the branches from
the dashboard — orders, menu, delivery zones, rewards, staff. Drivers run
deliveries from their phones: tickets arrive with push, position streams in,
and staff watch every delivery move on a live map.

<table>
  <tr>
    <td><img src="screenshots/shot-01-browse.png" width="170" alt="Customer app — Arabic menu"></td>
    <td><img src="screenshots/shot-06-board.png" width="380" alt="Staff dashboard — orders board"></td>
    <td><img src="screenshots/shot-09-ticket.png" width="170" alt="Driver app — ticket with push notification"></td>
  </tr>
  <tr>
    <td align="center"><a href="demos/scenario-01-customer-order.md">Customer order</a></td>
    <td align="center"><a href="demos/scenario-02-staff-branch.md">Staff running a branch</a></td>
    <td align="center"><a href="demos/scenario-03-driver-run.md">Driver's run</a></td>
  </tr>
</table>

## Live

Live walkthrough on request (screen-share). The screenshots and screencasts
below follow real scenarios, not random screens.

## Architecture

See [`docs/architecture.md`](docs/architecture.md) for the system map and
diagram — three frontends, one API, one database.

## Stack

NestJS · Prisma · PostgreSQL + PostGIS · Next.js · React Admin · Tailwind CSS ·
shadcn/ui · PWA (service worker + web push) · MapLibre on self-hosted vector
tiles · Docker · GitHub Actions · Jest/Supertest e2e

## Scenario gallery

Full step-by-step scripts + media in [`demos/`](demos/README.md):

| # | Scenario | What it shows |
|---|---|---|
| 1 | [Order to the door](demos/scenario-01-customer-order.md) | browse → item options → pin coverage check → cash → place → track |
| 2 | [Running a branch](demos/scenario-02-staff-branch.md) | pending → confirm → prepare → dispatch → live map, plus a rejection with a reason |
| 3 | [The driver's run](demos/scenario-03-driver-run.md) | push → accept ticket → share position → deliver (or fail) → staff resolve a stuck ticket |

## Repo map

```
README.md                  ← you are here
docs/
  architecture.md          ← system map, three frontends, one API
  data-model.md            ← the models that carry the design
  auth-and-security.md     ← identity, sessions, access control
  order-lifecycle.md       ← customer + staff flows, state machine, rewards
  delivery.md              ← coverage, assignments, tracking
  notifications.md         ← inbox model, badges, channels
  decisions.md             ← decision log + rejected alternatives
code-samples/
  single-flight-refresh.md ← parallel 401s share one token rotation
  casl-abilities.md        ← permission keys → enforced rules
  postgis-coverage.md      ← point-in-polygon coverage in one query
  order-state-machine.md   ← the transition map and its enforcement
demos/                     ← scenario scripts (01 customer, 02 staff, 03 driver)
screenshots/               ← scenario captures (see gallery above)
```
