# QR Cards — Design

## Why
Guests should find instructions right where they need them. A laminated card at each
device gives the quick steps on the card itself, plus a QR code that opens the house
guide at the matching section.

## Goals / non-goals
- **Goals:** 10 printable 4×4″ cards in the approved "Option A, square" style. Each QR
  lands on its own spot in house-guide.html. The WiFi card joins the network with one scan.
- **Non-goals:** a public web page for the cards, or any change to how the guide looks.
- **Anti-goals:** card text that contradicts the guide (house-guide.html stays the
  source of truth), and QR codes too small or low-contrast to scan once laminated.

## Approaches
1. **Print page in the repo, kept off the site (chosen).** `qr-cards.html` with the QR
   codes built in as inline SVG, plus an exported PDF. Easy to edit and reprint.
2. Same page, deployed at /qr-cards. Rejected: another public page carrying the WiFi
   password, with no benefit to guests.
3. PDF only. Rejected: every wording change would need regenerating.

## Design
- **Card:** 4×4″ (384 px at 96 dpi). Cream #F6F0E6, rust #8E4B35 double rule, centered
  Charlton title (0.3em tracking), italic Libre Baskerville subtitle, Raleway numbered
  steps, and a bottom row with an italic tip, a "79th on Main" mark and the QR code
  (~0.95″, dark #3E3A33, error correction M, quiet zone included). Matches the mockup
  that was signed off.
- **Print sheet:** US Letter, 2×2 cards per page, light trim marks, `@page` margin set
  so the cards print at exact size ("Actual size" / 100%). The screen view shows a short
  "how to print" note that is hidden when printing.
- **Kept off the site:** add `qr-cards.html` to `.assetsignore`. Add `.superpowers/`
  and `.playwright-mcp/` to `.gitignore`.
- **Anchors in house-guide.html:** add ids to existing h3s: `nest`, `mini-splits`,
  `coffee`, `appliances`, `tv`, `fire-pit`, `grill`, plus `scroll-margin-top` on
  `h3[id]` so the sticky header doesn't cover them. `#checkout` and `#help` already exist.
- **QR targets:** `https://79westmain.com/house-guide#<id>`. WiFi card:
  `WIFI:T:WPA;S:79WestMain_Guest;P:barnlife79;;`, the same payload as the guide's
  existing WiFi code.
- **PDF:** rendered from the page with headless Chromium at actual size, saved to
  `qr-cards.pdf` in the repo root. It's committed but kept off the site via
  `.assetsignore`, so it can be printed directly.

## Card text (condensed from house-guide.html)
1. **Nest Thermostat** · *Main heat · radiators*. Walk up; the display wakes. Touch bar
   on the right edge (no buttons, no touchscreen). Swipe up warmer / down cooler; it
   saves itself. Mode should read Heat; radiators take about an hour. Tip: cozy at
   68–70°F; for heat fast, use a mini-split on HEAT.
2. **Mini-Split** · *Heating & cooling*. Point the remote at the unit and press power.
   MODE: Cool (snowflake), Heat (sun) or Fan. Arrows set the temperature. Tip: please
   turn it off at check-out.
3. **Smart TV** · *Apple TV*. Silver Apple TV remote turns on the TV too. HBO Max and
   Paramount+ included; local channels in the Spectrum app. Sign into your own apps or
   use Screen Mirroring. Tip: please sign out of personal accounts before you leave.
   *(This tip is new, not from the guide. Host to keep or drop.)*
4. **Coffee Station** · *Moccamaster · pour over · French press*. Moccamaster: filter,
   7 g per cup, fill reservoir, flip the switch (4–6 min). Pour over: 15 g per 250 ml,
   30-sec bloom. French press: 3 tbsp coarse, 4 min, press slowly.
5. **Kitchen Appliances**. Dishwasher: pods under sink, Normal, hold Start 3 sec. Range:
   push and turn burner knobs; oven is digital. Microwave: time, then START. Fridge:
   controls inside the top; ice maker in the freezer door.
6. **Fire Pit** · *Propane*. Turn the gas knob to ignite (may need a lighter at first).
   Adjust the flame with the control knob. Turn it fully off before heading inside.
7. **Grill** · *Propane*. Open the tank valve (counterclockwise, on top of the tank).
   Push and turn a burner knob, light with the long lighter (basket on the kitchen
   table). Tools in the drawer below. Tip: turn the tank fully off after use.
8. **Check-out** · *11:00 AM*. Trash to bins at the end of the driveway; run the
   dishwasher; mini-splits and lights off; Nest to 62°F (Oct–Apr); propane off; lock
   windows and door. Tip: no need to strip beds.
9. **Need Help?** Emergency 911 · Jason (814) 360-3607 · Kristen (412) 401-5664 ·
   Cayuga Medical Center (24-hr ER), 101 Dates Dr, Ithaca, ~20 min, (607) 274-4411 ·
   Poison Control 1-800-222-1222. WiFi down: unplug the router 30 sec (shelf under TV).
10. **WiFi** · *Scan to join*. Network 79WestMain_Guest · Password barnlife79. Point
    your camera at the code and tap Join. QR joins the network directly.

## Left to the builder
Exact line breaks and type sizes, so long cards (Check-out, Help) fit 4×4″ without
dropping below ~10.5 px body text. Trim content slightly if needed, but never change
the facts.
