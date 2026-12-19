# Nova · design system

`nova@1.0.0` · 11 components · 74 tokens · dark

A dark, cinematic language for fintech, payments, card issuing, treasury and AI agents that handle money: near-black violet grounds (#050508, #0B0A14) on faint 64px grids, lavender text (#ECE9FF), a lilac and violet glow (#C4B5FD, #8B5CF6) and two warm notes, ember (#E3857A) for outcomes and cream (#F1DBA7) for links. Headlines are Inter Tight 900 filled by radial oklch gradients clipped to the glyphs (lilac, indigo, ember), copy is Inter, and every control, label and figure is JetBrains Mono in spaced capitals. Its signature parts are credit cards drawn in CSS (five gradient stocks and two brushed metals, sized in em so one font-size scales the card) and a scanner: a canvas light bar with a particle spray that every card is clipped against, solid on one side and live ASCII code on the other. Around them: an orbit hero with tilted floating cards, glass code panels and an agent checklist; a bento of glass tiles with gradient hairlines (a streaming ledger, guardrail switches with an autonomy meter, a connector orbit, a signed audit trail, approvals); a FAQ with a glowing open rule; a HUD-framed Deploy stage whose gooey button runs a simulated agent; and a giant wordmark split into solid and wireframe by a moving scan line. Extracted from the Card Scanner Finance page.

![Nova design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/nova](https://instalanding.ai/systems/nova) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--nv-*`). |
| [`nova.css`](nova.css) | Tokens plus every component's CSS, scoped under `.nv` with `nv-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@600;700;800;900&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap">`
2. Link `nova.css` and wrap the part of your page that uses the system in `<div class="nv">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="nv-components-js">`, and any that draw SVG art need its `<svg id="nv-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Buttons, chips & switches
- Lit headlines
- Credit cards
- Scan split
- Orbit hero
- Card scanner
- Control bento
- FAQ
- Deploy stage
- Footer & wordmark

## Conventions

**Typography**

- Three faces with fixed jobs: Inter Tight 900 for headlines (.nv-headline: line-height .9, -.035em to -.045em; the hero h1 is uppercase at --nv-display), Inter for ledes and body copy, JetBrains Mono for every control, label, figure and caption.
- Mono UI text is uppercase with wide tracking (+.12em to +.2em) at --nv-label or --nv-micro. Section labels are .nv-sec-label with a lilac <b> number ("03 — Control").
- Ledes (.nv-sec-lede, .nv-hero-lede) are Inter at --nv-lead in 66–70% lavender; figures in stats, ledgers and consoles use tabular numerals.

**Color & light**

- Grounds are --nv-bg and --nv-bg-2, often under a 64px grid of 4% lilac lines and soft radial violet, indigo or ember glows. Text is --nv-text; muted text and hairlines (--nv-muted, --nv-line) are mixes of it and lilac, so editing the core recolours them.
- Headlines are lit, not coloured: add .nv-grad plus a palette (.nv-g-lilac brand, .nv-g-indigo product, .nv-g-ember outcomes). The gradient centres on --nv-gy; nest a .nv-grad span to recolour one word. Without background-clip: text they fall back to --nv-text.
- Lilac and violet carry every glow, focus ring and progress rule; ember is for outcomes and the one CTA word; cream is for link-arrows and footer links. Green (--nv-live, --nv-ok) only means live or matched; amber (--nv-flag) only means flagged.

**Cards, glass & the scanner**

- A card is .nv-card-wrapper (1.6:1) holding .nv-card.nv-card-normal with a stock class (.nv-theme-0 to .nv-theme-4, .nv-theme-graphite, .nv-theme-copper) and a .nv-card-face; everything inside is sized in em, so set the wrapper's font-size to scale it (the page uses width / 25).
- To make a card scannable add a .nv-card.nv-card-ascii sibling with a .nv-ascii-content child: --nv-clip-right on the face and --nv-clip-left on the ASCII decide which side shows. In .nv-scanner the script sets both against the line at the track's centre; in .nv-static-card the registered --nv-split animates them with a .nv-static-scan line.
- Surfaces are glass: .nv-tile (--nv-tile fill, --nv-edge gradient hairline, --nv-shadow-tile, a pointer glow at --nv-mx/--nv-my) for bento cards, .nv-glass for tilted floating panels, .nv-sf-stage with four .nv-hud brackets for the closing stage.

**Motion**

- One ease, --nv-ease (cubic-bezier(.2,.7,.2,1)), for hovers, switches, meters and reveals; durations come from --nv-dur-quick to --nv-dur-bars. Loops are ambient and slow: the orbit ring runs (--nv-ring-run), cards float out of phase, live dots pulse, the ledger beam sweeps, the wordmark and split cards scan (--nv-mark-split, --nv-scan-split).
- The scanner, hero checklist, ledger stream, audit trail and connector orbit only animate while on screen. The scanner opens with its first card halfway through the line.
- Under prefers-reduced-motion the decorative loops stop and the components keep their stamped state; the scanner still clips as the reader scrolls it.

**Accessibility**

- Decorative canvases, the hero scene, the wordmark and HUD brackets are aria-hidden. The scanner track is a focusable region (tabindex="0") that scrolls with the arrow keys, touch or a mouse drag.
- Switches are buttons with role="switch", aria-checked and a label; the Deploy button is a real, transparent <button> over its gooey art with focus shown on the art; the agent log and approval card are aria-live; FAQ rows are native details and summary.
- Focus is a 2px lilac outline offset 2–4px. Body copy stays at 60–70% lavender or brighter on the violet-black grounds.

## Extracted from

- [Card Scanner Finance Page](../../pages/card-scanner-finance-page) · [live](https://instalanding.ai/demos/nova-agentic-finance.html)

Every system is extracted from a real, working page: the components are its markup, not a redraw.

MIT.
