# Mistfold V2 · design system

`mistfold-v2@2.0.0` · 20 components · 61 tokens · light

A language for science, research and any product that wants an old hand with new instruments: warm white paper, hairlines and soft tiles, UnifrakturMaguntia for every heading, Fanwood Text for reading and Cinzel for numerals. One cell green does all the work. Lit beads replace dots and bullets, buttons pair a pill with a glossy bead, and the pictures are hollow green cells holding polished proteins. Includes a module switcher, a signal trace that draws itself and a sign-up band in green mist. Extracted from the Blackletter Biology Workbench V2. Cell look studied from “Cellular Oddity” by Tycho Magnetic Anomaly (CC BY 4.0).

![Mistfold V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/mistfold-v2](https://instalanding.ai/systems/mistfold-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--mf-*`). |
| [`mistfold-v2.css`](mistfold-v2.css) | Tokens plus every component's CSS, scoped under `.mf` with `mf-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fanwood+Text:ital@0;1&family=Cinzel:wght@400..900&family=UnifrakturMaguntia&family=JetBrains+Mono:wght@400;600&display=swap">`
2. Link `mistfold-v2.css` and wrap the part of your page that uses the system in `<div class="mf">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="mf-components-js">`, and any that draw SVG art need its `<svg id="mf-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Buttons
- Blackletter type
- Beads and labels
- Cells
- Hero
- Assurance tiles
- Module switcher
- Plans
- Capability cards
- Numbers
- Ritual band
- Atlas cards
- Code block
- File-type marquee
- Notes
- Questions
- Thread links
- Sign-up band
- Footer

## Conventions

**Typography**

- Headings are blackletter: UnifrakturMaguntia 400 (--mf-font-display) through .mf-display, .mf-title-lg, .mf-title and .mf-name, in sentence or title case, never all capitals. Colour one or two key words with .mf-g.
- Everything read at length is Fanwood Text (--mf-font-text) at 18px / 1.28; sub-headings are the same face larger (.mf-lead 27px, .mf-item 21px), not bolder. Italic marks sources and asides.
- Numerals that matter (prices, figures, question numbers) are Cinzel 600 (--mf-font-numeral). Labels, links and buttons are uppercase Fanwood at 14-14.5px with about 1px of tracking; keep unit names such as pLDDT, mmCIF and scRNA-seq in their own case.

**Color & composition**

- Paper (--mf-paper) is the ground; soft tiles (--mf-soft) and the mist ground (--mf-mist) separate areas without borders; cards on paper get a 1px --mf-line.
- Green (--mf-green) is the one action colour: primary buttons, active rows, links on hover, focus rings. Deep green (--mf-green-deep) is for full-width bands, with --mf-on-deep text.
- Corners are square. Only pills, beads and round buttons are round. Depth comes from gloss on controls and one long soft shadow (--mf-shadow-card) on floating cards.
- Open a section with a beaded .mf-tag over an .mf-title, left-aligned, with any action at the right of the same row (.mf-head), then leave --mf-head-gap before the content.

**Cells & beads**

- Pictures are images in <svg id="mf-defs">: show one with <svg class="mf-cell" viewBox="0 0 446 446"><use href="#mf-c-fold"></use></svg>. Large: fold, align, dock, express. Small, viewBox 160: ico-versioned, ico-recorded, ico-traced, ico-gpu, ico-one, ico-few, ico-many, ico-pin and the file types.
- Let the contents of the cell say the idea: one sphere for one person, many for a company, a branching rod for a trace.
- Use .mf-tag's bead for labels, .mf-orb for ratings with .mf-off for unlit ones, and .mf-lt on dark bands for the ivory bead. Never a flat dot.
- The cell look was studied from “Cellular Oddity” by Tycho Magnetic Anomaly (CC BY 4.0). Keep that note when you use the pictures.

**Motion**

- Buttons fill from below with a rising circle in --mf-dur-fill while the arrow is replaced from the left; rows in the module list fill the same way.
- Everything else is quiet, on --mf-ease: colour changes over --mf-dur, pictures grow 6% on hover, the trace draws once over --mf-dur-trace.
- prefers-reduced-motion stops every animation and transition inside .mf and shows the trace complete.

**Accessibility**

- Focus is a 2px green outline offset 3px on every link, button, field and the code block.
- Cells that only decorate are aria-hidden; ones that carry meaning take role="img" and a label. Ratings are one labelled image, not three dots.
- Module rows are buttons with aria-pressed, questions use aria-expanded, and the sign-up message is announced politely.

## Extracted from

- [Blackletter Biology Workbench V2](../../pages/blackletter-biology-workbench-v2) · [live](https://instalanding.ai/demos/mistfold-biology-workbench-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
