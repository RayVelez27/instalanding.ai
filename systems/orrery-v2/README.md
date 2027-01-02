# Orrery V2 · design system

`orrery-v2@2.0.0` · 15 components · 63 tokens · dark

A crafted, physical language for AI products, research tools and anything that sells precision, made from one object: a brass orrery with enamel planets. Grounds alternate deep bronze and brushed brass. Cards are glossy enamel in planet colours inside five stacked rings of turned metal, and the recommended one is polished brass. Hubot Sans set wide and uppercase reads as engraved lettering over Instrument Sans. Nothing is illustrated or photographed: a 3D instrument built in code supplies every picture, from a candelabrum that lights one path to servers sealed under a glass dome, and the team appears as planets on stems. Simple 2D versions draw first and stay when 3D isn't available. Extracted from the Orrery Reasoning Engine Page V2.

![Orrery V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/orrery-v2](https://instalanding.ai/systems/orrery-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--or-*`). |
| [`orrery-v2.css`](orrery-v2.css) | Tokens plus every component's CSS, scoped under `.or` with `or-` class names, so it can't restyle anything else on your page. |
| [`instrument.js`](instrument.js) | The 3D instrument, loaded by the specimen when it is needed. Keep it beside the page that uses it. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hubot+Sans:wdth,wght@100..125,500..700&family=Instrument+Sans:wght@400..700&display=swap">`
2. Link `orrery-v2.css` and wrap the part of your page that uses the system in `<div class="or">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="or-components-js">`, and any that draw SVG art need its `<svg id="or-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Header & menu
- Buttons & controls
- Enamel, brass & bezels
- Headline pairing
- Tile-strip hero
- Dial statement & ticker
- Instrument pictures
- Enamel stage cards
- Live stage & views
- Figures & enamel tubes
- Split testimonial cards
- Plans & period switch
- FAQ
- Planet portraits
- Request form & footer

## Conventions

**Grounds & metal**

- Alternate two grounds down the page: <section data-or-tone="dark"> is bronze, data-or-tone="light" is brushed brass with --or-sheen and --or-brass-tex. The tone sets --or-fg, --or-fg2 and --or-line, and everything inside reads those. For a toned box that isn't a section use .or-panel.
- Edges are turned metal, never a plain border: --or-bezel around pictures (.or-slot), --or-rim-card around cards. Give a card at least 8px of room on each side for its rings.
- Brass is for things you press or pick: buttons (--or-metal), the chosen side of a switch, the recommended plan. On brass grounds use .or-btn--dark.

**Enamel**

- A card's colour is a planet: .or-card is neptune, then --uranus, --mars, --saturn, --iron and --brass. For a new one set --or-c1 (top) and --or-c2 (bottom), the second about a third darker.
- Uranus, saturn and brass take --or-ink text; the rest take --or-pearl. Don't put two cards of the same colour side by side, except iron around the brass plan.
- Bars are enamel tubes: .or-tube with a fill to --or-v in --or-en.

**Typography**

- Heads are Hubot Sans 600, uppercase, font-stretch 112% (.or-h2). The hero word goes to 125% in --or-lettering with --or-grain blended in; figures and prices to 118%.
- Statements and quotes are .or-h3: Hubot 500 in sentence case, with the second sentence in .or-soft. Labels are .or-tag, 13px Hubot capitals, often in parentheses, ember on dark.
- Body copy is Instrument Sans at --or-body; ledes stop at 40ch in --or-fg2.

**Pictures**

- Never use photos or icons for big moments: put <canvas data-or-art="name" data-or-seed="n"> in an .or-slot or any sized, positioned box. Scenes: orrery, deliberate, memory, agents, vision, deploy, plate, zodiac, collars. Close-ups: sunmacro, jupiter, mars, saturn. Portraits: venus, earth, neptune, uranus.
- data-or-enamel="top,bottom" sets a tile's background. Small planets are <canvas class="or-orb" data-or-orb="saturn">.
- The 3D pictures come from instrument.js beside the specimen (540 KB, three.js inside), loaded once when a picture needs it. Copy it into your project and set window.ORRERY_SRC to its URL before the component script. Until it arrives, and without WebGL, 2D versions show.
- The instrument's design follows a CC BY 4.0 model: keep the line "Instrument design after Solar System Model (Orrery) by Smoggybeard, CC BY 4.0" wherever you use its pictures.

**Motion**

- Everything eases on --or-ease: link rules grow over --or-dur-rule, the menu drops over --or-dur-menu, pictures zoom to 1.045 over --or-dur-zoom. Brass brightens on hover and sinks 1px when pressed.
- The instrument carries the rest: slow orbits, one path lighting, a medallion waiting. Canvases draw only while on screen, and resolution drops in steps on a slow GPU.
- Under prefers-reduced-motion every canvas is one still frame, tiles and ticker stop and the pause key is hidden.

**Accessibility**

- Canvases that carry meaning have role="img" and a label saying what is shown; decorative ones are aria-hidden. Changing the stage's view updates its label.
- The plus has aria-expanded, closed menus are inert and Escape closes them. View, switch and pause keys use aria-pressed; questions use aria-expanded.
- Forms have visible labels and a role="status" line, and send nothing until you wire them up.

## Extracted from

- [Orrery Reasoning Engine Page V2](../../pages/orrery-reasoning-engine-page-v2) · [live](https://instalanding.ai/demos/orrery-engine-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
