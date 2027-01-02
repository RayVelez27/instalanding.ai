# Kind Swarm V2 · design system

`kind-swarm-v2@2.0.0` · 18 components · 70 tokens · light

Flame, lime and ink bands of op-art rings, Stardos Stencil set huge over light italics, 3px ink outlines with hard shadows that press flat on click, and nine robots with neon signs you can poke. Includes a swaying staff badge, a crew list that fills its card and a queue you can approve. Extracted from the Social Work Agent Swarm Landing Page V2. Robot design inspired by Aleksander Malin (CC BY 4.0).

![Kind Swarm V2 design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/kind-swarm-v2](https://instalanding.ai/systems/kind-swarm-v2) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--ks-*`). |
| [`kind-swarm-v2.css`](kind-swarm-v2.css) | Tokens plus every component's CSS, scoped under `.ks` with `ks-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Stardos+Stencil:wght@400;700&family=IBM+Plex+Sans+Condensed:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=IBM+Plex+Mono:wght@500;600&display=swap">`
2. Link `kind-swarm-v2.css` and wrap the part of your page that uses the system in `<div class="ks">`.
3. Copy components from `specimen.html`. Interactive ones need the small script in its `<script id="ks-components-js">`, and any that draw SVG art need its `<svg id="ks-defs">`.
4. Change the look by editing the tokens, not the components.

## Components

- Buttons
- Type
- Ring patterns
- Robots
- Staff badge
- Menu
- Marquee
- Tile wall
- Stats
- Steps
- Filter pills
- Crew list and card
- Approval queue
- Next-step link
- Chips
- Rule cards
- Pricing plans
- Closing band

## Conventions

**Typography**

- Display: Stardos Stencil 700, uppercase, line-height .9 (.ks-tall), set very large (--ks-display-*). Pair it with a light italic IBM Plex Sans Condensed second line (.ks-it).
- Labels: IBM Plex Mono 500, 14px, uppercase, letter-spacing .14em (.ks-eye), e.g. "02 / The crew".
- Body: IBM Plex Sans Condensed 400-700 at 16-20px; soft text uses --ks-text-soft on paper and --ks-on-ink-soft on ink.

**Layout**

- Full-bleed bands alternate flame rings, lime rings, paper and ink, with 3px ink rules between them, --ks-gutter at the sides and --ks-section-y above and below.
- Outline everything in ink (--ks-border 3px) and give raised things a hard offset shadow (--ks-shadow, --ks-shadow-sm): never a blurred one.

**Patterns**

- Ring backgrounds: .ks-rings plus a colour class (.ks-hero-rings, .ks-lime-rings, .ks-ink-rings), or .ks-rings .ks-stage .ks-st1 to .ks-st8 for the pastel stages. The pattern reads --c1, --c2 and --s, so any band can be re-coloured.
- Robots are images in <svg id="ks-defs">: show one with <svg class="ks-bot" viewBox="0 0 360 520"><use href="#ks-bot-1"></use></svg>, 0 for the lead and 1 to 8 for the agents. viewBox="74 60 132 132" frames the face.
- Each agent keeps its own stage colour everywhere: agent 1 on .ks-st1, agent 2 on .ks-st2, and so on.
- The robot design is inspired by "XYZschool HW: Detailing" by Aleksander Malin (CC BY 4.0). Keep that credit when you use the robots.

**Motion**

- Buttons lift 2px and grow their shadow on hover, and press flat on :active, in --ks-dur-press.
- Robots grow slightly on hover and hop when poked (--ks-dur-hop). The badge sways on --ks-dur-swing and stops under the pointer.
- The marquee loops over --ks-dur-marquee and pauses on hover.

**Accessibility**

- Focus is a 3px --ks-focus outline offset 4px on every link and button.
- Robots are aria-hidden images inside real, labelled buttons; filters and crew names use aria-pressed; the queue count is announced politely.
- prefers-reduced-motion stops every animation and transition inside .ks.

## Extracted from

- [Social Work Agent Swarm Landing Page V2](../../pages/social-work-agent-swarm-landing-page-v2) · [live](https://instalanding.ai/demos/kindswarm-casework-v2.html)

Every system is extracted from a real, working page: here the components are clean, hand-written markup with the page's own values, icons and character-painting code.

MIT.
