# Mnemo V2 · design system

`mnemo-v2@2.0.0` · 14 components · 88 tokens · dark

A loud, physical language for AI infrastructure, developer tools and gaming products, where every surface is a part of an arcade cabinet. Panels are moulded black rubber with scuffs, values sit in recessed wells, the one thing to notice is a slab of blue stone in a double orange frame, and instructions are flat yellow cards with a red header. Light has meaning: yellow tube light for edges and scores, cyan for anything you operate. Buttons are domes in a black collar that travel 4px when pressed, in red, white and blue. Life bars carry the data, from the meters drifting around the yellow-ringed aperture to the budget fader in the eviction console. Headlines are Barlow Condensed 900 italic with one phrase in a fire gradient, copy is Barlow, and Press Start 2P is kept for numbers. Every texture is a procedural token. Extracted from the Recessed Aperture Hero Page V2.

![Mnemo V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/mnemo-v2](https://instalanding.ai/systems/mnemo-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--mn-*`). |
| [`mnemo-v2.css`](mnemo-v2.css) | Tokens plus every component's CSS, scoped under `.mn` with `mn-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,700;0,900;1,900&family=Barlow:wght@400;500;600;700&family=Press+Start+2P&display=swap">`
2. Link `mnemo-v2.css` and wrap the part of your page that uses the system in `<div class="mn">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="mn-components-js">`, and any that draw SVG art need its `<svg id="mn-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Dome buttons & chips
- Rubber, wells, plate & switches
- Recessed aperture hero
- Prompt bar
- Terminal window
- Logo strip
- Nav bar & menu panel
- Section head & button cards
- Score strip
- Instruction cards
- Eviction console
- Plans on the fence
- FAQ
- Skyline finale & footer

## Conventions

**Materials**

- Ask which cabinet part an element would be, then use that surface. .mn-nm.mn-nm--offset is raised rubber (--mn-raised) for anything that holds content; .mn-nm--inset is a well (--mn-sunk) for inputs, tab trays, prices and scores; .mn-step is the flat yellow instruction card.
- .mn-plate (stone, --mn-plate-frame) marks the one thing to notice. Use it once per screen: the featured plan, the newsletter card.
- Black plastic and rubber are scuffed: put --mn-tx-wear at 0 0 / 512px first in the background list. --mn-tx-stone, --mn-tx-fence, --mn-tx-dots (takes currentColor) and --mn-tx-scan are the other textures. Never use a photo.

**Light & colour**

- Yellow light (--mn-lit-yellow, --mn-led) is for edges and results: the aperture ring, the scrolled nav, scores. Cyan light (--mn-lit-cyan) is for things you operate: the prompt bar, the console, a focused field and every focus ring. Don't swap them.
- Red, white and blue are buttons. --mn-card yellow marks a selected tab, the current menu row and instruction cards, always with --mn-on-light or --mn-card-ink text.
- Copy is --mn-text, then --mn-text-2 for body and --mn-text-3 for quiet notes. --mn-orange is for eyebrows and the plate frame.

**Dome buttons**

- .mn-btn is red and primary; add .mn-btn--ghost for white and .mn-btn--blue for blue. A new colour needs only --mn-c (face), --mn-h (highlight) and --mn-l (shade).
- One red dome per group. Leave at least 20px between domes: the black collar and the 5px side need the room.
- Pressed is a 4px drop into the collar over --mn-press. Hover only brightens; nothing lifts.

**Life bars**

- <span class="mn-bar" style="--mn-v:.66"> shows a level from 0 to 1, yellow over red. Set --mn-f: var(--mn-teal) for a second series. Use it for progress, usage and budgets before reaching for a percentage.
- The fader (.mn-track) is the same bar 30px tall with a chrome thumb and a real range input laid over it. Put its value beside it in pixel type (.mn-readout b).
- Decorative bars in the hero are .mn-piece inside a .mn-layer with data-mn-depth. They stay at the sides so nothing crosses the headline.

**Typography**

- Headlines are --mn-font-disp 900 italic, uppercase, line-height .86 to .94, at --mn-display, --mn-h2 or --mn-h2-card. One phrase per headline may be an <em> in --mn-fire; give it a little side padding so the italic isn't clipped.
- Card titles and buttons are Barlow Condensed 700 uppercase, upright. Body copy is Barlow at --mn-body-size or --mn-lead, never condensed and never uppercase.
- Press Start 2P (--mn-font-hud) is for numbers, prices, ids and one-word status. Never set a sentence in it.

**Layout & motion**

- Content sits in .mn-wrap (--mn-wrap); sections are .mn-sec. The nav, scrim and panel are position:absolute in the system and ship inside .mn-navframe; on a page, drop the frame, pin .mn-nav with position:fixed and add .mn-scrolled once the page scrolls 24px.
- Motion is mechanical: the ring strikes like a tube (--mn-dur-strike, stepped), headline lines slam in (--mn-dur-slam, --mn-slam), status blinks in steps. Bars drain slowly over --mn-dur-drain.
- Under prefers-reduced-motion the bars hold at 70%, nothing slams or flickers and the parallax never starts.

**Accessibility**

- Wire, disc and bars in the hero are aria-hidden. A bar that carries a value needs role="img" and an aria-label, or the number in text beside it.
- Switches are buttons with aria-pressed; prompt modes are role="tab" with aria-selected; the burger has aria-expanded and Escape closes the panel; the verdict is aria-live.
- Focus is a 3px cyan outline. On yellow cards set outline-color to --mn-on-light.

## Extracted from

- [Recessed Aperture Hero Page V2](../../pages/recessed-aperture-hero-page-v2) · [live](https://instalanding.ai/demos/mnemo-context-window-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
