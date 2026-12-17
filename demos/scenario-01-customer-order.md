# 01 — Order to the door (customer, phone)

Captured in a phone-emulated browser. Test customer:
`01234567844` / `SecurePass123`. Branch: Mohandessin (Dokki area).
Order number to follow through scenarios 02-03: `WY-D-000001`

## Steps

- **Step 1 — Login.** Phone + password; refresh keeps the session.
  `<!-- MEDIA: none (implicit) -->`
- **Step 2 — Pick branch, browse EN → AR.** Branch name visible, photos
  loaded, one unavailable dish shown as unavailable, language toggled once.
  `<!-- MEDIA: shot-01-browse.png — menu with AR toggle visible -->`
- **Step 3 — Heart a dish, open favorites.** The dish is in the favorites book.
  `<!-- MEDIA: none -->`
- **Step 4 — Item options.** Open a dish, pick a required option, price updates.
  `<!-- MEDIA: shot-02-options.png — options selected, live price -->`
- **Step 5 — Cart re-check.** Cart shows live price/availability; total is real.
  `<!-- MEDIA: none -->`
- **Step 6 — Pin coverage HIT.** Pin inside Dokki (30.035, 31.2065) → fee 2 EGP + ETA 20-30 returned.
  `<!-- MEDIA: shot-03-hit.png — pin + fee + ETA band in one frame -->`
- **Step 7 — Pin coverage MISS (captured).** Pin at ميدان جهينة, Sheikh Zayed
  while on Mohandessin → app says (one-line, truncated in UI):
  "فرع فرع المهندسين لا يوصّل إلى موقعك، لكن فرع فرع الشيخ زايد يوصّل إليه"
  (Mohandessin doesn't deliver to you, but Sheikh Zayed branch does).
  `<!-- MEDIA: shot-03b-miss.png — miss message + Zayed address (captured) -->`
- **Step 8 — Cash place + double-tap.** Saved/new address, cash, notes → place.
  Double-tap → same order number returns (idempotency).
  `<!-- MEDIA: cast-01-place.mp4 — tap place, number appears, tap again, same number -->
  <!-- MEDIA: shot-04-placed.png — order number + pending status -->`
- **Step 9 — Track.** Orders page polling; leave open for scenario 02 to flip it.
  `<!-- MEDIA: none -->`
- **Step 10 — Cancel edge (note only).** Fresh pending cancels within the
  3-minute window; once confirmed it locks. Text note, no capture.
  `<!-- MEDIA: none -->`
