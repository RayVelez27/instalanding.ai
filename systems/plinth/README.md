# Plinth · design system

`plinth@1.0.0` · 17 components · 76 tokens · light

A light, gallery-quiet language for AI products that want to be shown like an object: warm limestone grounds (#F4F4F1, a cool #E6E2D8 tone and paper #E2E5E3), ink #22252E mixed down into every muted text and hairline, and one brass (#7F5F27, lit to #C9A462 in the pictures). Headings, prices, figures and quotes are Source Serif 4 at weight 300, set tight, with an italic phrase in brass; text is Hubot Sans, and every label, pill and link is its wide caps (stretch 112%, +.07em). Shapes are square and drawn in 1px hairlines: buttons whose ink wipes up from below while a corner mark stretches, pills joined by a wire with a running brass signal, dimension lines over pictures. Its signature is the plinth: a white store console, a frosted autonomy ring and a dark onyx approval card set as HTML layers at depths in a preserve-3d world sized in em, standing on a marble and brass plinth in window light (one SVG), rising in once, floating and tilting toward the pointer. Around it: an exploded plate stack (brass, a drafting grid and a hatch under the picture, dashed guides from its corners), a blueprint contact sheet whose frames draw in, a hairline pricing row whose featured plan fills with brass, onboarding hung on a wire that lights to a sideways scroll, a greyscale team register on the cool tone, a results chart drawn from its axis numbers and a brass footer with a fitted wordmark. Extracted from the Plinth AI Merchant Agents page.

![Plinth design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/plinth](https://instalanding.ai/systems/plinth) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--pl-*`). |
| [`plinth.css`](plinth.css) | Tokens plus every component's CSS, scoped under `.pl` with `pl-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hubot+Sans:wdth,wght@75..125,300..800&family=Source+Serif+4:ital,opsz,wght@0,8..60,300..600;1,8..60,300..500&display=swap">`
2. Link `plinth.css` and wrap the part of your page that uses the system in `<div class="pl">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="pl-components-js">`, and any that draw SVG art need its `<svg id="pl-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Rail
- Buttons, pills & links
- Type
- Plinth hero
- Console cards
- Layer stack
- Merchant case
- Blueprint sheet
- Plans
- Lit-wire onboarding
- Team
- Voices
- Results chart
- FAQ
- Journal
- Contact
- Footer & wordmark

## Conventions

**Typography**

- Two faces with fixed jobs: Source Serif 4 at weight 300 for every heading, price, figure and quote (.pl-h-xl, .pl-h-l, .pl-h-m, .pl-h-s; -.01em to -.035em, line-height about 1), Hubot Sans for text. An <em> inside a heading is italic and brass (--pl-accent); use one per heading at most.
- Every label, pill, link, tag and table key is .pl-cap: Hubot Sans 500 at --pl-cap, font-stretch --pl-cap-stretch, uppercase, +--pl-cap-track. The brand and the footer wordmark are Hubot 700 at --pl-brand-stretch.
- Ledes are .pl-lead in --pl-soft; captions and secondary text use --pl-muted. Both are mixes of --pl-ink, so recolouring the ink recolours them.

**Color & material**

- Grounds are --pl-page (the wall, --pl-bg, with the --pl-grain film) and --pl-cool for a quieter tone section (.pl-tone-cool). Lines are 1px --pl-line or --pl-line-strong; there are no fills behind cards, only hairlines.
- Brass is the only colour: --pl-accent for buttons, the active pill, the lit wire, chart lines, the featured plan and the footer; the lighter --pl-brass family (deep, pale, wash, edge) only inside the console and the pictures.
- Marble and brass are materials, not flat colours: the plinth, the products and the case pictures are SVG gradients from the shared library (#pl-defs: wall light, gold, the products and the portrait bust). Reuse them with <use href="#pl-…">; green (--pl-live) and rose (--pl-rose) only appear inside console UI as status.

**Shape, the plinth & 3D**

- Page shapes are square (--pl-r is 0) and pills are round (--pl-r-pill). Buttons are .pl-btn plus .pl-btn-accent or .pl-btn-line with an <i class="pl-corner"> mark; .pl-btn-block stacks the label under the corner.
- Console UI is the only rounded thing: it is sized in em (1em is one console unit), with --pl-r-console, --pl-r-float and --pl-r-card radii and the --pl-shadow-console / -glass / -dark lifts. Set the font-size of .pl-hx (the hero does it from its container) or .pl-console-set to scale a whole console.
- The plinth scene is .pl-hx: an SVG back (.pl-hx-back) for the light, arc, marble and brass, then .pl-hx-world (preserve-3d, tilted by --pl-tilt-x / --pl-tilt-y) holding .pl-hx-l layers placed in em with --z for depth. The layer stack is .pl-stack with .pl-plate kinds (.pl-is-field, .pl-is-grid, .pl-is-hatch, .pl-is-dots) at translateZ(--n × gap) and four .pl-guide corners.

**Motion**

- One page ease, --pl-ease (cubic-bezier(.7,0,.2,1)), for wipes, fills, plate slides and frame draws; --pl-ease-rise for the console's rise and tilt. Durations run from --pl-dur-color to --pl-dur-float.
- Ambient loops are slow and few: console layers float out of phase (--fd), the brass orb pings, the hero wire's signal runs, the rail figure's plates breathe. Everything else plays once when it comes into view: blueprint frames draw, the featured plan fills.
- The onboarding wire is lit by scroll, not time: its scaleX is the track's scroll progress and each .pl-step-pill gets .pl-is-on as the light passes it. Under prefers-reduced-motion every loop and transition stops and components rest in their finished state.

**Accessibility**

- Scenes are role="img" with a label (the plinth, every product picture); their layers, plates, guides, frames and wires are aria-hidden.
- The rail's menu button carries aria-expanded and swaps its label; team rows and FAQ questions are buttons with aria-expanded; the onboarding track is a focusable region that scrolls with the arrow keys, a drag or touch.
- Focus is a 1px brass outline offset 3px. Body copy stays in --pl-ink or --pl-soft on the wall; --pl-muted is for captions only.

## Extracted from

- [Plinth AI Merchant Agents Page](../../pages/plinth-ai-merchant-agents-page) · [live](https://instalanding.ai/demos/plinth-merchant-agents.html)

Every system is extracted from a real, working page: the components are its markup, not a redraw.

MIT.
