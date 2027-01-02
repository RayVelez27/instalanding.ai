# Ochre V2 · design system

`ochre-v2@2.0.0` · 20 components · 53 tokens · light

A carved-stone language for wellness, heritage, travel and calm consumer AI. Light sections are dressed stone, dark ones are the inside of a cut, and bands between them are mossed wall or a carved frieze. Headings are wide Anybody with a light edge below and a dark one above, so they read as cut in. Anything you press is a small block with a bright top edge; moss wipes across it on hover. Pictures sit in recessed frames or look out through stone niches, and prices stand on blocks cut to height. The rock, the moss and every carving (a rayed sun, a frieze, a portal, a whole gate, the wordmark) are computed in the browser by one shader, with no image files. Extracted from the Ochre AI Meditation App Page V2.

![Ochre V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/ochre-v2](https://instalanding.ai/systems/ochre-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--oh-*`). |
| [`ochre-v2.css`](ochre-v2.css) | Tokens plus every component's CSS, scoped under `.oh` with `oh-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Anybody:wdth,wght@50..150,100..900&family=Reddit+Sans:wght@200..900&display=swap">`
2. Link `ochre-v2.css` and wrap the part of your page that uses the system in `<div class="oh">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="oh-components-js">`, and any that draw SVG art need its `<svg id="oh-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Blocks & links
- Type & carved word
- Carved gate hero
- Carvings
- Frieze band
- Moss ticker
- Manifesto & figures
- Ruled feature rows
- Phones & breathing stone
- Stone windows
- Portal
- Day timeline
- Price blocks
- Framed collage
- Stone tablets
- Opening in the wall
- FAQ
- Contact & signup
- Carved footer

## Conventions

**Typography**

- Display is Anybody, always stretched: section heads (.oh-h2) are 640 at 112% width, --oh-display, line-height .98 and -.03em; small heads (.oh-h3) are 600 at 108%; numerals and hours are 700 at 115-120%. Never set it thin or at normal width.
- Headings are cut into the surface: --oh-carved on stone and --oh-carved-dark on dark or moss. Do not add glows, outlines or gradients to type.
- Reddit Sans sets everything you read: leads at --oh-lead and 1.42, body at --oh-text and 1.5, meta lines 600 at --oh-note in sentence case. Capitals (.oh-tracked, .14em) are kept for the name above an hour.

**Color & surfaces**

- Three surfaces: dressed stone (--oh-paper, the default under .oh), the inside of a cut (.oh-dark, --oh-ink) and mossed wall (--oh-moss). The script lays a seamless rock tile on each; the flat colour is what shows without WebGL.
- --oh-lichen is the only accent: one button, the current hour, an open question, list squares. --oh-stain and --oh-moss also colour blocks that stand side by side. --oh-iron appears only as flecks in rock.
- Secondary text uses --oh-soft-on-paper on stone and --oh-soft-on-ink on dark. Never introduce a grey or a pure white surface.

**Shapes & depth**

- Corners are --oh-r or less. No pills, no circles except carved suns.
- A raised block has a light inner top edge and a dark inner bottom edge (.oh-btn, .oh-tier__pillar, .oh-quote). A picture is the opposite: --oh-frame around it and --oh-recess falling in from the top.
- Light always comes from the upper left. Shadows fall down and to the right; never add a glow to a block.
- Dividers are grooves, 2px of --oh-moss or the three-line .oh-prog__rule. Markers are the small stepped cross, drawn with clip-path.

**Carvings & pictures**

- Carve with <canvas class="oh-carve" data-oh-carve="sun|niche|portal|gate|frieze|word"> in a box that has a size; the script carves it to fit and recarves on resize. niche, portal and gate are open in the middle, so put a picture behind them.
- The hero carves itself around .oh-hero__title, __door, __relief and __tablet. Move those in CSS and the rock follows. Use one hero to a page, since it keeps a live WebGL canvas.
- Landscapes are <canvas class="oh-scene" data-oh-scene="dawn|ocean|desert|forest|aurora|fog|night|altiplano">; phones are .oh-phone with .oh-phone__body / __screen / __ui; the breathing stone is <span class="oh-orb"> sized by --oh-d. Never use image files.
- The word carving spells OCHRE from slot-shaped letters in the GL table of the script. For another name, add its letters there on the same 10 by 10 grid.

**Motion**

- Everything eases on --oh-ease. Moss wipes across a block over --oh-dur-wipe, link rules redraw over --oh-dur-line, feature rows fill dark from below over --oh-dur-row and their picture zooms.
- In the hero only the light moves: it follows the pointer across the rock. The stone itself never slides, tilts or wobbles.
- Loops are slow: the breathing stone takes --oh-breath (10s), the ticker --oh-tick. With prefers-reduced-motion all of them stop and the light stays still.

**Accessibility**

- Carvings are decoration: keep aria-hidden on them and put the real words in the h1 or beside them (.oh-sr-only for the wordmark). A picture that carries meaning gets role="img" and a label.
- Text never sits straight on the rough carved rock. In the hero it goes on the smooth tablet.
- The burger carries aria-controls and aria-expanded and swaps its label; Escape closes the sheet. Questions are details and summary; the signup answers in a role=status line.

## Extracted from

- [Ochre AI Meditation App Page V2](../../pages/ochre-ai-meditation-app-page-v2) · [live](https://instalanding.ai/demos/ochre-meditation-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
