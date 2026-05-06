# It Was All a Dream: Tina Charles, A Career

> A data visualization tribute to one of the WNBA's most decorated players, built on the day of her retirement announcement.

**Subject**: Tina Charles · 2010–2026
**Built**: May 5, 2026
**By**: Kris E. Smith · [@theblacktechie](https://twitter.com/theblacktechie)
**Live at**: [theblacktechie.github.io/tina-charles-tribute](https://theblacktechie.github.io/tina-charles-tribute/)

---

## About this piece

Tina Charles retired today as the WNBA's all-time leader in rebounds, field goals, and double-doubles, a two-time NCAA champion, a three-time Olympic gold medalist, and the second-leading scorer in league history. And the standard sports-media take on her career will be that she "never made the Finals."

This piece is the counter-argument.

It's a three-act editorial that walks her arc from Christ the King in Queens through Storrs through fourteen WNBA seasons across six franchises, and into the chapters that compounded the entire time underneath the basketball career: the Hopey's Heart Foundation and her Tribeca filmmaking work.

The framing borrows from the design vocabulary of Sportico and *The Athletic*: editorial typography, restrained color, in-chart annotations, hand-coded SVG charts, and a tight data-ink ratio.

## Structure

- **Act I · The Foundation** — Christ the King HS, NY Gazelles AAU, four years at UConn including back-to-back undefeated NCAA championships, and her unanimous 2010 WNBA Rookie of the Year season with the Connecticut Sun.
- **Act II · The Records** — 2012 MVP, the all-time rebounding and field-goal leader, six franchises across fourteen seasons, the 92-8 USA Basketball career record, and overseas chapters in Turkey, Poland, and China.
- **Act III · The Next Chapter** — Hopey's Heart Foundation (500+ AEDs placed globally, full WNBA salary donated since 2013) and her two Tribeca-premiered films as director and producer.

## Files

```
tina-charles-tribute/
├── index.html                       # Single-file build — open in any browser
├── tina_charles_ppg_simple.csv      # Datawrapper-friendly companion CSV
└── README.md                        # This file
```

The HTML file is fully self-contained: HTML + CSS + inline SVG + ~30 lines of vanilla JavaScript for tab navigation. No build step, no package manager, no external libraries beyond Google Fonts (Inter).

## Design system

**Typography.** Inter only, across all weights and italics. Tabular numerals enabled for all stat blocks so columns align cleanly.

**Color — per-Act team palette.** No global brand color. Each act takes its accents from the chapter content:

| Act | Primary | Secondary |
|---|---|---|
| Act I — The Foundation | UConn Navy `#000E2F` | — |
| Act II — The Records | Connecticut Sun Orange `#F05023` | Liberty Teal `#1A6B5C`, Sun Navy `#0A2240` |
| Act III — Hopey's Heart | Hopey's Heart Red `#E2231A` | — |
| Act III — Filmmaking | Tribeca Black `#000000` | — |
| Team USA callout | USA Navy `#002868` | USA Red `#BF0A30` |

The franchise strip in Act II uses verified team hex codes for all six WNBA franchises Charles played for: Connecticut Sun, New York Liberty, Washington Mystics, Phoenix Mercury, Seattle Storm, Atlanta Dream.

**Layout.** Three-tab Act navigation with a sticky top bar. Sub-tabs within Act III for Hopey's Heart Foundation and Filmmaking. Header and footer remain visible across all three acts. Mobile-responsive down to 460px viewports.

**Charts.** Every chart is hand-coded inline SVG. There is no D3, no Chart.js, no external chart library. This was a deliberate choice: charts that depend on a CDN can fail silently on mobile previews and hosting environments that block third-party scripts. Hand-coded SVG renders anywhere, on any device, every time.

**Editorial rules.** No em dashes anywhere except as a DNP placeholder in the franchise strip. No reflexive bullet points — body content is in paragraphs. In-chart annotations instead of separate legends. Centered editorial structure: kicker → headline → dek → byline → Act content.

## Data sources

Every figure was verified against primary sources before the build:

- **WNBA.com** — career and franchise records
- **Basketball-Reference** — season-by-season stats and verified totals
- **UConn Athletics** — collegiate career and championship history
- **USA Basketball** — international career record (the 92-8 number)
- **StatMuse** — advanced and contextual stats
- **Hopey's Heart Foundation** — foundation history, AED placement, programs
- **Tribeca Film Festival** — filmmaking credits and premiere context
- **ESPN** — career retrospectives and recent reporting
- **The Wooden Award** — collegiate award verification

## How to view locally

```bash
open index.html
```

That's it. No build step.

## How to deploy to GitHub Pages

This piece is built for `theblacktechie.github.io/tina-charles-tribute/`.

1. Create a new folder `tina-charles-tribute` in the `theblacktechie.github.io` repo.
2. Drop `index.html` inside it (rename `tina-charles-tribute.html` → `index.html`).
3. Commit and push to main.
4. The piece goes live at `theblacktechie.github.io/tina-charles-tribute/` within a minute.

## Companion data

`tina_charles_ppg_simple.csv` is a four-column dataset (Season, PPG, Era, Note) designed for use in Datawrapper as a static editorial table or bar chart. The Era column is structured as a categorical color-by field for franchise color-coding. The Note column is structured for in-cell milestone annotations.

## Tech specs

- Single-file HTML: ~1,200 lines
- Vanilla JS: ~30 lines (tab navigation only)
- Zero runtime dependencies
- Inter font loaded from Google Fonts CDN
- All charts: inline SVG with calculated coordinates
- Mobile breakpoints: 880px, 720px, 460px

## Credits

- **Design and build**: Kris E. Smith — [@theblacktechie](https://twitter.com/theblacktechie)
- **Subject**: Tina Charles, retired May 5, 2026

---

Part of the sports data visualization portfolio at [theblacktechie.github.io](https://theblacktechie.github.io).
