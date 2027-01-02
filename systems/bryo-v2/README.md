# Bryo V2 · design system

`bryo-v2@2.0.0` · 15 components · 63 tokens · light

A forest-floor language for climate and nature tech, agritech, biotech and any AI that tends physical things. Four materials do all the work: peat for ink and dark panels, pale stone for surfaces, sunlit moss for the accent, and dry leaf brown for hover. Nothing is evenly rounded: chips, buttons and cards carry uneven corners, like broken stone. Inter Tight 500 is set tight over JetBrains Mono capitals. Every picture is ground made by one engine that stamps soil, curled leaves, faceted stones, moss and twigs into a height map and lights it once: a floating mossy mountain, hazy hills, card backgrounds, plan strips and a ragged edge between sections. The signature instrument is the Pod panel, where a bare bed is overgrown along a live growth front under a scan line and dashed colony boxes. Extracted from the Bryo AI Moss Cultivation Page V2.

![Bryo V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/bryo-v2](https://instalanding.ai/systems/bryo-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--bo-*`). |
| [`bryo-v2.css`](bryo-v2.css) | Tokens plus every component's CSS, scoped under `.bo` with `bo-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">`
2. Link `bryo-v2.css` and wrap the part of your page that uses the system in `<div class="bo">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="bo-components-js">`, and any that draw SVG art need its `<svg id="bo-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Buttons, chips & tags
- Headings & spec rows
- Floating-bank hero
- Vision headline
- Fog account & hotspots
- Field card & feature list
- Use-case cards & stats
- Generated ground
- Step cards
- Pod & live moss simulation
- Plans
- FAQ
- Waitlist CTA
- Footer

## Conventions

**Typography**

- Headings are Inter Tight 500 (never bolder) with letter-spacing -0.04em and line-height 1: --bo-display for the hero, --bo-h2 for section heads, --bo-vision for white headlines over a scene, --bo-step / --bo-card for card titles. Every section head is a .bo-chip followed by an <h2>.
- JetBrains Mono, uppercase with .12-.16em tracking, carries every label, readout, nav link, button, plan name and stat caption, at --bo-mono-nav, --bo-mono or --bo-label. Numbers that matter go big in Inter Tight 500.
- Body copy is Inter Tight 400 at --bo-lead or --bo-small in --bo-body, a warm peat brown, never grey; muted mono captions use --bo-ink3.

**Color & surfaces**

- Grounds alternate --bo-chalk (the default .bo-sec) and --bo-stone (steps and FAQ); dark moments are --bo-ink (the Pod panel, the featured plan, the CTA band) and --bo-deep for the footer. Borders are --bo-stone3 hairlines.
- --bo-moss-lit is growth and is used small: chips, plus-dots, the scan line, the button fill. It always carries --bo-ink text. --bo-moss marks small dots and progress. Hover text turns --bo-leaf on light and --bo-moss-lit on dark.
- Panels that float over a scene are .bo-carbon (smoked peat, --bo-glass-deep) or .bo-feats and .bo-hot-label (pale, --bo-glass). On flat sections use a chalk card with a hairline instead.

**Shape**

- Corners are broken stone: --bo-chip-r on chips, buttons, inputs and labels, --bo-card-r on cards and panels. Never use an even radius on either.
- Only dots, arrows and plus buttons are round (--bo-round). The one plain radius, --bo-r-screen, belongs to the simulation screen inside the Pod panel.
- Line icons are 48px, ink at --bo-stroke, with alternate circles filled moss.

**Generated ground**

- Never use photos or flat textures: put <canvas data-bo-scan="litter|bank|cushion|floor|bedBare|bedMoss"> in a box that has a size. It fades in when generated, so give the box a dark peat background to start from.
- For new ground, add a line to SCANS in the script: moss runs from -1 (leaf litter) to 1 (solid moss), stones, twigs and litter are densities, boulders are [x, y, radius, moss cover, height], and a new seed gives a new patch. Lower R to generate faster.
- Text over ground needs a peat gradient under it (.bo-sol-card and .bo-cta have one). On a scene, set data-bo-dim on the canvas to shade the bank.
- Scenes are <div class="bo-stage" data-bo-stage> with a <canvas data-bo-scene="t">, where t runs from the floating bank (0) to the hills (1). The ragged strip (.bo-edge) hangs over the top of a section that follows a scene; use it once to a page.

**Motion**

- Everything moves slowly: mist drifts (18s), fog breathes (19-26s), rocks bob (6-8.5s), hotspot dots ping (2.4s). Ground fades in over --bo-dur-surface and zooms over --bo-dur-zoom on hover.
- Hover changes take --bo-dur-quick or --bo-dur: buttons lift 2px and brighten to --bo-moss-hi, ghost buttons fill ink, the arrow turns -45deg, feature rows slide 6px. Stats count up over 1.6s when seen; the Pod loops every 12s only while visible.
- Under prefers-reduced-motion the loops stop, the headline shows at once, stats show their values and the Pod draws one still frame.

**Accessibility**

- Hotspots and feature rows are role="button" with tabindex="0" and aria-pressed; one per group is on at a time, by click, Enter or Space. FAQ rows are native <details>.
- Generated ground is decoration and aria-hidden; the Pod canvas keeps an aria-label describing the simulation.
- The waitlist input is type="email" and required with an aria-label; a valid address swaps the form for the .bo-thanks line and nothing is sent.

## Extracted from

- [Bryo AI Moss Cultivation Page V2](../../pages/bryo-ai-moss-cultivation-page-v2) · [live](https://instalanding.ai/demos/bryo-ai-moss-cultivation-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
