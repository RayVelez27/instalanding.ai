# Quillo · design system

`quillo@1.0.0` · 13 components · 76 tokens · light

A bright, made-by-hand language for learning products, AI tutors, classroom tools, workshops and creative communities: white graph paper on a 100px grid (#ECECEC lines), ink (#111212), four bold accents (cyan #36C5F0, yellow #ECB22E, green #2FBC81, pink #E01E5A) with light tints and a deep brown (#522E29). The signature is the design tool on the page: big words in Archivo 900 stretched to 118% sit inside a 3px cyan selection box with four ink-outlined handles, multiplayer cursor tags float with their pointers, feature pictures hang in selection frames with a file-name chip, and a ruler slides along the top. The hand-made half is DM Mono uppercase labels, Just Me Again Down Here handwriting underlined with loose pen strokes, tilted stickers and a yellow sticky note, polaroids you can drag across the grid, flat colour skill stickers, full-height feature cards hanging from tabs with curved corners, a cyan thinking bubble, a brown call-to-action panel with an owl's comment card, and a green blob whose googly eyes follow the pointer. Extracted from the Quillo AI Tutor page.

![Quillo design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/quillo](https://instalanding.ai/systems/quillo) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--ql-*`). |
| [`quillo.css`](quillo.css) | Tokens plus every component's CSS, scoped under `.ql` with `ql-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,100..900&family=DM+Mono:wght@400;500&family=Inter+Tight:wght@400;500;600&family=Just+Me+Again+Down+Here&display=swap">`
2. Link `quillo.css` and wrap the part of your page that uses the system in `<div class="ql">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="ql-components-js">`, and any that draw SVG art need its `<svg id="ql-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header
- Buttons, chips & tags
- Type & hand notes
- Selection boxes
- Hero canvas
- Cursor tags & stickers
- Thinking bubble
- Polaroid board
- Skill stickers
- Feature tabs
- Googly blob
- Start panel
- Ruler footer

## Conventions

**Typography**

- Four voices, never mixed within one line. .ql-display is Archivo 900 at font-stretch 118%, uppercase, -.03em, line-height .82: the wordmark (.ql-name at --ql-name) and section heads (--ql-display-xl). Text is Inter Tight (--ql-font-body) at 500 with -.03em tracking for ledes (--ql-lede), statements (--ql-statement) and card headings (--ql-h3).
- .ql-mono is DM Mono 500, uppercase, -.03em at --ql-label: navigation, buttons, tags, kickers, clocks, file names and status lines. .ql-hand is Just Me Again Down Here for asides only (a greeting, a section kicker, polaroid captions), usually followed by the three-stroke pen underline SVG.
- Small drawn icons can sit inside a sentence as .ql-inl spans (height 1em): a pencil, a star, the owl, a tick. Keep it to one or two per sentence.

**Canvas & selection**

- Sections sit on graph paper: add .ql-grid-bg (--ql-grid lines every --ql-grid-size) to the section, never to cards. Cards and panels are flat colour on top of it.
- The selection box is the signature: wrap one important word or phrase per screen in .ql-name-box (a --ql-select cyan frame) with four <i class="ql-h ql-tl|ql-tr|ql-bl|ql-br"> handles. The small version is .ql-whats-up (2px ink frame, white handles, tipped -10deg). Pictures in feature cards use .ql-frame with a .ql-bd border and four handle <i>s coloured by --ql-frame-line and --ql-frame-bg.
- Floating annotations are design-tool artefacts: .ql-cursor-tag with an outlined pointer (.ql-ptr from #ql-ptr), .ql-bubble-avatar for the owl, tilted .ql-sticker tints and the yellow .ql-note. Keep them at the edges of a section; below 980px the page hides them.

**Color**

- Paper and ink carry everything; lines are --ql-line, muted text --ql-muted. The four accents are used as solid blocks (skill stickers, feature cards, cursor tags) with ink text, except pink and ink blocks, which take white text.
- Cyan is the tool colour: selection frames, the active nav link, the icon well of the main button, the thinking bubble and the reaction. The -l tints are for soft surfaces only (hover washes, stickers, avatar bubbles). Brown (--ql-brown) is reserved for the call-to-action panel.
- Feature cards cycle cyan, ink, yellow, pink; each card's tags and file chip invert its own colours.

**Shapes & pictures**

- Corners are square by default: buttons, cards, stickers, tags and selection boxes have no radius. Radii are deliberate exceptions: the chat-bubble corner set (--ql-r-bubble, --ql-r-tag, --ql-r-avatar, square on the speaker's corner), the comment card (--ql-r-comment) and the brown panel (--ql-r-panel).
- Feature cards hang from a .ql-tab whose inverted curved corners are clip-path paths; set the tab's offset with a .ql-space spacer and --ql-tab-left: block to show the left curve.
- Every picture is inline SVG in flat accent colours with 2-4px ink outlines: the owl mascot (#ql-avatar), sparks, chevrons and the feature scenes. Polaroids are white with a --ql-shadow-photo drop and a handwritten caption.

**Motion**

- Playful and springy: hovers use --ql-ease-spring (letters hop and turn pink, skills tip, stickers straighten, the CTA box straightens and its handles swell); the main button's chevrons swap on --ql-ease-swap over --ql-dur-slide.
- Ambient loops are slow: the ruler slides (--ql-loop-ruler), cursor tags float (--ql-loop-float), the blob turns (--ql-loop-spin) and blinks, status dots pulse and ring.
- Interaction lives in the component script: drag .ql-polaroid with the pointer (it straightens while carried), .ql-eye follows the pointer anywhere on the page, [data-ql-clock] ticks, [data-ql-react] toggles its count. With prefers-reduced-motion every loop and transition stops.

**Accessibility**

- Decorative SVG (sparks, pen strokes, the ruler, shapes in the panel) stays aria-hidden or text-free; give the owl and feature scenes role="img" and an aria-label when they carry meaning.
- The Menu button toggles aria-expanded; the reaction button sets aria-pressed. Handwriting is never the only place information lives, and white text appears only on pink, ink and brown.
- Drag is a bonus, not a requirement: polaroids are complete where they sit, and nothing on the page needs a drag to be read.

## Extracted from

- [Quillo AI Tutor Page](../../pages/quillo-ai-tutor-page) · [live](https://instalanding.ai/demos/quillo-ai-tutor.html)

Every system is extracted from a real, working page: the components are its markup, not a redraw.

MIT.
