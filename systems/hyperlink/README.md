# Hyperlink · design system

`hyperlink@1.0.0` · 23 components · 67 tokens · light

A soft retro-desktop language for communities, forums, fan sites, Discord-style hubs and playful AI companions: periwinkle wallpaper (#87A8D4) on a 20px sheen grid, paper windows (#F9F9F9) with a 35px squircle corner, a 2px ink outline (#435E99) and a two-step hard drop (blue, then ink), and 25px titlebars in blue, pink or green that carry a file name and three working controls. Type is 8px Press Start 2P set uppercase for everything, with titles in Silkscreen and subtitles in Pixelify Sans, both filled in colour and outlined in ink; the Phosphor icons are outlined the same way. Accents are pink (#F77779) and mint (#63A88A) over their pastel partners. Everything works: windows roll up, wiggle and close to a taskbar, a start menu scrolls to its windows, the radio plays a track list, the chat answers, the calendar pages, the installer loops, toasts pop, settings recolour the kit and a shutdown screen ends the session. A pixel cat in a hoodie stands in as the render.

![Hyperlink design system](poster.jpg)

The full board, every component at once: [preview.jpg](preview.jpg)

**Explore it live:** [instalanding.ai/systems/hyperlink](https://instalanding.ai/systems/hyperlink) — every component rendered, a token playground and COPY FOR AGENT.

## Files

| File | What it is |
| --- | --- |
| [`specimen.html`](specimen.html) | Every component live in one file. Each is a `<section data-component>`; the markup inside `.sp-demo` is the component. Opens from disk. |
| [`tokens.css`](tokens.css) | The design tokens as CSS custom properties (`--hk-*`). |
| [`hyperlink.css`](hyperlink.css) | Tokens plus every component's CSS, scoped under `.hk` with `hk-` class names, so it can't restyle anything else on your page. |

## Use it

1. Load the fonts: `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Silkscreen:wght@700&family=Pixelify+Sans:wght@700&display=swap">`
2. Link `hyperlink.css` and wrap the part of your page that uses the system in `<div class="hk">`.
3. Copy components from `specimen.html`. Interactive ones need the small script at the end of the specimen.
4. Change the look by editing the tokens, not the components.

## Components

- Ticker
- Forum ad
- Affiliate windows
- Windows
- Section titles
- Buttons, chips & 88x31s
- Desktop
- Radio player
- Chat
- Profile card
- Error dialog
- Notepad
- Calendar
- Staff list
- Stat tiles
- Latest threads
- Guidebook tabs
- Installer
- Login form
- Settings
- Taskbar & start menu
- Toasts
- Shutdown screen

## Conventions

**Typography**

- Everything inside .hk is 8px Press Start 2P (--hk-font-pixel at --hk-ui) set uppercase in --hk-ink, line-height 10-12px. Keep body copy short: pixel caps are for labels, messages and lists, not paragraphs.
- Titles are Silkscreen 700 (--hk-font-title): the wordmark at --hk-display / --hk-display-sm, section heads at --hk-section, figures at --hk-stat. They are filled in a colour (blue, pink or paper) and outlined with -webkit-text-stroke: var(--hk-border) var(--hk-ink); add the same stroke and stroke-width to anything with SVG icons inside.
- Subtitles (month names, percentages) are Pixelify Sans 700 (--hk-font-sub) with a 1px ink outline.

**Windows & composition**

- Every surface is a window: <div class="hk-window hk-mod"> with a .hk-window-top (a <div> holding the file name, then minus, cards and x icons) and a .hk-window-bot. Name windows like files: something.exe, rules.txt, events.cal.
- Windows have a 2px ink outline (--hk-border), the --hk-r-window squircle (corner-shape: squircle) and --hk-shadow-window, a hard two-step drop with no blur. Smaller tiles use --hk-shadow-tile, buttons --hk-shadow-btn. Never add soft shadows.
- Titlebars are blue by default; .hk-pink and .hk-green recolour them. Reserve pink for errors and alerts and green for progress and calendars.
- Lay windows on the wallpaper (--hk-wallpaper with --hk-wallpaper-size) or the --hk-page grey, in a .hk-grid that wraps them with --hk-grid-gap-y / --hk-grid-gap-x. Windows are fixed widths (290-470px), not fluid columns.

**Color**

- Five pairs: paper and ink for every surface and line, blue and blue-deep for wallpaper and titlebars, pink and pink-deep, mint and mint-deep. The pastel half fills chips, bubbles, rows and tiles; the deep half fills buttons, bars and outlined titles.
- Outlines and text are always --hk-ink. Recolour by changing tokens on any .hk element: the shadows and the wallpaper are re-declared on .hk, so they follow.

**Icons & art**

- Icons are Phosphor (fill and bold) from the #hk-defs sprite: <i class="hk-ic hk-ic-star"><svg aria-hidden="true"><use href="#hk-i-star-fill"/></svg></i>. They size with font-size and colour with color; outlined icons take the text-stroke rule of their container. Include the defs once per page.
- --hk-render is the character art (a pixel cat, as a data URI). Components crop it with background-position and size: swap the token for your own transparent PNG or SVG to change the mascot everywhere.

**Motion**

- Motion is small and toy-like: buttons lift 1px on hover (--hk-dur-press) and press flat; icons hop; windows pop in (--hk-dur-pop), wiggle (--hk-dur-wiggle) and flash (--hk-dur-flash) when restored; toasts slide out (--hk-dur-out). Loops are the ticker, marquees, the equaliser, the typing dots and blinking carets in --hk-step.
- Add .hk-still to any .hk to pause every loop (the settings' animations switch does this). Under prefers-reduced-motion the loops pause and marquees show their text in place.

**Behaviour & accessibility**

- The component script is delegated from the document, so components added later work: window controls, [data-hk-toast] buttons, [data-hk-close], desktop icons (double-click opens [data-hk-open]), the radio, chat and login forms, calendar carets, the installer, settings switches, the start menu ([data-hk-go] takes a CSS selector to scroll to) and [data-hk-shutdown].
- Closing a window parks it as a chip in the first .hk-task-items on the page; with no taskbar it returns by itself. Toasts and the shutdown screen live in their own .hk layer on <body>. Add .hk-pinned to fix the taskbar to the viewport.
- Icons are aria-hidden: give icon-only controls an aria-label. Keep 8px text at --hk-ink on paper or pastel for contrast, never on the deep colours except paper text on titlebars and buttons.

## Source

Built from a standalone HTML file rather than one of the pages in this library: the components are that file's markup, not a redraw.

- Fonts: Press Start 2P, Silkscreen and Pixelify Sans, from Google Fonts under the SIL Open Font License.
- Icons: Phosphor (MIT), inlined in the specimen as one SVG sprite.
- The pixel cat in a hoodie is original art made for this system.

MIT.
