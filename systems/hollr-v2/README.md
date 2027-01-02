# Hollr V2 · design system

`hollr-v2@2.0.0` · 15 components · 66 tokens · dark

An old instant messenger remade as blow-up toys. Every object is a glossy gel cushion in a black vinyl tube with one hard highlight: window frames, buttons, chips, lamps and twenty icons, baked into small nine-slice pictures that stretch to any size. Headlines are live text that a script inflates word by word in pearl, lilac, violet or magenta. Purple carries everything, magenta marks the main action, and gold and green appear only as lamps. Bagel Fat One over Neuton, with Verdana inside the windows. Extracted from the Retro Messenger Agent Page V2.

![Hollr V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/hollr-v2](https://instalanding.ai/systems/hollr-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--hl-*`). |
| [`hollr-v2.css`](hollr-v2.css) | Tokens plus every component's CSS, scoped under `.hl` with `hl-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bagel+Fat+One&family=Neuton:ital,wght@0,400;0,700;1,400&display=swap">`
2. Link `hollr-v2.css` and wrap the part of your page that uses the system in `<div class="hl">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="hl-components-js">`, and any that draw SVG art need its `<svg id="hl-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Navigation
- Gel buttons
- Lamps & badges
- Inflated icons
- Puffed heading
- Messenger window
- Agent run
- Feature cards
- Step windows
- Search & ask
- Help chat
- Contact list
- Sign-up panel
- Toast
- Footer

## Conventions

**Inflated plastic**

- Every object is a gel cushion in a black vinyl tube (--hl-vinyl) with one hard highlight near the top. Use the baked pictures (--hl-a-* at the end of the CSS): --hl-a-frame for windows, --hl-a-btn-* and --hl-a-chip-* for buttons, --hl-a-cushion for soft panels, --hl-a-gel-* for bars and meters, --hl-a-m-* for lamps.
- Frames, buttons and panels are nine-slice border images, so they stretch to any size. border-image ignores border-radius: skins sit on ::before, and windows put their fill inside the frame with --hl-r-in.
- The pictures' colours are baked. Changing --hl-p1 or --hl-p2 recolours flat parts only, so swap a part's picture to change its plastic: --hl-skin on a button, --hl-gel on a title bar.

**Typography**

- Headlines are Bagel Fat One in sentence case, inflated by the script: put data-hl-puff="pearl" (lilac, violet, magenta) on the text and data-hl-em="word:magenta" for single words. Use it for headlines, step numbers and the wordmark only, at 36px and up.
- Card and panel titles are plain Bagel Fat One in --hl-title. Ledes, card copy and answers are Neuton (--hl-font-copy) from 16px; everything inside a window is Verdana at 10.5 to 14px, with bold Tahoma on buttons.
- Kickers are Neuton capitals, widely spaced, in --hl-haze.

**Colour**

- Purple does the work: night page, lilac windows, violet plastic. Magenta is for the one main action and the last step of a series. Gold and green are lamps, never surfaces.
- Keep reading text inside pale windows in --hl-text or --hl-muted. On the night page use --hl-lede.

**Layout**

- Content lives in vinyl windows on the night page. Width is .hl-wrap (--hl-page-max, --hl-gutter) and sections sit --hl-section-y apart. Feature grids go 3, 2, 1 at 980px and 680px.
- Panes inside a window are white wells (--hl-shadow-well) set --hl-pane-gap apart. Give a framed window about 8px of clear space for its shadow.

**Motion**

- Plastic squashes: buttons go to 1.05 by .97 on hover and .97 by .88 when pressed, on --hl-squish. Icons and inflated words jiggle once on hover (hl-jelly).
- Messages rise over --hl-dur-msg, Nudge shakes the window twice, and the glow behind the main window speeds up while an agent runs. Under prefers-reduced-motion everything is at its end state.

**Accessibility**

- Inflated words stay real text with the canvas behind them, aria-hidden. Without the script the plain heading shows.
- The mode switch is a radio group with aria-checked, tool chips use aria-pressed, questions use aria-expanded, and the conversation is a live region.
- Focus is a 2px --hl-gold outline. Icons are aria-hidden, so give a button with only an icon its own label.

## Extracted from

- [Retro Messenger Agent Page V2](../../pages/retro-messenger-agent-page-v2) · [live](https://instalanding.ai/demos/hollr-messenger-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
