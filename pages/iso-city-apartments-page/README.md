# Iso City Apartments Page

An eight-floor apartment tower drawn in CSS that the page rides down one floor at a time, with a day and night switch that turns the sky, the windows and the headline, and a facade where you pick an open home.

![Iso City Apartments Page](preview.jpg)

**Open it:** [`index.html`](index.html) runs straight from disk — one file, every asset inlined, no build step. [Live demo](https://instalanding.ai/demos/iso-city-apartments.html) · [Page on InstaLanding](https://instalanding.ai/prompt/iso-city-apartments-page)

**The prompt:** [`PROMPT.md`](PROMPT.md) is this same file with a short instruction on top: keep the design, replace the brand and copy, convert to your stack. Paste it into Claude Code, Cursor, ChatGPT or any builder and it builds this page.

| | |
| --- | --- |
| Best for | apartment buildings, property developers, real estate launches, co-living and student housing, hotels and serviced stays |
| Style | light, isometric, css-3d, scroll-story, day-and-night, illustrated |
| Sections | nav → hero → floors → light → homes → visit → footer |
| Libraries | none — plain HTML, CSS and JS |
| Fonts | Jost Variable, inlined as woff2 |
| Uses | inline-svg, inlined-fonts, reduced-motion |
| Size | 115 KB · prompt ~29,728 tokens |

Every region is tagged `data-section`, and the file opens with a header comment that maps its design tokens, sections and scripts, and lists what breaks when you edit it. Read that first.

## Built on

- [Iso City Day & Night — InstaLanding VIDEOS](https://instalanding.ai/videos/iso-city-day-night) — The tower, sky, sun-and-moon switch and weather card come from InstaLanding's own video

Keep this attribution if you redistribute the component; the original's own terms apply to the parts taken from it.

The brand, copy, numbers and testimonials on this page are fictional. Replace them before you ship.
