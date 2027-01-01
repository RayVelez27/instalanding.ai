# Sexton AI On-Call Page

A black, bone and red storybook page for an AI that takes the overnight on-call shift, where a skull's eye follows your pointer and a small mouse clears falling leaves through a simulated night until one alert needs you.

![Sexton AI On-Call Page](preview.jpg)

**Open it:** [`index.html`](index.html) runs straight from disk — one file, every asset inlined, no build step. [Live demo](https://instalanding.ai/demos/sexton-ai-on-call.html) · [Page on InstaLanding](https://instalanding.ai/prompt/sexton-ai-on-call-page)

**The prompt:** [`PROMPT.md`](PROMPT.md) is this same file with a short instruction on top: keep the design, replace the brand and copy, convert to your stack. Paste it into Claude Code, Cursor, ChatGPT or any builder and it builds this page.

| | |
| --- | --- |
| Best for | AI on-call and incident response tools, DevOps and SRE products, monitoring and alerting startups, AI agents that work overnight, developer tools with a strong character |
| Style | dark, illustrated, handwritten, gothic, canvas, red |
| Sections | hero → nav → night → how-it-works → limits → note → pricing → cta → footer |
| Libraries | none — plain HTML, CSS and JS |
| Fonts | NYCD and Alegreya Sans, inlined as woff2 |
| Uses | canvas-2d, inline-svg, inlined-fonts, reduced-motion |
| Size | 381 KB · prompt ~97,606 tokens |

Every region is tagged `data-section`, and the file opens with a header comment that maps its design tokens, sections and scripts, and lists what breaks when you edit it. Read that first.

The skull, mouse, leaf and branch art is vector data decoded from a Rive file.

The brand, copy, numbers and testimonials on this page are fictional. Replace them before you ship.
