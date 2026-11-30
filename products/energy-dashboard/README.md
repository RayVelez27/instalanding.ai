# Glass Energy Usage Dashboard · product

Web app UI · HTML + CSS + SVG · no libraries · one HTML file

A frosted-glass home energy dashboard in sky blue: cost, usage, peak demand and solar offset tiles, a glowing consumption curve you scrub with a lit ball and a live readout, a day, week and month switch that morphs the curve, usage by room and a monthly budget ring, all re-counted month by month.

![Glass Energy Usage Dashboard](preview.jpg)

**Use it:** [instalanding.ai/products/energy-dashboard](https://instalanding.ai/products/energy-dashboard) — or open `index.html` from disk. Every control works.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The product: one file, every asset inlined, opens from disk. |

## Controls

| Control | What it does |
| --- | --- |
| SCRUB THE CHART | Drag across the consumption curve: the ball rides the line and the readout shows the kWh and the time; with it focused, the arrow keys step and Home / End jump to the ends |
| DAY · WEEK · MONTH | Morphs the curve to the new range and re-counts the tiles, the axis and usage by room; the arrow keys move between the three |
| ‹ MONTH › | Steps through the months: cost, usage, solar offset, the comparison with the month before and the budget ring all follow |

## Tags

dashboard, energy, glassmorphism, data viz, light, interactive.

## Built on

- The figures are simulated; no meter is connected.
- Inter, under the SIL Open Font License.
