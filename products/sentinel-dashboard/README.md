# Sentinel AI Agent Console · product

Web app UI · HTML + CSS + Canvas + SVG · vector scene engine · no libraries · one HTML file

A dark console for a fleet of six AI agents watched over by Sentinel, a living vector eye that follows your pointer: each agent is its own animated orb with latency and a sparkline, and pointing at one dilates the eye, names the agent and isolates its share of the GPU ring, beside an inference-throughput chart against capacity.

![Sentinel AI Agent Console](preview.jpg)

**Use it:** [instalanding.ai/products/sentinel-dashboard](https://instalanding.ai/products/sentinel-dashboard) — or open `index.html` from disk. Every control works.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The product: one file, every asset inlined, opens from disk. |

## Controls

| Control | What it does |
| --- | --- |
| THE EYE | Follows your pointer anywhere on the page, or your tap on a phone |
| AGENT CARDS | Point at an agent to freeze its orb: the eye dilates, names it and its role, the card glows and the GPU ring shows only its hours; click to pin it, click again to let go |
| 1H · 24H · 7D · 30D | Re-draws the throughput chart for the range and re-counts the change |
| HOVER THE CHART | A crosshair and tooltip with throughput and capacity at each point |

## Tags

dashboard, ai agents, llm ops, data viz, dark, interactive.

## Built on

- Sentinel and its six agents are fictional, and every figure is sample data.
- The eye and the agent orbs are replayed from a Rive community scene.
- Space Grotesk and JetBrains Mono, under the SIL Open Font License.
