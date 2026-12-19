# Refract · design system

`refract@1.0.0` · 13 components · 88 tokens · light

A strict, International-style language for AI platforms, developer tools, model APIs and agent products: a cool grey ground (#E8E9EC) and paper (#F3F4F6), one near-black ink (#0D0F14) with greys mixed from it, and no brand colour at all; the only colour is a five-stop prism spectrum (#FF3B3B, #FFB000, #2FD27A, #1E90FF, #A24BFF) that appears where light splits: a section-label dot, one serif phrase, a featured card's edge, a hover. Display type is Inter Tight 900 in uppercase at -.045em, fitted edge to edge; one word per head turns to Instrument Serif italic; every label, count and caption is JetBrains Mono in small capitals behind a numbered (01) marker. The signature is a clear glass torus knot drawn on a canvas in front of the type: each turn of the tube magnifies and bends the capitals behind it and splits their edges into a red-green-blue fringe. It turns, leans toward the pointer, swells as the hero scrolls away and returns over one-word lens bands further down. Around it: a frosted floating pill nav, a statement that lights word by word as it crosses the screen, a translucent agent console with tool steps, citations and a run trace, a numbered index whose rows fill with white on hover, case covers where the agent does each customer's job on a loop, an inset ink numbers panel with count-ups and a marquee, frosted pricing with a prism-edged plan, an underline-only brief form with a round Book a demo button, and an inset paper footer with a live UTC clock. Extracted from the Refract AI landing page.

![Refract design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/refract](https://instalanding.ai/systems/refract) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--rf-*`). |
| [`refract.css`](refract.css) | Tokens plus every component's CSS, scoped under `.rf` with `rf-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600;700;900&family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap">`
2. Link `refract.css` and wrap the part of your page that uses the system in `<div class="rf">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="rf-components-js">`, and any that draw SVG art need its `<svg id="rf-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Glass nav
- Buttons & toggles
- Type & labels
- Glass knot hero
- Lens bands
- Lit statement
- Agent console
- Index rows
- Case covers
- Numbers panel
- Pricing
- Contact & brief
- Footer card

## Conventions

**Typography**

- Three faces with fixed jobs. Inter Tight 900, uppercase, -.045em, line-height .84 for display heads (.rf-display at --rf-display, --rf-display-md in heads beside a control); end most heads on one lowercase Instrument Serif italic word (<br><span class="rf-serif">production</span>).
- JetBrains Mono at --rf-label (11.5px), uppercase, +.04em for every label, count, caption, term and footer line. Section labels are .rf-label: a prism dot, a mono (01) number in ink, then the name in --rf-mute.
- Copy is Inter Tight at --rf-text (15px) in --rf-mute with line-height 1.5; statements are Inter Tight 600 at --rf-statement, -.035em. Figures use tabular numerals.

**Grid & monochrome**

- Lay sections out on a 12-column grid with a --rf-pad side pad (40px, 22px under 900px) and --rf-section vertical padding; separate them with --rf-line hairlines, never boxes. Case covers sit off-grid on purpose (7, 4 dropped 180px, 4 dropped 120px, 6).
- One ink on one ground: --rf-ink, --rf-bg, --rf-paper and --rf-foot. Greys are --rf-mute and --rf-line, mixed from the ink, so changing the ink recolours them. Dark moments are inset panels (.rf-numbers, a 32px ink card inside the ground), not full-bleed sections.
- Colour is light splitting, never decoration: --rf-prism (the five prism stops) appears only on the label dot, one serif phrase per statement (an <em> in .rf-statement), the featured plan's edge, hovers (index arrows, the mail link, the Book a demo button) and data (sparklines, routes). Green, blue and red tints mean live, cited and at risk.

**Glass & the knot**

- Glass is frosted white: --rf-surface with --rf-glass (blur 18px, saturate 1.5), a white hairline and --rf-lift. Use it for the nav pill, the glass button, the billing toggle, plan cards and the brief card; inner tiles are solid white with --rf-lift.
- The knot is a component, not an image: .rf-hero holds <canvas class="rf-knot">, the .rf-hero-fallback type and a .rf-sr-only <h1> whose spans are the lines; the script draws those lines fitted to 92% of the width with the knot in front. A .rf-lens band takes its word from data-rf-lens and gets its canvas from the script.
- A band's ground must match its section (.rf-lens--dark inside the ink panel, --rf-foot in the footer) or the glass shows a seam. Until the canvas draws, the plain type is shown; .rf-knot-ready hides it.

**Motion**

- One ease, --rf-ease (cubic-bezier(.7,0,.2,1)), for every hover: buttons lift 2px, index rows fill with white from the bottom while the name slides 18px and the arrow turns 45deg, text links wipe their rule away, covers scale 1.03.
- The knot turns continuously and leans toward the pointer; in the hero it swells as the hero scrolls away while the type drifts up and fades, in bands it glides across the word. It renders only while on screen.
- The statement lights word by word ([data-rf-words]) as it crosses the screen; stats count up ([data-rf-count]); case scenes loop over --rf-loop-scene only while visible; the marquee runs --rf-loop-marquee and pauses on hover. Under prefers-reduced-motion the knot rests at a fixed angle, every word is lit and loops stop.

**Accessibility**

- The knot canvases and lens bands are aria-hidden; the hero's real heading is the .rf-sr-only <h1>, so screen readers and search read the headline as text.
- The billing toggle is two buttons with aria-pressed; plan chips are real radio inputs; the brief and newsletter forms validate in place with role="status" messages, aria-invalid fields and focus moved to the first error.
- Focus is a 2px ink outline offset 2-4px. Body copy stays at --rf-mute (56% ink) or darker on the light grounds; never set grey copy on the prism.

## Extracted from

- [CRAFT Studio WebGL Landing Page](../../pages/craft-studio-webgl-landing-page) · [live](https://instalanding.ai/demos/craft-studio.html)

Every system is extracted from a real, working page: the components are its markup, not a redraw.

MIT.
