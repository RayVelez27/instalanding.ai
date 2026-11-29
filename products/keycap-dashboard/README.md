# Keycap Studio Dashboard · product

Web app UI · HTML + CSS + SVG · Web Audio · no libraries · one HTML file

A dark, anodized workspace dashboard for a design team where every control is a mechanical keycap that presses down and clicks: seven keys of navigation under a sliding LED, KPI cards with sparklines, an edits-per-day chart you can scrub, component adoption bars, a recent-files table you can search, sort and select, and a live activity feed.

![Keycap Studio Dashboard](preview.jpg)

**Use it:** [instalanding.ai/products/keycap-dashboard](https://instalanding.ai/products/keycap-dashboard) — or open `index.html` from disk. Every control works.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The product: one file, every asset inlined, opens from disk. |

## Controls

| Control | What it does |
| --- | --- |
| NAV KEYS 1–7 | Overview, Files, Components, Drafts, Reviews, Team and Settings: the key presses in, the LED slides to it and the page title follows; the number keys do the same |
| 7D · 30D · 90D | Re-counts the four KPI cards and re-draws the edits-per-day chart against the previous period |
| HOVER THE CHART | Scrubs a crosshair across the days with the current and previous values |
| SEARCH FILES | Filters the recent-files table as you type; / jumps to it |
| SORT · ROWS | Switches the table between most recent and A–Z; click a row to select it |
| NEW FILE | Adds an untitled draft to the table and the activity feed with a toast; N does the same |
| DEV MODE | Flips a switch that outlines every panel of the layout; D does the same |
| SOUND | Turns the synthesized key clicks on hover and press on or off |

## Tags

dashboard, skeuomorphic, keycaps, design tools, dark, interactive, sound.

## Built on

- Keycap Studio is a fictional product.
- Inter and JetBrains Mono, under the SIL Open Font License.
- Key clicks synthesized live with the Web Audio API; no audio files.
