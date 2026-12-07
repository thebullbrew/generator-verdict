![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

# The Generator Verdict

**Live:** https://thebullbrew.github.io/generator-verdict/
**Repo:** https://github.com/thebullbrew/generator-verdict

## What it does

Prices a whole-home standby generator honestly for homeowners: the outage losses you actually take — spoiled food, hotel nights, lost work, the expected cost of a freeze / sump / water loss, and an openly priced comfort value per dark hour — against the machine's install cost, fuel, maintenance and resale recovery, in net-present dollars over your hold. It prices three roads, not two: ride it out, a portable generator with a transfer switch, or the full standby unit — and stamps one of five seals: INSTALL IT, GO PORTABLE, PROTECT THE HOUSE, CLOSE CALL, or RIDE IT OUT. PROTECT THE HOUSE fires when expected freeze/sump damage alone runs $800+/yr, because one burst pipe pays for years of the machine.

## The method behind it

- **Expected loss, not worst case.** A $9,000 burst-pipe loss at 4% a year costs $360 a year — real money, neither a scare story nor zero.
- **Coverage is discounted honestly.** A standby unit still leaves ~8% of a loss (fuel, transfer, failures); a portable covers ~55% (some circuits, manual start, usually no well pump or A/C).
- **Comfort is priced in the open.** Set the per-hour value of lights, heat and a working fridge to $0 and the tool judges on hard dollars alone.
- **Break-even outage solver.** Events scale with hours, and the tool finds the outage level where the standby unit starts paying for itself — plus a sensitivity table from 8 to 168 outage hours a year.
- Four presets (Suburban Grid, Well & Sump Country, Storm Coast, Rarely Goes Dark), saveable cases in localStorage, and a copy-ready summary.

## Design

Dark old-money variation 12 — Copper Ledger: warm copper numerals and rules on a near-black brown ledger, faint account-book lines behind the data rows, ivory serif text.

## How to run

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. It is a PWA (manifest + service worker) and works fully offline once loaded. No backend, no accounts, no data leaves the device.
