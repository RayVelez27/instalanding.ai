# Meridian V2 · design system

`meridian-v2@2.0.0` · 14 components · 59 tokens · light

Big rounded white panels on a light grey page, oversized tight Inter headlines, padded coral buttons, soft app windows, and a cast of five fabric characters painted entirely in code. Extracted from the LED Metro Tech Storefront V2 landing page; it replaces the first Meridian system.

![Meridian V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/meridian-v2](https://instalanding.ai/systems/meridian-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--md-*`). |
| [`meridian-v2.css`](meridian-v2.css) | Tokens plus every component's CSS, scoped under `.md` with `md-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@100..125,300..900&family=Inter:opsz,wght@14..32,400..800&display=swap">`
2. Link `meridian-v2.css` and wrap the part of your page that uses the system in `<div class="md">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="md-components-js">`, and any that draw SVG art need its `<svg id="md-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Hanging menu
- Hero on the branch
- Fabric characters
- Plush buttons
- Headlines
- Chips & tags
- App tiles
- Assistant window
- Use-case tabs
- Numbered cards
- Story switcher
- Offer cards
- FAQ as a chat
- Footer

## Conventions

**Typography**

- Headlines are Inter 800 at 80-120px, tracked -5% with line-height 0.9. Two lines at most, ending in a full stop.
- Titles are Inter 600 at 24-32px; body copy is Inter 400 at 16px in --md-gray, about 46 characters wide.
- Archivo, wide and heavy, is saved for the wordmark, the quote marks and the page-wide footer headline. Small labels are Inter 600 at 12px in spaced capitals.

**Layout**

- Every section is its own --md-panel with 48px corners, 8px apart on the grey page. The gap is the divider; don't add rules between sections.
- Inside a panel, cards are --md-well with 32px corners and a 1px --md-line outline. Radii step down with size: 48, 32, 24, 16, 12, 8.
- Components respond to their own width, so they fit a column as well as a page; most fold to one column at 720px.

**Color & depth**

- Coral is the only accent: buttons, numbers, progress and underlines. One coral button per panel.
- Only buttons look padded (--md-plush with --md-plush-light). Cards stay flat, and windows or raised cards get one soft shadow.
- The five fabric colors belong to the characters and their progress bars, never to text or backgrounds.

**Characters**

- Place one with <canvas class="md-art" data-md-art="lav"> inside .md-fig. The names are lav, sage, sunny, indigo, coral, team and branch; the script paints them at any size.
- Each character stands for one idea across a page: the same face in the card, the chat and the progress row.
- They sit on a baseline or stand in for an avatar. Don't rotate, recolor or crop them.

**Motion**

- Interface movement eases on --md-ease-out; characters, tiles and speech bubbles use --md-ease-spring, which overshoots a little.
- Tilted cards straighten on hover, buttons lift 2px and press to 97%, characters squash once.
- prefers-reduced-motion stops every animation, the typed request and the moving progress bars.

**Accessibility**

- The menu and FAQ questions are buttons with aria-expanded; use cases are real tabs with arrow keys; stories use aria-pressed.
- Canvases are aria-hidden, so name the character on its wrapper when it carries meaning.
- Use --md-coral-deep for small coral text: --md-coral is for large type, icons and fills.

## Extracted from

- [LED Metro Tech Storefront V2](../../pages/led-metro-tech-storefront-v2) · [live](https://instalanding.ai/demos/led-metro-tech-storefront-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
