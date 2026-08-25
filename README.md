# Ridgeline OpenBIM — Seed Investor Site

**Live:** https://jeromyjsmith.github.io/ridgeline-seed/

The compliance record every building owes — as data.

A single self-contained HTML page. No build step, no dependencies, no server.
Open `index.html` from anywhere — a laptop, a phone, an email attachment, a USB
stick — and it works offline.

## What's in it

30 sheets covering:

- **The gap** — a $2.17T U.S. construction industry and a 6.6M-property operating
  stock running on a data contract that does not exist. $15.0B/yr in rework traces
  directly to poor data.
- **The architecture bet** — IFCX-first. IFC 4.3 is a file; IFCX is a graph, and
  the product needs a graph.
- **The solution, stage by stage** — one mechanism against all eight stages of the
  AEC value chain.
- **Market** — $32.6B U.S. TAM and $10.5B SAM, built bottom-up with every
  multiplier shown so it can be audited or disagreed with.
- **A live 3D IFC viewer** — a real IFC4 model with `IfcSensor` devices, rendered
  straight from the file. Click any element to read its record.
- **A scenario model** — three sliders. Run your own case rather than ours.
- **A three-part research appendix** — every figure, with its source.

## Technical

| | |
|---|---|
| Size | ~700 KB, one file |
| Dependencies | none (three.js is tree-shaken and inlined) |
| Fonts | IBM Plex via Google Fonts, with a full system fallback stack |
| Themes | follows the viewer's light/dark setting, with a manual toggle |
| Responsive | verified with zero horizontal overflow at 320 / 390 / 768 / 1280 px |
| Print | paginates one sheet per page to PDF |
| No-JS | every table and figure stays readable; JS only enhances |

## Sources

Every external figure is linked on the Sources & Method sheet, which also separates
externally sourced facts from labelled model judgments. Primary sources include
NIST GCR 04-867, the U.S. Census Bureau, EIA CBECS, NCES, AHA, the Joint Commission,
Arcadis, KPMG, McKinsey Global Institute and buildingSMART.

## Editing

`index.html` is the whole site. Edit it and push; GitHub Pages redeploys.

---

A DoubleAught(00) company · Boulder, Colorado
