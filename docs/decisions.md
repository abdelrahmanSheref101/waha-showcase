# Decisions

How it was built, what it costs, and why it's shaped this way. Each entry is
the decision plus its why — and, where it matters, what was rejected.

## Transport & sessions

- **Customer goes through a relay, staff go direct, driver stays
  server-side.** The customer browser holds only cookies — tokens never
  touch browser code. Staff are trusted and desktop-heavy, so a relay adds
  nothing there. Driver phones stay light: nothing sensitive in browser
  storage. Rejected: forcing one transport pattern across three very
  different clients.
- **Same-origin rewrites keep the backend origin out of the browser.** The
  dashboard calls its own `/api/*`, which is rewritten server-side to the
  real API. Kills CORS surface and hides the backend host. Rejected: the
  browser calling the backend URL directly.
- **One session policy on all three apps.** Short-lived access, refresh that
  rotates on every use inside token families, one refresh path per app,
  parallel refreshes sharing one request, tab races settled by a short
  grace. A dead session clears to login; a bad network shows "unavailable"
  and never logs anyone out. Rejected: each app inventing its own session
  behavior.
- **Refresh tokens stateful and hashed simply; passwords and OTPs hashed
  slowly.** Reuse detection needs server-side state, so rotation can't be
  fully stateless. Long random tokens don't benefit from slow hashes —
  low-entropy secrets do, so argon2 stays for passwords and codes only.
  Rejected: stateless-only rotation, or one slow hash for everything.
- **Grace for races, family revoke for theft.** Two tabs refreshing at once
  finish in milliseconds — a reused token within the grace window gets a
  sibling pair, not a logout. Reuse after the window means theft: the whole
  family dies and it writes an audit row. Rejected: instant revoke on any
  reuse (would log out legitimate tab races).
- **No auth framework migration.** The auth was hand-built early — back
  then, popular frameworks didn't support phone-as-identifier + password
  login. Today the reasons are simpler: the flows (OTP, proofs,
  invitations, deactivation lockout) already fit the existing code, and
  adopting a framework now buys nothing the client would pay for. Framed as
  a deliberate upgrade left for the client. Rejected: spending development
  and fees on a migration with no current payoff.

## Access control

- **Roles are data; permissions are not.** Admins create any role at runtime
  and scope it per branch, all branches, or global — but permissions come
  from a fixed catalog; roles only bundle them. A few sensitive keys (role
  management, access assignment, incident management) exist only inside the
  built-in role. Why: the org chart stays flexible while the grantable
  vocabulary stays under engineering control. Rejected: hardcoded role
  constants, or admins inventing permissions.
- **No deny rules — held permissions union.** Adding deny would create
  headaches in every service-layer permission check: with multiple roles and
  per-branch assignments, a deny from one source would conflict with grants
  from another, and every check becomes "resolve the conflicts first."
  Overlaps still exist in this design — a manager of two branches holds
  `orders.update` twice — but they can't conflict, they just union. If a
  role needs slightly less than an existing one, you create that new role.
  This mirrors what production systems with complex permission models settle
  on after their own investigations: grants union, deny becomes data-model
  complexity with little real-world payoff.
- **Access is rebuilt live on every request.** Revoking an assignment
  applies on the very next request — no stale claims riding inside tokens.
  Rejected: baking roles into long-lived JWTs.
- **Escalation blocked, last admin sticky.** Nobody can grant permissions
  they don't hold themselves at that scope; nobody edits their own access;
  the last super-admin can't demote or deactivate themselves. Rejected:
  trusting the UI to hide dangerous buttons.
- **Corrupt rows fail closed.** A branch-scoped key stored with the wrong
  coverage grants nothing — it never silently becomes global. Unknown
  catalog keys are ignored and reported. Why: a bug in role data should
  cost access, not leak it.

## Ordering

- **The orders flow keeps its core thin.** Status moves are pure map checks;
  every mover — customer, staff, driver, expiry job — asks the same map. No
  skipping steps, finished orders freeze, failed deliveries recover through
  the map, never around it. Side effects subscribe to events; the order core
  doesn't know they exist. Rejected: per-caller `if` chains that drift.
- **Quote and placement share the same checks — one pipeline, two modes.**
  The pipeline was refactored to improve its design; behavior didn't change:
  the price you saw at checkout is the price you're charged, because both
  the dry-run quote and the real placement run the same validation and
  pricing steps. Rejected: separate quoting code (they drift).
- **Idempotent ordering, with an example.** Every placement carries an
  idempotency key. A customer double-taps "place" — same key, same order,
  never a second charge. The network retries a lost response — same key,
  the server returns the original order instead of creating a twin. The key
  is unique, pre-checked, and race-recovered inside the transaction, so the
  guarantee holds under concurrency, not just the happy path. Rejected:
  dedupe that only works when nothing races.
