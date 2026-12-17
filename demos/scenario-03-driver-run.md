# 03 — The driver's run (driver PWA, real phone)

**OWNER CAPTURE — real phone, not emulated.** Driver login:
`+201234567895` / `SecurePass123`. Do this on the phone you installed the
driver PWA on, after scenario 02 assigns the ticket.
Driver captures (push, tracking, delivery) taken on orders `WY-D-000003`
(delivered Dec 17 18:18) and `WY-D-000001` (delivered Dec 17 18:31, after
FAILED recovery). Stuck demo captured on `WY-D-000004`: driver picked up,
was released mid-delivery (ticket RELEASED, order OUT_FOR_DELIVERY), then
staff resolved it FAILED with a reason.

Drop finished media straight into [`../screenshots/`](../screenshots/) with
the exact filenames below.

## Phone setup (once)

1. Open the driver PWA (`http://<your-lan-ip>:3002`) and Add to Home Screen.
2. Log in as the driver above; allow **notifications** and **location**.
3. Enable push on the notifications screen so tickets arrive as pushes.
4. **OwnTracks ≥2.6.0 only:** in OwnTracks open ☰ → Preferences →
   Remote Control → enable **Allow external configuration** (accept the
   warning). Without this, importing our config fails with
   "External configuration loading is disabled".
5. Keep OwnTracks/location sharing on (one-tap config link in the app).

## Steps — capture exactly these

- **Step 1 — Ticket arrives.**
  Wait for the push after staff dispatch, open the app to the ticket queue.
  `<!-- MEDIA: shot-09-ticket.png — push/ticket visible, urgent flag, order number readable -->`
- **Step 2 — Accept → pickup.** (screen-record START)
  Tap accept, then pickup — order flips to out-for-delivery.
  `<!-- MEDIA: cast-03-driver.mp4 START — accept → pickup (~60s) -->`
- **Step 3 — Position streams.** Walk/drive a short loop with sharing on.
  `<!-- MEDIA: shot-10-position.png — position screen with fresh timestamp -->`
- **Step 4 — Deliver.** (screen-record KEEP ROLLING)
  Tap deliver → delivered confirmation on phone.
  `<!-- MEDIA: cast-03-driver.mp4 tail — deliver tap to confirmation -->`
- **Step 5 — Inbox read.** Mark the delivered notification read.
  `<!-- MEDIA: none (text note) -->`
- **Step 6 — Fail path (second ticket, optional).** Fail with a reason.
  `<!-- MEDIA: none (text note) -->`
- **Step 7 — Stuck ticket (captured).** Driver picked up `WY-D-000004`, then
  was released mid-delivery (ticket RELEASED, order OUT_FOR_DELIVERY).
  `<!-- MEDIA: shot-11-stuck.png — needs-action list: WY-D-000004 • RELEASED + resolve button (captured) -->
  <!-- MEDIA: shot-07-map.png — live map with LIVE • 0m trail before release (captured) -->`
- **Step 8 — Resolve + swap notes (text only).** Staff resolves stuck with a
  reason; mid-delivery reassign moves only the ticket, not the order.
  `<!-- MEDIA: none -->`

## Recording tips

Native screen recorder, portrait, 1080p if available. No audio needed.
Order/ticket number must be readable in every screenshot.
