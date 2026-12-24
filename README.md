# Car Level

Camp levelling on a phone using its own motion sensors: the lift needed at each wheel, pitch and roll, and LEVEL
within a set tolerance. Works for any car: enter its wheelbase and track on first open. A home-screen web page that
works offline once opened. Nothing leaves the phone; settings stay in the browser.

1. Open the page in Safari (iPhone) or Chrome (Android). On iPhone: Share > Add to Home Screen, then open it from
   the home-screen icon (it keeps its own settings, separate from Safari).
2. Enter the car's name, wheelbase and track (spec sheet or owner's manual). The phone can sit any way that stays
   put: flat, upright in a dash mount, or leaning. It works out the angle itself when you set camp level.
3. Tap Start and allow motion access.
4. Park where you call level (check with a spirit level), then Settings > Set camp level here.

Levellers: tick everything you carry and pick the main one. Presets: TRED GT Levelling Ramp (up to 110 mm), TRED GT Compact boards (62 / 84 mm), MAXTRAX MKII
(70 mm): makers' heights, so measure the real lift on your car if you can. Add your own with height, length and
how many.

Profiles keep a camp level, levellers and car figures each. Settings > Share sends a code with the
profiles and levellers (not camp levels) to another phone.

Checklists and trip notes (Settings > Checklists and trip notes): tick lists for packing and driving off, trip notes,
export as text. Share one list with another phone as a link or QR code. QR codes: `qrcode.js` by Kazuhiko Arase, MIT
(`LICENSE-qrcode.txt`).

Read-only advice on a screen. Check with a spirit level before you rely on it.

Maths check: `node test_level_core.js`. Fonts: Doto and Space Grotesk, SIL Open Font Licence (see `fonts/`).

Built from the same source as the Prado app (both published together).

Tyre pressures (Settings > Tyre pressures): an air-down guide from your own road pressures, with a 4 psi check. Starting
points from Cooper Tires, 4X4 Australia, Unsealed 4X4 and Tyrepower guides, for light truck tyres. Read-only advice.

Which way to park: when turning the car on the spot would need noticeably less lift, or make your levellers fit, the
level screen says so ("Nose about 45° right"). Side-on to a slope needs the least lift, because a car is narrower than
it is long. Settings > How you sleep (along or across the car) adds head-uphill advice when nothing fits.

Drive (the Level | Drive switch): side slope and up or down while driving, in whole degrees with words. Uses the gyro,
accelerometer and GPS speed (to take the lean of a bend back out). Indication only, about ±1°: it never warns and never
says what's safe. Needs camp level set first.