- **Snapshots, not joins on history.** Orders freeze names (both languages),
  prices, zone fee, ETA, and address text at placement. Menu edits and zone
  edits never rewrite completed orders — history stays immutable because it
  doesn't point at live data.
- **Money is integer piastres, converted in exactly one place.** Floating
  money debugs badly; a single choke point makes "which unit is this?"
  unaskable. Rejected: floats, or converting wherever convenient.
- **Cash-only, declared at the schema — with a gateway later.** The payment
  enum holds exactly one member today. Online payment isn't forgotten: a
  proper gateway integration is planned, and the schema will grow a member
  then — the type system says what's real now and what's coming, instead of
  both being folklore. The fee type pre-declares route-based pricing next to
  the live zone-flat pricing for the same reason.
- **Rewards as an append-only ledger.** Points are earned on delivery
  (deferred, so a refund path always exists), redeemed inside the order
  transaction, unique rows per order and type so replayed events can't
  double-count. The adjustment table already reserves a promo-code slot for
  tomorrow.

## Delivery

- **Tickets have one writer.** Assignment, reassignment, cancellation, and
  driver deactivation all route through one component, as designed in the
  backend delivery work. Delivery paths can't race each other into a broken
  state — the single writer serializes every change to a ticket.
- **Stuck tickets are first-class; expiry is automatic.** An open run
  expires after a few hours on its own; expired or released tickets queue as
  needs-action and are resolved deliberately — delivered, failed, or
  cancelled, always with a reason. Rejected: a cron silently closing runs
  without a human decision.
- **Coverage in one spatial query, cheapest wins as a deliberate product
  choice.** New zones can't overlap on the same branch (shared edges are
  fine), but if overlapping matches ever occur, the cheapest zone wins — a
  cheaper delivery fee is always better for the customer, so the tiebreak
  points that way on purpose. A miss names the covering branch when the pin
  falls in another active branch's area, instead of a bare no. The geometry
  column carries a spatial index, so this stays an index probe on every
  checkout.
- **Tracking identity comes from the token only.** Phone, tracker app, and
  API are three separate parties; positions are judged live/stale/lost from
  freshness. Rejected: trusting a client-sent driver id (spoofable).

## Notifications

- **Notifications are rows, not toasts.** The message is one row per
  recipient; each channel attempt is a separate row with its own state and
  retries. Badges are written in the same transaction as the business
  change, so the first poll already shows them; replays deduplicate by key.
  A send failure strands recoverably instead of killing anything downstream.
  Rejected: fire-and-forget toasts with no record.
- **Info vs action-needed; targeted vs fanned-out.** Info is read-and-done;
  action-needed stays lit on the badge until the work is handled. Targeted
  reaches one named person; a fan-out reaches everyone on duty at that
  branch — and resolving clears the whole group at once. The built-in admin
  is deliberately excluded from fan-outs: the badge is a worker signal, not
  an everything-bell. Rejected: one bell for everything.
- **Push where it pays; polling for the rest.** Driver push is real web push
  (per-device subscriptions, dead ones cleaned on send). Inboxes and order
  tracking poll on short intervals — volumes are tiny and the apps stay
  stateless per request.

## Cross-cutting

- **Providers are swappable, with safe fallbacks.** SMS (three implemented
  senders + console fallback), email (dev/test lanes), event bus
  (in-process today, real queue via env var), media/CDN — all behind small
  interfaces. A bad provider config degrades loudly; boot never crashes on a
  missing credential. Rejected: wiring one concrete provider into services.
- **Media uploads get their own endpoints.** Entity writes never accept
  files; each media-owning entity gets a dedicated media controller.
  Rejected: mixed multipart PATCH payloads.
- **Admin maps render locally, then upload.** Egypt vector tiles and a
  bilingual style are built locally and uploaded to object storage; the
  dashboard fetches style + tiles from there. No per-view third-party map
  billing.
- **Email is the developer-alert lane, not a customer lane.** Error reports
  reach the developer without spending customer SMS credit; repeat incidents
  dedupe per fingerprint so alerts stay signal.
- **Cron owns timing, domains own work.** Re-entrancy flags per job, Cairo
  timezone, per-task isolation — a nightly recompute can't starve the
  20-minute expiry tick. Rejected: business logic inside the scheduler.
- **Audit is atomic and redacted.** Sensitive writes record audit rows in
  the same transaction (a trail that can drift from its write isn't an
  audit); captured payloads pass a redaction layer; denied attempts log
  separately.
- **Bottlenecks declared, not implied.** Two branches, in-process event bus,
  single messaging instance — no infrastructure the current scale doesn't
  pay for, with the swap paths already built and priced.

## Explicitly out

Online payment for now (gateway planned) · guest checkout · delivery outside
branch zones · dine-in or reservation management.

## Queued (candidates, not commitments)

Promo codes (the schema slot already exists) · daily check-in prompt ·
server-sent customer notifications · WhatsApp order notifier · auth framework
migration (left as a client upgrade).
