# Bryo · design system

`bryo@1.0.0` · 14 components · 66 tokens · light

A calm, organic language for climate tech, agritech, biotech and any patient AI that tends living things: sage mist and off-white paper, deep forest ink, and one lime that reads as new growth (chips, plus-dots, scan lines, detection boxes, the frond in the mark). Inter Tight 500 is set tight (-0.04em) with JetBrains Mono capitals for every label, readout and button. Pictures are painted in code by the page's own engine: a misty valley of ridges, conifers and a lit flux tower, a moss-capped floating island crowned by a fern, bobbing rocks and aerial card art (moss forest with a creek, a patchwork of fields). The story the page scrolls through is kept as four stills (the opening frame, the vision headline, a fog bank with pinging hotspots, the forest floor with a smoked-glass coverage card and a frosted feature list). The signature instrument is the Pod panel: a dark ink screen where moss colonies spread over stone under a lime scan line and dashed COLONY 01 · 75% boxes, with live mono readouts. Around them sit hairline step cards with line icons, plans with a featured ink card, a FAQ of lime plus buttons and a dark waitlist band with a noise-masked moss glow. Extracted from the Bryo AI Moss Cultivation page.

![Bryo design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/bryo](https://instalanding.ai/systems/bryo) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--bo-*`). |
| [`bryo.css`](bryo.css) | Tokens plus every component's CSS, scoped under `.bo` with `bo-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">`
2. Link `bryo.css` and wrap the part of your page that uses the system in `<div class="bo">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="bo-components-js">`, and any that draw SVG art need its `<svg id="bo-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Buttons, chips & tags
- Headings & spec rows
- Floating-island hero
- Vision headline
- Fog account & hotspots
- Field card & feature list
- Use-case cards & stats
- Step cards
- Pod & live moss simulation
- Plans
- FAQ
- Waitlist CTA
- Footer

## Conventions

**Typography**

- Headings are Inter Tight 500 (never bolder) with letter-spacing -0.04em and line-height 1: --bo-display for the hero, --bo-h2 for section heads, --bo-vision for white headlines over a scene, --bo-step / --bo-card for card titles. Every section head is a lime .bo-chip followed by an <h2>.
- JetBrains Mono, uppercase with .12-.16em tracking, carries every label, readout, nav link, button, plan name, spec label and stat caption, at --bo-mono-nav, --bo-mono or --bo-label. Numbers that matter (prices, stats, coverage) go big in Inter Tight 500 with tighter tracking (-0.04em).
- Body copy is Inter Tight 400 at --bo-lead or --bo-small in --bo-body (a green-grey), never pure grey; muted mono captions use --bo-muted.

**Color & surfaces**

- Grounds alternate white (.bo-sec), paper (--bo-paper, the steps and FAQ) and mist (--bo-mist, the stage behind scenes); dark moments are --bo-ink (the Pod screen, the featured plan, the CTA band) and --bo-night for the footer. Section borders are --bo-line hairlines.
- Lime (--bo-lime) is growth, used small and organic: chips, the plus-dots on hotspots and FAQ rows, plan dots (--bo-lime2), the scan line and detection boxes on the Pod screen, the button fill. Never flood a section in lime; hover text turns --bo-moss, a deeper living green.
- Glass belongs over scenes only: .bo-carbon is smoked ink glass (--bo-glass-deep), .bo-feats and .bo-hot-label are frosted paper (--bo-glass, --bo-glass-chip). On flat sections cards are white with a hairline instead.

**Pictures & instruments**

- Never use photos: scenes are <div class="bo-stage" data-bo-stage> with <div class="bo-cam"><canvas data-bo-scene="t"></canvas><div class="bo-mist"></div></div>, where t (0-1) is the camera position from the floating island (0) to the forest floor (1). Layers (.bo-layer) sit on top; the hero adds the fern cut-out (<div class="bo-cam bo-camF"><canvas data-bo-fern></canvas></div>) and rocks (img[data-bo-rock="1|3"]). Card art is .bo-card-bg with data-bo-art="forest|fields".
- The Pod screen is <canvas class="bo-grow" data-bo-grow width="1040" height="760"> inside .bo-pod-viz, with readouts marked data-bo-v="day|cov|hum|mist"; it reads --bo-lime and --bo-ink each frame, so recolouring the tokens recolours the overlay.
- Shapes stay soft but small: --bo-r-tag on chips, --bo-r-btn on buttons and inputs, --bo-r-card on cards, --bo-r-panel on the Pod, --bo-r-sheet on the top of a sheet that rises over a scene, --bo-round for dots and plus buttons. Line icons are 48px, ink at --bo-stroke, with alternate circles filled lime.

**Motion**

- Everything moves slowly and ambiently: mist drifts (18s), fog layers breathe (19-26s), rocks bob (6-8.5s), hotspot dots ping (2.4s), the hero headline rises once over --bo-dur-rise on --bo-ease. Card art zooms over --bo-dur-zoom on hover and cards lean toward the pointer.
- Hover changes take --bo-dur-quick or --bo-dur: buttons lift 2px and brighten to --bo-lime-hi, ghost buttons fill ink, the lime arrow turns -45deg, feature rows slide 6px. Stats count up over 1.6s when they come on screen; the Pod loops every 12s only while visible.
- Under prefers-reduced-motion the loops stop, the headline shows at once, stats show their values and the Pod draws one still frame.

**Accessibility**

- Hotspots and feature rows are role="button" with tabindex="0" and aria-pressed; one per group is on at a time, by click, Enter or Space. FAQ rows are native <details>.
- Scene canvases, the fern and rocks are aria-hidden; the Pod canvas keeps an aria-label describing the simulation. White text over scenes carries the page's soft green text-shadow so it reads on mist and trees.
- The waitlist input is type="email" and required with an aria-label; a valid address swaps the form for the .bo-thanks line and nothing is sent.

## Extracted from

- [Bryo AI Moss Cultivation Page](../../pages/bryo-ai-moss-cultivation-page) · [live](https://instalanding.ai/demos/bryo-ai-moss-cultivation.html)

Every system is extracted from a real, working page: the components are its markup, not a redraw.

MIT.
