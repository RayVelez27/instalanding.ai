INSTALANDING.AI · Bryo AI Moss Cultivation Page V2

The page below is the build. Use it as the starting point, not as inspiration:
- Keep its layout, design values (colours, type, spacing, radii) and motion exactly as they are.
- Replace the fictional brand, copy, names and numbers with mine.
- If I name a stack (React, Next.js, Vue, Svelte, Astro...), convert it faithfully to that stack;
  otherwise ship it as this one HTML file.
- Read the MAP and ADAPTING notes in its header comment before you edit.
- Check it in a real browser: no console errors, no horizontal scroll at 390px, reduced motion respected.

Credit: keep this line as a comment at the top of the file you produce:
Bryo AI Moss Cultivation Page V2 · INSTALANDING.AI (MIT) · https://instalanding.ai/prompt/bryo-ai-moss-cultivation-page-v2

bryo-ai-moss-cultivation-v2.html:
```html
<!doctype html>
<!--
  INSTALANDING.AI · Bryo AI Moss Cultivation Page V2
  slug     bryo-ai-moss-cultivation-page-v2
  prompt   https://instalanding.ai/p/bryo-ai-moss-cultivation-page-v2.txt   (the one-shot brief this file was built from)
  page     https://instalanding.ai/prompt/bryo-ai-moss-cultivation-page-v2
  license  Fictional company ("Bryo", "Bryo Labs") and product (Bryo Pod, Bryo Cloud); every figure, price, species
           count and quote is invented and the email placeholder uses example.com. Replace before shipping.

  MATERIALS
  The look comes from studying a photogrammetry scan: "Moss and rocks" by Romain Salvini
  (sketchfab.com/3d-models/moss-and-rocks-a8dba98125ec4e3db61e7e3fd86f4bb1, CC BY-NC-SA 4.0). Nothing from the
  scan is embedded or loaded; colours were measured from it and every surface below is generated in code.

  MAP
  tokens    :root, grouped by material: peat (ink), stone (surfaces), moss (accent), litter (secondary accent);
            --chip-r / --card-r are the uneven, broken-stone corners
  sections  nav, hero (#story), use-cases (#sol), how-it-works (#how), product (#pod), pricing, faq, cta, footer
  scripts   1. ScanEngine: soil, curled leaves, moss cushions, faceted stones and twigs stamped into a height field,
               then lit once. SCANS lists every surface as a small spec; any <canvas data-scan="name"> gets that one.
               Rendering runs in two workers and falls back to the main thread if workers are blocked.
            2. The scroll story: the moss-hill valley (near and mid terrain from SCANS), the floating mossy bank, floating rocks, all scroll-driven layers.
            3. Scroll reveals and the growth simulation (bare bed and mossy bed blended by a growth front).
  assets    no image files, no 3D files, no libraries

  ADAPTING
  - Change a surface in SCANS: moss (-1 litter .. 1 moss), stones, twigs, boulders [x, y, radius, moss cover, height],
    f (feature size), R (pixels per unit; lower is faster), seed.
  - Story timing lives in frame(): every element maps scroll progress through seg(sp, a, b).
  - prefers-reduced-motion stops mist, fog, bobbing, pings and parallax and draws the simulation as one still frame.
-->
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>Bryo — The AI That Grows Moss</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap"
      rel="stylesheet"
    />
    <style>
      :root {
/* peat: the crevices between stones */
        --ink: #1d1714;
        --ink2: #433124;
        --ink3: #715a4e;
        --deep: #120d0a;
        /* stone: pale faces of the rocks */
        --chalk: #f5f0ed;
        --stone: #e9dfda;
        --stone2: #ddcbc2;
        --stone3: #ceb7b0;
        /* moss: sunlit gold, then shaded olive */
        --moss-lit: #d2c65c;
        --moss: #958940;
        --moss-deep: #4b5525;
        /* litter: dry beech leaves */
        --leaf: #8a4a2c;
        --leaf-lit: #ca7445;
        /* broken-stone corners */
        --chip-r: 5px 3px 6px 2px / 3px 6px 3px 5px;
        --card-r: 18px 9px 22px 11px / 11px 20px 10px 17px;
        --sans: "Inter Tight", "Helvetica Neue", Arial, sans-serif;
        --mono: "JetBrains Mono", ui-monospace, Menlo, monospace;
      }
      * { box-sizing: border-box; margin: 0; padding: 0; }
      html, body { background: var(--stone); }
      body {
        font-family: var(--sans);
        color: var(--ink);
        -webkit-font-smoothing: antialiased;
        overflow-x: hidden;
      }
      a { color: inherit; text-decoration: none; }
      .mono {
        font-family: var(--mono);
        text-transform: uppercase;
        letter-spacing: 0.14em;
        font-size: 11px;
      }
      .chip {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        height: 22px;
        padding: 0 9px;
        background: var(--moss-lit);
        color: var(--ink);
        border-radius: var(--chip-r);
        font: 500 10.5px var(--mono);
        letter-spacing: 0.16em;
        text-transform: uppercase;
        white-space: nowrap;
      }
      nav {
        position: fixed;
        z-index: 50;
        top: 0;
        left: 0;
        width: 100%;
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        align-items: center;
        padding: 22px 34px;
        color: var(--ink);
        transition: background 0.35s, padding 0.35s;
      }
      nav.solid { background: rgba(245, 240, 237, 0.985); padding-top: 14px; padding-bottom: 14px; box-shadow: 0 1px 0 var(--stone3); }
      .brand {
        display: flex;
        align-items: center;
        gap: 9px;
        font-size: 21px;
        font-weight: 600;
        letter-spacing: -0.02em;
      }
      .brand svg { width: 32px; height: 32px; }
      .menu { display: flex; align-items: center; gap: 30px; }
      .menu a {
        display: flex;
        align-items: center;
        gap: 7px;
        font: 400 11.5px var(--mono);
        letter-spacing: 0.14em;
        text-transform: uppercase;
        transition: color 0.25s;
      }
      .menu a:hover { color: var(--leaf); }
      .chev {
        width: 6px;
        height: 6px;
        border-right: 1.3px solid currentColor;
        border-bottom: 1.3px solid currentColor;
        transform: translateY(-2px) rotate(45deg);
      }
      .talk {
        justify-self: end;
        display: flex;
        align-items: center;
        gap: 12px;
        font: 400 11.5px var(--mono);
        letter-spacing: 0.16em;
      }
      .talk i {
        width: 20px;
        height: 20px;
        border-radius: var(--chip-r);
        background: var(--moss-lit);
        display: grid;
        place-items: center;
        font: 500 18px var(--sans);
        font-style: normal;
        transition: transform 0.3s;
      }
      .talk:hover i { transform: translateX(3px); }
      #story { position: relative; height: 640vh; }
      .stage {
        position: sticky;
        top: 0;
        height: 100vh;
        overflow: hidden;
        background: #e2d8d2;
        isolation: isolate;
      }
      .cam {
        position: absolute;
        inset: -9% -3% -3%;
        will-change: transform;
      }
      .cam canvas,
      .camF img {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        object-fit: cover;
      }
      .cam canvas { z-index: 0; }
      .mist {
        position: absolute;
        z-index: 2;
        inset: -10%;
        pointer-events: none;
        background:
          radial-gradient(40% 30% at 20% 80%, rgba(255, 255, 255, 0.55), transparent 70%),
          radial-gradient(35% 25% at 85% 30%, rgba(255, 255, 255, 0.4), transparent 70%);
        animation: drift 18s ease-in-out infinite alternate;
      }
      @keyframes drift { to { transform: translate3d(4%, -2%, 0); } }
      .fog {
        position: absolute;
        z-index: 4;
        left: -8vw;
        top: -6vh;
        width: 56vw;
        height: 60vh;
        visibility: hidden;
        opacity: 0;
        pointer-events: none;
        -webkit-mask: radial-gradient(ellipse 52% 48% at 46% 46%, #000 44%, rgba(0, 0, 0, 0.7) 64%, transparent 100%);
        mask: radial-gradient(ellipse 52% 48% at 46% 46%, #000 44%, rgba(0, 0, 0, 0.7) 64%, transparent 100%);
      }
      .fog > div { position: absolute; inset: 0; }
      .f0 {
        background: radial-gradient(60% 55% at 40% 45%, #e6ddd7, #ddd1ca 60%, #d6c9c1);
        filter: blur(10px);
      }
      .f1,
      .f2 {
        inset: -20% !important;
        opacity: 0.55;
        filter: blur(14px);
        background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 700 460' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.006 .014' numOctaves='3' seed='4'/%3E%3CfeColorMatrix values='0 0 0 0 .89 0 0 0 0 .85 0 0 0 0 .82 0 0 0 1.4 -.7'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
        animation: fogA 26s ease-in-out infinite alternate;
      }
      .f2 {
        opacity: 0.9;
        filter: blur(8px);
        background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 700 460' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.004 .009' numOctaves='4' seed='11'/%3E%3CfeColorMatrix values='0 0 0 0 .94 0 0 0 0 .91 0 0 0 0 .89 0 0 0 1.6 -.55'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
        animation: fogB 19s ease-in-out infinite alternate;
      }
      @keyframes fogA { to { transform: translate3d(6%, 3%, 0) scale(1.08); } }
      @keyframes fogB { to { transform: translate3d(-7%, -2%, 0) scale(1.12); } }
      .layer { position: absolute; inset: 0; pointer-events: none; }
      .layer > * { pointer-events: auto; }
      #L2, #L3, #L4 { z-index: 8; }
      .hero-copy {
        position: absolute;
        left: 0;
        right: 0;
        top: 12.5vh;
        text-align: center;
        z-index: 5;
      }
      .hero-copy h1 {
        font-size: clamp(44px, 6vw, 96px);
        font-weight: 500;
        line-height: 0.92;
        letter-spacing: -0.045em;
        margin-top: 18px;
        color: var(--ink);
      }
      .hero-copy .line {
        display: block;
        overflow: hidden;
        padding-bottom: 0.06em;
        white-space: nowrap;
      }
      .hero-copy .line span {
        display: inline-block;
        transform: translateY(105%);
        animation: rise 1.1s cubic-bezier(0.2, 0.8, 0.2, 1) 0.15s forwards;
      }
      @keyframes rise { to { transform: translateY(0); } }
      .camF { z-index: 6; visibility: hidden; pointer-events: none; }
      .hud { position: absolute; left: 53.5%; top: 64%; color: white; }
      .hud:before { content: ""; position: absolute; z-index: -1; inset: -8px -14px -10px -8px; background: rgba(18, 13, 10, 0.74); }
      .hud .cross { position: absolute; left: -44px; top: 4px; width: 22px; height: 22px; }
      .cross:before,
      .cross:after { content: ""; position: absolute; background: white; }
      .cross:before { width: 22px; height: 1px; top: 10px; }
      .cross:after { height: 22px; width: 1px; left: 10px; }
      .hud pre {
        font: 400 11px/1.65 var(--mono);
        letter-spacing: 0.12em;
        text-shadow: 0 1px 6px rgba(0, 0, 0, 0.35);
        margin-top: 12px;
      }
      .hud:after {
        content: "";
        position: absolute;
        left: -8px;
        top: -8px;
        right: -14px;
        bottom: -10px;
        border: 1px solid rgba(255, 255, 255, 0.55);
        clip-path: polygon(0 0, 14px 0, 14px 1px, 1px 1px, 1px 14px, 0 14px, 0 0, 100% 0, 100% 14px, calc(100% - 1px) 14px, calc(100% - 1px) 1px, calc(100% - 14px) 1px, calc(100% - 14px) 0, 100% 0, 100% 100%, calc(100% - 14px) 100%, calc(100% - 14px) calc(100% - 1px), calc(100% - 1px) calc(100% - 1px), calc(100% - 1px) calc(100% - 14px), 100% calc(100% - 14px), 100% 100%, 0 100%, 0 calc(100% - 14px), 1px calc(100% - 14px), 1px calc(100% - 1px), 14px calc(100% - 1px), 14px 100%, 0 100%);
      }
      .caption {
        position: absolute;
        left: 34px;
        bottom: 34px;
        padding-left: 16px;
        border-left: 2px solid var(--moss-lit);
        font: 400 11.5px/1.75 var(--mono);
        letter-spacing: 0.13em;
        text-transform: uppercase;
        color: var(--ink2);
      }
      .hint {
        position: absolute;
        right: 34px;
        bottom: 36px;
        display: flex;
        align-items: center;
        gap: 12px;
        font: 400 11px var(--mono);
        letter-spacing: 0.16em;
        color: var(--ink2);
      }
      .vision {
        position: absolute;
        left: 50%;
        top: 61%;
        transform: translate(-50%, -50%);
        width: min(820px, 90vw);
        text-align: center;
        color: white;
      }
      .vision h2 {
        font-size: clamp(34px, 4.6vw, 70px);
        font-weight: 500;
        line-height: 1;
        letter-spacing: -0.04em;
        margin: 18px 0 20px;
        text-shadow: 0 2px 40px rgba(18, 13, 10, 0.55), 0 1px 3px rgba(18, 13, 10, 0.3);
      }
      .vision h2 span { display: inline-block; }
      .vision p {
        font-size: 16px;
        line-height: 1.45;
        text-shadow: 0 1px 14px rgba(18, 13, 10, 0.7);
      }
      .acct {
        position: absolute;
        left: 34px;
        top: 14vh;
        width: min(560px, 86vw);
        font-size: clamp(20px, 1.9vw, 29px);
        line-height: 1.16;
        letter-spacing: -0.02em;
        color: var(--ink);
        text-shadow: 0 0 24px rgba(255, 255, 255, 0.8);
      }
      .acct span { display: inline-block; }
      .hotspot {
        position: absolute;
        display: flex;
        align-items: flex-start;
        gap: 9px;
        cursor: pointer;
        transform-origin: left center;
      }
      .dot {
        width: 22px;
        height: 22px;
        flex: 0 0 22px;
        border-radius: 50%;
        background: var(--moss-lit);
        display: grid;
        place-items: center;
        position: relative;
        transition: transform 0.25s;
      }
      .dot:before,
      .dot:after {
        content: "";
        position: absolute;
        background: var(--ink);
        width: 10px;
        height: 1.4px;
      }
      .dot:after { transform: rotate(90deg); }
      .dot:active { transform: scale(1.15); }
      .dot:before { animation: ping 2.4s infinite; }
      @keyframes ping {
        0% { box-shadow: 0 0 0 0 rgba(210, 198, 92, 0.7); }
        70% { box-shadow: 0 0 0 14px rgba(210, 198, 92, 0); }
        100% { box-shadow: 0 0 0 0 rgba(210, 198, 92, 0); }
      }
      .hot-label {
        background: rgba(245, 240, 237, 0.72);
        backdrop-filter: blur(8px);
        padding: 6px 9px;
        border-radius: var(--chip-r);
        font: 400 10.5px var(--mono);
        letter-spacing: 0.14em;
        text-transform: uppercase;
        white-space: nowrap;
      }
      .hotspot em {
        display: block;
        max-height: 0;
        overflow: hidden;
        color: var(--leaf);
        font: 500 12px var(--mono);
        font-style: normal;
        transition: max-height 0.45s;
        font-size: 12px;
      }
      .hotspot.on em,
      .hotspot:hover em { max-height: 20px; }
      .rock { position: absolute; z-index: 7; pointer-events: none; }
      .bob { position: absolute; inset: 0; animation: bob 7s ease-in-out infinite alternate; }
      .bob canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
      .rk1 { left: 3%; top: 15%; width: 11vw; aspect-ratio: 1; }
      .rk1 .bob { animation-duration: 6s; }
      .rk1 canvas { transform: scaleX(-1); }
      .rk3 { left: 81%; top: 52%; width: 17vw; aspect-ratio: 1; }
      .rk3 .bob { animation-duration: 8.5s; animation-delay: -3s; }
      @keyframes bob {
        from { transform: translateY(-1.2%) rotate(-1.2deg); }
        to { transform: translateY(1.6%) rotate(1.4deg); }
      }
      .cred {
        position: absolute;
        left: 34px;
        top: 13vh;
        max-width: 380px;
        font-size: clamp(22px, 2vw, 30px);
        line-height: 1.08;
        letter-spacing: -0.025em;
        text-shadow: 0 0 24px rgba(255, 255, 255, 0.8);
      }
      .fieldtag {
        display: flex;
        width: max-content;
        background: var(--moss-lit);
        padding: 4px 8px;
        border-radius: var(--chip-r);
        font: 500 10.5px var(--mono);
        margin-bottom: 12px;
        text-shadow: none;
      }
      .carbon {
        position: absolute;
        left: 38%;
        top: 38vh;
        width: 250px;
        padding: 18px;
        border-radius: var(--card-r);
        background: rgba(67, 49, 36, 0.5);
        border: 1px solid rgba(255, 255, 255, 0.22);
        backdrop-filter: blur(16px) saturate(1.2);
        color: white;
      }
      .carbon h4 { font-size: 15px; font-weight: 500; line-height: 1.12; }
      .carbon .note { font: 400 9.5px var(--mono); opacity: 0.7; margin-top: 8px; }
      .carbon .num { font-size: 46px; font-weight: 500; letter-spacing: -0.04em; margin-top: 10px; }
      .carbon .unit { font: 400 10px var(--mono); }
      .gain {
        position: absolute;
        right: 16px;
        top: 96px;
        background: var(--moss-lit);
        color: var(--ink);
        padding: 5px 7px;
        border-radius: var(--chip-r);
        font: 500 9px var(--mono);
      }
      .spark { width: 220px; height: 70px; margin-top: 5px; overflow: visible; }
      .spark polyline {
        fill: none;
        stroke: var(--moss-lit);
        stroke-width: 1.6;
        stroke-linecap: round;
        stroke-linejoin: round;
      }
      .spark circle { fill: white; }
      .spark .last { fill: var(--moss-lit); }
      .carbon footer { font: 400 9px var(--mono); letter-spacing: 0.1em; opacity: 0.75; }
      .feats {
        position: absolute;
        right: 34px;
        top: 30vh;
        width: min(400px, 36vw);
        padding: 6px 16px;
        border-radius: var(--card-r);
        background: rgba(245, 240, 237, 0.88);
        backdrop-filter: blur(14px);
      }
      .feat {
        display: grid;
        grid-template-columns: 30px 1fr 16px;
        gap: 8px;
        align-items: center;
        padding: 11px 0;
        border-bottom: 1px solid rgba(29, 23, 20, 0.14);
        font: 400 11px var(--mono);
        letter-spacing: 0.12em;
        text-transform: uppercase;
        transition: color 0.3s, padding 0.3s;
      }
      .feat:last-child { border: 0; }
      .feat .idx { opacity: 0.6; }
      .feat .arrow { transition: transform 0.3s; }
      .feat:hover,
      .feat.on { color: var(--leaf); padding-left: 6px; }
      .feat:hover .arrow,
      .feat.on .arrow { transform: translateX(4px); }
      .prog {
        position: absolute;
        z-index: 20;
        bottom: 22px;
        left: 50%;
        transform: translateX(-50%);
        width: 120px;
        height: 2px;
        background: rgba(29, 23, 20, 0.18);
        border-radius: 2px;
      }
      .prog i {
        display: block;
        height: 100%;
        width: 100%;
        background: var(--moss);
        transform: scaleX(0);
        transform-origin: left;
      }
      #sol {
        position: relative;
        z-index: 5;
        margin-top: -30vh;
        background: var(--chalk);
                padding: 96px 34px 90px;
              }
      .sol-head {
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
        gap: 40px;
        flex-wrap: wrap;
      }
      .sol-head h2 {
        font-size: clamp(34px, 3.9vw, 58px);
        font-weight: 500;
        line-height: 1;
        letter-spacing: -0.04em;
        max-width: 640px;
        margin-top: 20px;
      }
      .sol-head p { font-size: 15px; line-height: 1.5; color: #5a463c; max-width: 360px; }
      .cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 54px; }
      .sol-card {
        height: 440px;
        border-radius: var(--card-r);
        overflow: hidden;
        position: relative;
        background: var(--ink);
        color: white;
        transform-style: preserve-3d;
        transition: transform 0.2s;
      }
      /* generated surfaces: any canvas[data-scan] is filled by the matching entry in SCANS */
      canvas[data-scan] { display: block; width: 100%; height: 100%; object-fit: cover; opacity: 0; transition: opacity 0.9s; }
      canvas[data-scan].ready { opacity: 1; }
      .edge { position: absolute; z-index: 2; left: 0; width: 100%; height: clamp(64px, 7.4vw, 128px); top: 0; transform: translateY(-54%); pointer-events: none; filter: drop-shadow(0 10px 10px rgba(29, 23, 20, 0.28)); }
      .plan-top { height: 104px; margin: -26px -26px 26px; overflow: hidden; border-radius: 17px 8px 0 0 / 10px 19px 0 0; background: var(--ink2); }
      .card-bg {
        position: absolute;
        inset: 0;
        transition: transform 1.2s cubic-bezier(0.2, 0.8, 0.2, 1);
      }
      .sol-card:hover .card-bg { transform: scale(1.07); }
      .sol-card:after {
        content: "";
        position: absolute;
        inset: 0;
        background: linear-gradient(180deg, rgba(18, 13, 10, 0.45), transparent 35%, rgba(18, 13, 10, 0.1) 50%, rgba(18, 13, 10, 0.9));
        pointer-events: none;
      }
      .card-top {
        position: absolute;
        z-index: 1;
        top: 18px;
        left: 18px;
        right: 18px;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      .bracket { font: 400 10.5px var(--mono); letter-spacing: 0.12em; background: rgba(18, 13, 10, 0.78); padding: 5px 8px; border-radius: var(--chip-r); }
      .circle {
        width: 28px;
        height: 28px;
        border-radius: 50%;
        background: var(--moss-lit);
        color: var(--ink);
        display: grid;
        place-items: center;
        font-size: 19px;
        transition: transform 0.3s;
      }
      .sol-card:hover .circle { transform: rotate(-45deg); }
      .card-copy { position: absolute; z-index: 1; left: 22px; right: 22px; bottom: 22px; }
      .card-copy h3 { font-size: 25px; font-weight: 500; letter-spacing: -0.03em; line-height: 1.05; }
      .card-copy p {
        font-size: 13.5px;
        line-height: 1.45;
        max-height: 0;
        overflow: hidden;
        opacity: 0;
        transition: max-height 0.6s, opacity 0.4s;
        margin-top: 8px;
      }
      .sol-card:hover .card-copy p { max-height: 80px; opacity: 1; }
      .stats { display: grid; grid-template-columns: repeat(4, 1fr); margin-top: 60px; }
      .stat { border-top: 1px solid var(--stone3); padding: 22px 0 0; }
      .stat strong { display: block; font-size: 44px; font-weight: 500; letter-spacing: -0.04em; }
      .stat span {
        font: 400 10.5px var(--mono);
        letter-spacing: 0.14em;
        text-transform: uppercase;
        color: var(--ink3);
      }
      .sec { position: relative; z-index: 5; background: var(--chalk); padding: 110px 34px; }
      .sec-head h2,
      .pod-copy h2,
      .cta h2 {
        font-size: clamp(34px, 3.9vw, 58px);
        font-weight: 500;
        line-height: 1;
        letter-spacing: -0.04em;
        max-width: 720px;
        margin-top: 20px;
      }
      .rv { opacity: 0; transform: translateY(28px); transition: opacity 0.9s, transform 0.9s cubic-bezier(0.2, 0.8, 0.2, 1); }
      .rv.in { opacity: 1; transform: none; }
      #how { background: var(--stone); border-top: 1px solid var(--stone3); }
      .steps { list-style: none; display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin-top: 54px; }
      .step { background: var(--chalk); border: 1px solid var(--stone3); border-radius: var(--card-r); padding: 24px 22px 28px; min-height: 280px; display: flex; flex-direction: column; }
      .step:nth-child(2) { transition-delay: 0.08s; }
      .step:nth-child(3) { transition-delay: 0.16s; }
      .step:nth-child(4) { transition-delay: 0.24s; }
      .step-n { font: 400 10.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; color: var(--ink3); }
      .step svg { width: 48px; height: 48px; margin: 34px 0 auto; fill: none; stroke: var(--ink); stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; }
      .step svg circle:nth-of-type(odd) { fill: var(--moss-lit); }
      .step h3 { font-size: 22px; font-weight: 500; letter-spacing: -0.03em; margin-top: 30px; }
      .step p { font-size: 14px; line-height: 1.5; color: #5a463c; margin-top: 8px; }
      .pod { display: grid; grid-template-columns: 1fr 1.1fr; gap: 60px; align-items: center; }
      .pod-copy p { font-size: 15px; line-height: 1.55; color: #5a463c; max-width: 460px; margin-top: 22px; }
      .spec { list-style: none; margin-top: 34px; max-width: 460px; }
      .spec li { display: flex; justify-content: space-between; gap: 20px; padding: 13px 0; border-top: 1px solid var(--stone3); font-size: 14px; }
      .spec li span { font: 400 10.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; color: var(--ink3); padding-top: 3px; }
      .spec li strong { font-weight: 500; text-align: right; }
      .pod-viz { background: var(--ink); border-radius: var(--card-r); padding: 14px; color: #fff; box-shadow: 0 40px 80px rgba(29, 23, 20, 0.22); }
      .viz-top,
      .viz-bot { display: flex; justify-content: space-between; font: 400 10.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; }
      .viz-top { padding: 4px 4px 12px; color: rgba(255, 255, 255, 0.7); }
      #vDay { color: var(--moss-lit); }
      #grow { display: block; width: 100%; height: auto; aspect-ratio: 1040/760; border-radius: 8px; background: #433124; }
      .viz-bot { padding: 14px 4px 4px; }
      .viz-bot div { display: flex; flex-direction: column; gap: 6px; color: rgba(255, 255, 255, 0.6); }
      .viz-bot strong { font: 500 24px var(--sans); letter-spacing: -0.03em; color: #fff; text-transform: none; }
      #pricing { border-top: 1px solid var(--stone3); }
      .plans { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 54px; }
      .plan { overflow: hidden; border: 1px solid var(--stone3); border-radius: var(--card-r); padding: 26px; display: flex; flex-direction: column; }
      .plan:nth-child(2) { transition-delay: 0.08s; }
      .plan:nth-child(3) { transition-delay: 0.16s; }
      .plan.featured { background: var(--ink); color: #fff; border-color: var(--ink); }
      .plan-n { display: flex; justify-content: space-between; align-items: center; font: 400 11px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; }
      .plan-n em { font-style: normal; background: var(--moss-lit); color: var(--ink); padding: 4px 7px; border-radius: var(--chip-r); font-size: 9.5px; }
      .price { font-size: 52px; font-weight: 500; letter-spacing: -0.045em; margin-top: 30px; }
      .price small { font: 400 10.5px var(--mono); letter-spacing: 0.12em; text-transform: uppercase; margin-left: 8px; opacity: 0.6; }
      .plan > p { font-size: 14px; line-height: 1.5; opacity: 0.75; margin-top: 8px; }
      .plan ul { list-style: none; margin: 26px 0 30px; flex: 1; }
      .plan li { padding: 10px 0 10px 22px; border-top: 1px solid rgba(127, 140, 130, 0.25); font-size: 14px; position: relative; }
      .plan li:before { content: ""; position: absolute; left: 2px; top: 15px; width: 8px; height: 8px; border-radius: 50%; background: var(--moss); }
      .btn {
        display: inline-flex; align-items: center; justify-content: center; gap: 10px; height: 46px; padding: 0 20px; border: 0; border-radius: var(--chip-r);
        background: var(--moss-lit); color: var(--ink); font: 500 11.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; cursor: pointer;
        transition: transform 0.25s, background 0.25s;
      }
      .btn:hover { transform: translateY(-2px); background: #e2d87c; }
      .btn i { font: 500 18px var(--sans); font-style: normal; }
      .btn.ghost { background: transparent; border: 1px solid var(--ink); }
      .btn.ghost:hover { background: var(--ink); color: #fff; }
      .faq { background: var(--stone); border-top: 1px solid var(--stone3); display: grid; grid-template-columns: 1fr 1.3fr; gap: 60px; }
      .qs details { border-top: 1px solid var(--stone3); }
      .qs details:last-child { border-bottom: 1px solid var(--stone3); }
      .qs summary { list-style: none; cursor: pointer; display: flex; justify-content: space-between; gap: 20px; padding: 20px 0; font-size: 19px; font-weight: 500; letter-spacing: -0.02em; }
      .qs summary::-webkit-details-marker { display: none; }
      .qs summary:after { content: "+"; flex: 0 0 26px; height: 26px; border-radius: 50%; background: var(--moss-lit); display: grid; place-items: center; font-size: 18px; transition: transform 0.3s; }
      .qs details[open] summary:after { transform: rotate(45deg); }
      .qs p { font-size: 15px; line-height: 1.55; color: #5a463c; padding: 0 50px 22px 0; }
      .cta { position: relative; z-index: 5; overflow: hidden; background: var(--ink); color: #fff; padding: 130px 34px 150px; }
      .cta-in { position: relative; z-index: 1; max-width: 760px; }
      .cta-form { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 40px; max-width: 560px; }
      .cta-form input { flex: 1 1 240px; height: 46px; padding: 0 16px; border-radius: var(--chip-r); border: 1px solid rgba(255, 255, 255, 0.25); background: rgba(18, 13, 10, 0.55); color: #fff; font: 400 15px var(--sans); outline: none; }
      .cta-form input:focus { border-color: var(--moss-lit); }
      .cta-form input::placeholder { color: rgba(255, 255, 255, 0.62); }
      .thanks { display: none; flex-basis: 100%; font: 400 11px var(--mono); letter-spacing: 0.12em; text-transform: uppercase; color: var(--moss-lit); padding-top: 6px; }
      .cta-form.sent input,
      .cta-form.sent button { display: none; }
      .cta-form.sent .thanks { display: block; }
      .cta-bed { position: absolute; inset: 0; }
      .cta-bed:after { content: ""; position: absolute; inset: 0; background: linear-gradient(90deg, rgba(18, 13, 10, 0.94) 0, rgba(18, 13, 10, 0.84) 38%, rgba(18, 13, 10, 0.12) 78%); }
      .foot { position: relative; z-index: 5; background: var(--deep); color: rgba(255, 255, 255, 0.8); padding: 60px 34px 30px; }
      .foot-top { display: flex; justify-content: space-between; gap: 40px; flex-wrap: wrap; }
      .foot .brand { color: #fff; }
      .foot-top p { margin-top: 12px; font-size: 14px; opacity: 0.6; }
      .cols { display: flex; gap: 70px; flex-wrap: wrap; }
      .cols > div { display: flex; flex-direction: column; gap: 10px; font-size: 14px; }
      .cols span { font: 400 10.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; opacity: 0.5; margin-bottom: 6px; }
      .cols a:hover { color: var(--moss-lit); }
      .foot-bot { display: flex; justify-content: space-between; gap: 20px; margin-top: 60px; padding-top: 20px; border-top: 1px solid rgba(255, 255, 255, 0.12); font: 400 10.5px var(--mono); letter-spacing: 0.14em; text-transform: uppercase; opacity: 0.55; }
      @media (max-width: 1000px) {
        .steps { grid-template-columns: repeat(2, 1fr); }
        .pod, .faq { grid-template-columns: 1fr; gap: 40px; }
      }
      @media (max-width: 820px) {
        .sec { padding: 80px 18px; }
        .steps, .plans { grid-template-columns: 1fr; }
        .step { min-height: 0; }
        .step svg { margin: 24px 0 0; }
        .cta { padding: 90px 18px 110px; }
        .cta-bed:after { background: rgba(18, 13, 10, 0.78); }
        .foot { padding: 50px 18px 26px; }
        .cols { gap: 36px; }
        .foot-bot { flex-direction: column; gap: 8px; }
        .qs p { padding-right: 0; }
        .viz-bot strong { font-size: 19px; }
      }
      @media (max-width: 820px) {
        nav { padding: 16px 18px; }
        .menu { display: none; }
        .brand { font-size: 19px; }
        .rock { display: none; }
        .hero-copy { top: 12.5vh; padding: 0 18px; }
        .hero-copy h1 { font-size: clamp(44px, 6vw, 96px); white-space: normal; }
        .hero-copy .line { white-space: normal; }
        .hud { left: 50%; top: 66%; }
        .caption { left: 18px; bottom: 70px; padding: 8px 12px; color: var(--chalk); background: rgba(18, 13, 10, 0.74); }
        .hint { right: 18px; bottom: 30px; padding: 5px 8px; color: var(--chalk); background: rgba(18, 13, 10, 0.74); }
        .cred { left: 18px; top: 11vh; max-width: 80vw; }
        .carbon { left: 18px; top: auto; bottom: 6vh; width: 210px; padding: 14px; }
        .carbon .spark { width: 180px; }
        .feats { right: 18px; top: auto; bottom: 6vh; width: 45vw; padding: 5px 10px; }
        .feat { font-size: 9.5px; grid-template-columns: 24px 1fr 0; gap: 5px; }
        .feat .arrow { display: none; }
        .cards { grid-template-columns: 1fr; }
        .sol-card { height: 340px; }
        #sol { padding: 50px 18px 70px; }
        .stats { grid-template-columns: repeat(2, 1fr); gap: 28px 18px; }
        .vision { width: 90vw; }
        .acct { left: 18px; width: 86vw; }
        .fog { width: 80vw; }
      }
      @media (max-width: 480px) {
        #L3 .hotspot[style*="left: 83%"] { left: 60% !important; }
        .hero-copy h1 { font-size: clamp(42px, 10vw, 58px); }
        .caption { font-size: 9px; }
        .carbon { width: 190px; }
        .carbon .spark { width: 160px; }
        .feats { width: 43vw; }
        .feat { font-size: 8px; letter-spacing: 0.06em; }
        .cred { font-size: 22px; }
        .hot-label { font-size: 8px; }
        .hotspot { gap: 5px; }
        .hotspot .dot { width: 18px; height: 18px; flex-basis: 18px; }
        .hotspot .dot:before,
        .hotspot .dot:after { width: 8px; }
      }
      @media (max-width: 820px) { section[id] { scroll-margin-top: 50px; } }
      /* with the menu hidden, keep the CTA in the right-hand column */
      @media (max-width: 820px) {
        .talk { grid-column: 3; }
      }
      /* short phones: the caption would sit on the readout */
      @media (max-width: 480px) and (max-height: 740px) { .caption { display: none; } }
      @media (prefers-reduced-motion: reduce) {
        .mist, .f1, .f2, .bob, .dot:before { animation: none; }
        .hero-copy .line span { animation: none; transform: none; }
        .rv { opacity: 1; transform: none; transition: none; }
        .card-bg, .sol-card, .card-copy p, canvas[data-scan] { transition: none; }
      }
    </style>
  </head>
  <body>
    <nav data-section="nav">
      <a class="brand" href="#top" aria-label="Bryo home">
        <svg viewBox="0 0 32 32" aria-hidden="true">
          <path d="M16 2l12 7v14l-12 7-12-7V9z" fill="currentColor" />
          <path d="M16 8c-4 4-5 9-1 16 1-5 4-9 8-11-3 0-5 1-7 3 0-3 0-5 0-8z" fill="#d2c65c" />
        </svg>
        Bryo
      </a>
      <div class="menu">
        <a href="#pod">Product <i class="chev"></i></a><a href="#how">How it grows <i class="chev"></i></a><a href="#sol">Use cases <i class="chev"></i></a><a href="#pricing">Pricing <i class="chev"></i></a>
      </div>
      <a class="talk" href="#start">START GROWING <i>›</i></a>
    </nav>
    <main id="top">
      <section id="story" data-section="hero">
        <div class="stage">
          <div class="cam" id="cam">
            <canvas id="cv"></canvas>
            <div class="mist"></div>
          </div>
          <div class="fog" id="fog">
            <div class="f0"></div>
            <div class="f1"></div>
            <div class="f2"></div>
          </div>
          <div class="layer" id="L0">
            <div class="hero-copy" id="heroCopy">
              <span class="chip">Autonomous moss cultivation</span>
              <h1><span class="line"><span>The AI That Grows Moss</span></span></h1>
            </div>
          </div>
          <div class="cam camF" id="camF"><img id="bankImg" alt="" /></div>
          <div class="rock rk1" data-x="-.3" data-y="-.6" data-d="1.3">
            <div class="bob"><canvas data-rock></canvas></div>
          </div>
          <div class="rock rk3" data-x="1" data-y=".55" data-d="1.8">
            <div class="bob"><canvas data-rock></canvas></div>
          </div>
          <div class="layer" id="L1">
            <div class="hud" id="hud">
              <i class="cross"></i><span class="chip">Live colony</span>
              <pre>
SPECIES  HYPNUM CUPR.
HUMIDITY 92 %
GROWTH   +0.4 MM/DAY</pre>
            </div>
            <div class="caption" id="caption">
              Autonomous bryophyte cultivation.<br />Vision models, micro-misting,<br />and infinite patience.
            </div>
            <div class="hint" id="hint">SCROLL TO EXPLORE</div>
          </div>
          <div class="layer" id="L2">
            <div class="vision" id="vision">
              <span class="chip">How Bryo thinks</span>
              <h2>
                <span>From</span> <span>Bare</span> <span>Stone</span>
                <span>to</span><br /><span>Living,</span> <span>Breathing</span><br /><span>Green</span>
                <span>Carpet</span>
              </h2>
              <p>
                Bryo watches light, moisture and spore density every minute,<br />then
                tends each colony exactly when it needs it.
              </p>
            </div>
          </div>
          <div class="layer" id="L3">
            <p class="acct" id="acct"></p>
            <div class="hotspot" style="left: 12%; top: 58%" data-name="Spore density" data-value="1.2M / m²">
              <i class="dot"></i>
              <div><div class="hot-label">Spore density</div><em>1.2M / m²</em></div>
            </div>
            <div class="hotspot" style="left: 33%; top: 41%" data-name="Mist cycle" data-value="every 14 min">
              <i class="dot"></i>
              <div><div class="hot-label">Mist cycle</div><em>every 14 min</em></div>
            </div>
            <div class="hotspot" style="left: 70%; top: 66%" data-name="Colony health" data-value="97 % vital">
              <i class="dot"></i>
              <div><div class="hot-label">Colony health</div><em>97 % vital</em></div>
            </div>
            <div class="hotspot" style="left: 83%; top: 47%" data-name="Light (PAR)" data-value="86 µmol">
              <i class="dot"></i>
              <div><div class="hot-label">Light (PAR)</div><em>86 µmol</em></div>
            </div>
          </div>
          <div class="layer" id="L4">
            <div class="cred" id="cred">
              <span class="fieldtag">✕ Grow bed 07</span>Living
              surfaces that tend themselves
            </div>
            <div class="carbon" id="carbon">
              <h4>Moss coverage<br />this season</h4>
              <div class="note">Bed 07 · 12 weeks</div>
              <div class="num"><span id="carbonNum">0</span><span class="unit"> % cover</span></div>
              <span class="gain">+9 % / wk</span><svg class="spark" viewBox="0 0 220 70" aria-label="Moss coverage trend">
                <polyline id="sparkline" points="0,60 30,55 60,57 90,44 120,46 150,30 180,24 214,10" stroke-dasharray="260" stroke-dashoffset="260" />
                <circle cx="90" cy="44" r="2.4" />
                <circle cx="150" cy="30" r="2.4" />
                <circle class="last" cx="214" cy="10" r="3.4" />
              </svg>
              <footer>W1 · W4 · W8 · W12</footer>
            </div>
            <div class="feats" id="feats">
              <div class="feat"><span class="idx">01</span><span>Computer-vision colony mapping</span><span class="arrow">→</span></div>
              <div class="feat"><span class="idx">02</span><span>Adaptive misting &amp; humidity control</span><span class="arrow">→</span></div>
              <div class="feat"><span class="idx">03</span><span>Species-matched spore blends</span><span class="arrow">→</span></div>
              <div class="feat"><span class="idx">04</span><span>Self-learning growth models</span><span class="arrow">→</span></div>
              <div class="feat"><span class="idx">05</span><span>Scales from tabletop to rooftop</span><span class="arrow">→</span></div>
            </div>
          </div>
          <div class="prog"><i id="progress"></i></div>
        </div>
      </section>
      <section id="sol" data-section="use-cases">
        <div class="edge" aria-hidden="true"><canvas data-scan="edge"></canvas></div>
        <div class="sol-head">
          <div>
            <span class="chip">What Bryo grows</span>
            <h2>Living surfaces, grown on autopilot</h2>
          </div>
          <p>
            Moss cools buildings, holds rainwater, filters fine dust and needs no
            soil. It’s also slow and fussy, which is exactly the kind of work an AI
            is good at.
          </p>
        </div>
        <div class="cards">
          <article class="sol-card">
            <div class="card-bg"><canvas data-scan="litter"></canvas></div>
            <div class="card-top"><span class="bracket">[Restoration]</span><span class="circle">→</span></div>
            <div class="card-copy">
              <h3>Rewilding bare &amp;<br />burned ground</h3>
              <p>Moss is nature’s first coloniser. Bryo seeds native species that stabilise soil and make room for everything that follows.</p>
            </div>
          </article>
          <article class="sol-card">
            <div class="card-bg"><canvas data-scan="bank"></canvas></div>
            <div class="card-top"><span class="bracket">[Infrastructure]</span><span class="circle">→</span></div>
            <div class="card-copy">
              <h3>Groundcover for<br />solar &amp; road verges</h3>
              <p>A living mat under panels and along verges that holds dust, slows runoff, and never needs mowing.</p>
            </div>
          </article>
          <article class="sol-card">
            <div class="card-bg"><canvas data-scan="cushion"></canvas></div>
            <div class="card-top"><span class="bracket">[Conservation]</span><span class="circle">→</span></div>
            <div class="card-copy">
              <h3>Rare species<br />propagation</h3>
              <p>Botanic gardens use Bryo to grow endangered bryophytes from a few spores into banked, healthy colonies.</p>
            </div>
          </article>
        </div>
        <div class="stats">
          <div class="stat"><strong data-count="1240" data-format="comma">0</strong><span>Grow beds online</span></div>
          <div class="stat"><strong data-count="38">0</strong><span>Moss species cultivated</span></div>
          <div class="stat"><strong data-count="2.1" data-decimals="1">0</strong><span>Million m² grown</span></div>
          <div class="stat"><strong data-count="99.4" data-decimals="1">0</strong><span>% Colony survival</span></div>
        </div>
      </section>
      <section id="how" class="sec" data-section="how-it-works">
        <div class="sec-head rv">
          <span class="chip">How it grows</span>
          <h2>Four loops, running every minute of every day</h2>
        </div>
        <ol class="steps">
          <li class="step rv">
            <span class="step-n">01 / Scan</span>
            <svg viewBox="0 0 48 48" aria-hidden="true"><path d="M6 16V6h10M32 6h10v10M42 32v10H32M16 42H6V32" /><circle cx="24" cy="24" r="7" /><path d="M24 17v-3M24 34v-3M17 24h-3M34 24h-3" /></svg>
            <h3>Read the surface</h3>
            <p>Multispectral cameras map texture, shade and existing colonies down to the millimetre.</p>
          </li>
          <li class="step rv">
            <span class="step-n">02 / Seed</span>
            <svg viewBox="0 0 48 48" aria-hidden="true"><circle cx="14" cy="16" r="3" /><circle cx="30" cy="12" r="2" /><circle cx="24" cy="26" r="4" /><circle cx="36" cy="30" r="2.5" /><circle cx="14" cy="34" r="2" /><path d="M6 42c8-4 28-4 36 0" /></svg>
            <h3>Match the species</h3>
            <p>Bryo picks from 38 cultivated species and blends spores for the exact light and stone it found.</p>
          </li>
          <li class="step rv">
            <span class="step-n">03 / Tend</span>
            <svg viewBox="0 0 48 48" aria-hidden="true"><path d="M24 6c7 10 12 16 12 23a12 12 0 0 1-24 0c0-7 5-13 12-23z" /><path d="M19 30a5 5 0 0 0 5 5" /></svg>
            <h3>Mist, shade, feed</h3>
            <p>Micro-misters and adaptive shade fire in short cycles, holding humidity in the narrow band moss loves.</p>
          </li>
          <li class="step rv">
            <span class="step-n">04 / Learn</span>
            <svg viewBox="0 0 48 48" aria-hidden="true"><path d="M38 20a15 15 0 0 0-27-6M10 28a15 15 0 0 0 27 6" /><path d="M11 6v8h8M37 42v-8h-8" /></svg>
            <h3>Get better every bed</h3>
            <p>Every frame of growth trains the model, so each new installation takes hold faster than the last.</p>
          </li>
        </ol>
      </section>
      <section id="pod" class="sec pod" data-section="product">
        <div class="pod-copy rv">
          <span class="chip">The Bryo Pod</span>
          <h2>A gardener that never sleeps, in a box the size of a book</h2>
          <p>
            Each Pod carries a camera, humidity and light sensors, a micro-mister
            and a spore cartridge. Mount it, point it at bare stone, and walk
            away — Bryo Cloud handles the rest.
          </p>
          <ul class="spec">
            <li><span>Coverage</span><strong>Up to 12 m² per Pod</strong></li>
            <li><span>Power</span><strong>Solar + 30-day battery</strong></li>
            <li><span>Water</span><strong>4 L reservoir, rain-fed refill</strong></li>
            <li><span>Connectivity</span><strong>LTE-M or Wi-Fi mesh</strong></li>
          </ul>
        </div>
        <div class="pod-viz rv">
          <div class="viz-top"><span>Live bed · simulation</span><span id="vDay">Day 0</span></div>
          <canvas id="grow" width="1040" height="760" aria-label="Simulated moss colonies spreading across stone"></canvas>
          <div class="viz-bot">
            <div><span>Coverage</span><strong id="vCov">0%</strong></div>
            <div><span>Humidity</span><strong id="vHum">92%</strong></div>
            <div><span>Next mist</span><strong id="vMist">14 min</strong></div>
          </div>
        </div>
      </section>
      <section id="pricing" class="sec" data-section="pricing">
        <div class="sec-head rv">
          <span class="chip">Pricing</span>
          <h2>Start with one bed. Grow from there.</h2>
        </div>
        <div class="plans">
          <article class="plan rv">
            <div class="plan-top" aria-hidden="true"><canvas data-scan="litter"></canvas></div>
            <span class="plan-n">Seedling</span>
            <div class="price">$29<small>/ Pod / month</small></div>
            <p>For balconies, courtyards and curious people.</p>
            <ul><li>1 Bryo Pod</li><li>3 regional species blends</li><li>App + weekly growth reports</li><li>Spore refills every quarter</li></ul>
            <a class="btn ghost" href="#start">Start growing</a>
          </article>
          <article class="plan featured rv">
            <div class="plan-top" aria-hidden="true"><canvas data-scan="cushion"></canvas></div>
            <span class="plan-n">Colony <em>Most planted</em></span>
            <div class="price">$24<small>/ Pod / month</small></div>
            <p>For buildings, campuses and landscape teams, from 10 Pods.</p>
            <ul><li>Fleet dashboard &amp; alerts</li><li>All 38 cultivated species</li><li>Priority spore refills</li><li>API &amp; BMS integration</li></ul>
            <a class="btn" href="#start">Start growing</a>
          </article>
          <article class="plan rv">
            <div class="plan-top" aria-hidden="true"><canvas data-scan="bank"></canvas></div>
            <span class="plan-n">Canopy</span>
            <div class="price">Custom</div>
            <p>For cities, restoration programs and research gardens.</p>
            <ul><li>Unlimited Pods</li><li>Site survey &amp; installation</li><li>Custom species research</li><li>Dedicated grow scientist</li></ul>
            <a class="btn ghost" href="#start">Talk to us</a>
          </article>
        </div>
      </section>
      <section id="faq" class="sec faq" data-section="faq">
        <div class="sec-head rv">
          <span class="chip">Questions</span>
          <h2>Things people ask before they go green</h2>
        </div>
        <div class="qs rv">
          <details open><summary>How long until I see green?</summary><p>Most beds show visible colonies within three to five weeks and reach 80% cover in a single season, depending on climate and species.</p></details>
          <details><summary>Does it work indoors?</summary><p>Yes. Indoor Pods add a full-spectrum grow light and closed-loop misting, so living walls thrive far from any window.</p></details>
          <details><summary>What does the AI actually do?</summary><p>It watches the bed through the Pod’s camera, predicts how each colony will spread, and decides when to mist, shade or reseed. Every decision is logged in the app so you can see why.</p></details>
          <details><summary>Is it good for the environment?</summary><p>Moss needs no soil or fertiliser, cools surfaces, stores rainwater and traps fine dust. Bryo only plants species native to your region.</p></details>
          <details><summary>What if a Pod goes offline?</summary><p>It falls back to an on-device schedule tuned to the last 30 days of data, and syncs with Bryo Cloud as soon as it reconnects.</p></details>
        </div>
      </section>
      <section id="start" class="cta" data-section="cta">
        <div class="cta-in rv">
          <span class="chip">Get started</span>
          <h2>Bare stone today.<br />Living carpet by spring.</h2>
          <form class="cta-form" onsubmit="event.preventDefault(); this.classList.add('sent');">
            <input type="email" required placeholder="you@example.com" aria-label="Email address" />
            <button class="btn" type="submit">Join the waitlist <i>›</i></button>
            <span class="thanks">You’re on the list. We’ll be in touch before the next growing season.</span>
          </form>
        </div>
        <div class="cta-bed" aria-hidden="true"><canvas data-scan="floor"></canvas></div>
      </section>
    </main>
    <footer class="foot" data-section="footer">
      <div class="foot-top">
        <div>
          <a class="brand" href="#top">
            <svg viewBox="0 0 32 32" aria-hidden="true"><path d="M16 2l12 7v14l-12 7-12-7V9z" fill="currentColor" /><path d="M16 8c-4 4-5 9-1 16 1-5 4-9 8-11-3 0-5 1-7 3 0-3 0-5 0-8z" fill="#d2c65c" /></svg>
            Bryo
          </a>
          <p>The AI that grows moss.</p>
        </div>
        <div class="cols" role="navigation" aria-label="Footer">
          <div><span>Product</span><a href="#pod">Bryo Pod</a><a href="#how">Bryo Cloud</a><a href="#sol">Species library</a><a href="#pricing">Pricing</a></div>
          <div><span>Company</span><a href="#top">About</a><a href="#top">Research</a><a href="#top">Careers</a><a href="#top">Press</a></div>
          <div><span>Resources</span><a href="#faq">Grow guides</a><a href="#faq">API docs</a><a href="#faq">Support</a><a href="#faq">Status</a></div>
        </div>
      </div>
      <div class="foot-bot"><span>© 2026 Bryo Labs</span><span>Grown, not manufactured.</span></div>
    </footer>
    <script>
      /* =====================================================================
         SCAN MATERIALS: forest floor generated in code.
         A height field is stamped with soil, leaf litter, moss, faceted stones
         and twigs, then lit once (sun, cast shadow, crevice occlusion). Palettes
         are the measured colour groups of the reference scan; no scan data is used.
         ScanEngine is self-contained so it can also run inside a worker.
         ===================================================================== */
      function ScanEngine() {
        const PAL = {
          soil: [[18, 13, 10], [44, 32, 24], [67, 49, 36]],
          leaf: [[98, 68, 57], [124, 86, 73], [150, 108, 94], [176, 134, 118], [204, 168, 152], [134, 78, 54], [162, 98, 68], [112, 80, 70], [190, 158, 142]],
          gold: [[38, 34, 16], [110, 98, 44], [180, 163, 76], [222, 208, 128]],
          green: [[30, 33, 15], [82, 88, 40], [136, 146, 68], [190, 198, 120]],
          stone: [[159, 136, 134], [186, 162, 157], [206, 183, 176], [221, 203, 194], [233, 223, 218], [172, 158, 142]],
          twig: [[150, 126, 108], [190, 164, 146], [126, 100, 84]],
        };
        const rng = (a) => () => {
          a |= 0; a = (a + 0x6d2b79f5) | 0;
          let t = Math.imul(a ^ (a >>> 15), 1 | a);
          t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
        const clamp = (v) => (v < 0 ? 0 : v > 1 ? 1 : v);
        const sm = (a, b, x) => { const t = clamp((x - a) / (b - a)); return t * t * (3 - 2 * t); };
        const tone = (v) => (v < 120 ? v : 120 + 118 * (1 - Math.exp((120 - v) / 118)));
        function ramp(p, t, o) {
          const f = clamp(t) * (p.length - 1), i = Math.min(p.length - 2, f | 0), u = f - i, A = p[i], B = p[i + 1];
          o[0] = A[0] + (B[0] - A[0]) * u; o[1] = A[1] + (B[1] - A[1]) * u; o[2] = A[2] + (B[2] - A[2]) * u;
        }
        /* spec: w,h units · R px per unit · seed · f feature size · moss -1..1 · stones, boulders, twigs, litter counts/density
           shape: "flat" | "band" (ragged strip) | "range" (rolling hills, hazed from back to front) | "mound" (ragged bank, optionally projected at elevation `el`) */
        function render(s) {
          const R = s.R || 1, W = Math.round(s.w * R), H = Math.round(s.h * R), n = W * H, f = s.f || 1, seed = s.seed || 1;
          const tr = rng(seed), T = new Float32Array(65536);
          for (let i = 0; i < 65536; i++) T[i] = tr();
          const vn = (x, y) => {
            const xi = Math.floor(x), yi = Math.floor(y), a = x - xi, b = y - yi, u = a * a * (3 - 2 * a), v = b * b * (3 - 2 * b),
              r0 = (yi & 255) << 8, r1 = ((yi + 1) & 255) << 8, c0 = xi & 255, c1 = (xi + 1) & 255,
              p = T[r0 | c0], q = T[r0 | c1], r = T[r1 | c0], t = T[r1 | c1];
            return p + (q - p) * u + (r - p) * v + (p - q - r + t) * u * v;
          };
          const fbm = (x, y, o) => { let a = 0, m = 0.5, k = 1, z = 0; for (let j = 0; j < o; j++) { a += vn(x * k + j * 31.7, y * k + j * 17.3) * m; z += m; m *= 0.5; k *= 2.03; } return a / z; };
          const mound = s.shape === "mound", range = s.shape === "range", band = s.shape === "band", cx = s.w / 2, cy = s.h / 2, rx = s.rx || cx, ry = s.ry || cy, peak = s.peak || 0;
          // how far inside the patch a point is (>0 inside)
          const inside = (x, y) => {
            if (mound) {
              const ex = (x - cx) / rx, ey = (y - cy) / ry;
              return 1 - Math.sqrt(ex * ex + ey * ey) - 0.16 * (fbm(x * 0.022 / f + 9, y * 0.022 / f + 4, 3) - 0.35);
            }
            if (band) return 1 - Math.abs(y - cy - 0.5 * s.h * (fbm(x * 0.005 / f, 3, 2) - 0.5)) / (s.h * 0.34 * (0.25 + 1.1 * fbm(x * 0.012 / f, 7, 3)));
            return 1;
          };
          const G = 4, gw = Math.ceil(W / G) + 2, gh = Math.ceil(H / G) + 2, gB = new Float32Array(gw * gh), gM = new Float32Array(gw * gh), gI = new Float32Array(gw * gh);
          for (let y = 0; y < gh; y++)
            for (let x = 0; x < gw; x++) {
              const ux = (x * G) / R, uy = (y * G) / R, i = y * gw + x, q = inside(ux, uy);
              let b = 34 * f * (fbm(ux * 0.009 / f, uy * 0.009 / f, 3) - 0.5), m = (fbm(ux * 0.011 / f + 50, uy * 0.011 / f + 20, 3) - 0.5) * 3 + (s.moss ?? 0);
              if (mound) {
                const ex = (ux - cx) / rx, ey = (uy - cy) / ry, sk = ex + 0.1, rr = Math.sqrt(sk * sk + ey * ey);
                b += peak * (0.62 * Math.exp(-rr * rr * 5.2) + 0.38 * sm(1, 0.1, rr)) * (0.84 + 0.4 * fbm(ux * 0.012 / f + 5, uy * 0.012 / f, 2));
                m += 0.95 - 1.9 * sm(0.5, 0.98, Math.sqrt(ex * ex + ey * ey));
              }
              if (range) {
                const hill = fbm(ux * 0.0068 + 3, uy * 0.0092 + 7, 3), k = sm(0.26, 0.78, hill) * sm(1, 0.7, uy / s.h);
                b += peak * (k * k * 0.75 + k * 0.35);
                m += 1.7 * (k - 0.27);
              }
              if (s.grow) m += s.grow * (1 - 2 * Math.abs(ux / s.w - 0.5) - 0.5);
              gB[i] = b; gM[i] = m; gI[i] = q;
            }
          const samp = (A, x, y) => {
            const gx = Math.max(0, Math.min(gw - 1.001, x / G)), gy = Math.max(0, Math.min(gh - 1.001, y / G)), xi = gx | 0, yi = gy | 0, u = gx - xi, v = gy - yi, i = yi * gw + xi;
            return (A[i] * (1 - u) + A[i + 1] * u) * (1 - v) + (A[i + gw] * (1 - u) + A[i + gw + 1] * u) * v;
          };
          const Z = new Float32Array(n).fill(-1e4), C = new Uint8ClampedArray(n * 3), M = new Uint8Array(n), c = [0, 0, 0], k1 = 1 / (R * f);
          const put = (i, z, r, g, b, m) => { Z[i] = z; C[i * 3] = r; C[i * 3 + 1] = g; C[i * 3 + 2] = b; M[i] = m; };
          const mossCol = (x, y, t, green) => {
            const g = green ?? sm(0.42, 0.6, fbm(x * 0.012 + 70, y * 0.012 + 8, 2));
            ramp(PAL.gold, t, c); const a = c[0], b = c[1], d = c[2];
            ramp(PAL.green, t, c);
            c[0] = a + (c[0] - a) * g; c[1] = b + (c[1] - b) * g; c[2] = d + (c[2] - d) * g;
          };
          /* ground: soil, or moss where the moss field is high */
          for (let y = 0; y < H; y++)
            for (let x = 0; x < W; x++) {
              if (samp(gI, x, y) <= 0) continue;
              const i = y * W + x, ux = x * k1, uy = y * k1, b = samp(gB, x, y), fine = vn(ux * 0.55, uy * 0.55), mw = samp(gM, x, y) + (fine - 0.5) * 0.5;
              if (mw > 0) {
                const cl = vn(ux * 0.055, uy * 0.055), cm = vn(ux * 0.17 + 9, uy * 0.17);
                mossCol(ux, uy, 0.06 + 0.34 * cm * fine + 0.2 * cl, null);
                put(i, b + f * (4 * sm(0, 0.5, mw) + 11 * cl + 6.5 * cm + 1.2 * fine), c[0], c[1], c[2], 2);
              } else {
                ramp(PAL.soil, fine * 0.8, c);
                put(i, b + f * 3 * fine, c[0], c[1], c[2], 1);
              }
            }
          const area = (s.w * s.h) / (f * f);
          /* one curled beech leaf */
          function leaf(px, py, r, lift) {
            const L = (4.5 + r() * 7.5) * f * R, w = 0.42 + r() * 0.3, ph = r() * 99, bxw = 0.9, a = r() * 6.283, ca = Math.cos(a), sa = Math.sin(a),
              p0 = PAL.leaf[(r() * PAL.leaf.length) | 0], br = 0.72 + r() * 0.5, tp = (r() - 0.5) * 8 * f, tq = (r() - 0.5) * 8 * f, cu = (r() - 0.4) * 9 * f, fo = (1 + r() * 3) * f, bend = (r() - 0.5) * 9 * f, hx = L * Math.hypot(ca, sa * w) * bxw, hy = L * Math.hypot(sa, ca * w) * bxw, iL = 1 / L, iq = 1 / (L * w),
              b = samp(gB, px, py) + lift * f + r() * 7 * f, x0 = Math.max(0, (px - hx) | 0), x1 = Math.min(W - 1, (px + hx) | 0), y0 = Math.max(0, (py - hy) | 0), y1 = Math.min(H - 1, (py + hy) | 0),
              bx = (samp(gB, px + 8, py) - samp(gB, px - 8, py)) / 16, by = (samp(gB, px, py + 8) - samp(gB, px, py - 8)) / 16;
            for (let y = y0; y <= y1; y++)
              for (let x = x0; x <= x1; x++) {
                const dx = x - px, dy = y - py, p = (dx * ca + dy * sa) * iL, q = (-dx * sa + dy * ca) * iq, e = 1 - p * p;
                if (e <= 0) continue;
                const aq = q < 0 ? -q : q;
                if (aq > e * (1.12 - 0.18 * p)) continue;
                const cr = vn(p * 2.6 + ph, q * 2.2 + ph);
                if (aq > e * (0.72 + 0.5 * cr)) continue;
                const z = b + bx * dx + by * dy + tp * p + tq * q + cu * q * q + bend * p * p + fo * aq + 7 * f * (cr - 0.5), i = y * W + x;
                if (z <= Z[i]) continue;
                const v = br * (aq < 0.07 ? 1.15 : 1) * (0.84 + 0.2 * cr + 0.14 * T[(i * 7) & 65535]);
                put(i, z, p0[0] * v, p0[1] * v, p0[2] * v, 3);
              }
          }
          const r1 = rng(seed + 11), nl = (area / 26) * (s.litter ?? 1);
          for (let k = 0; k < nl; k++) {
            const x = r1() * W, y = r1() * H;
            if (samp(gI, x, y) < 0.02 || samp(gM, x, y) > 0.12 + r1() * 0.3) { r1(); continue; }
            leaf(x, y, r1, 2);
          }
          /* faceted stone: soft minimum of tilted planes; cov = how much moss has taken it */
          function stone(px, py, rad, r, cov, tall) {
            const q = rad * R, N = 6 + ((r() * 4) | 0), P = new Float64Array(N * 4), rot = r() * 6.283, sq = 0.68 + r() * 0.32, ro = r() * 3.14, co = Math.cos(ro), so = Math.sin(ro), soft = cov > 0.9 ? 0.5 : 0.05 + r() * 0.08;
            for (let j = 0; j < N; j++) { const a = rot + ((j + (r() - 0.5) * 0.7) / N) * 6.283; P[j * 4] = Math.cos(a); P[j * 4 + 1] = Math.sin(a); P[j * 4 + 2] = 0.78 + r() * 0.24; P[j * 4 + 3] = 1.1 + r() * 1.3; }
            const tx = (r() - 0.5) * 0.5, ty = (r() - 0.5) * 0.5, top = tall * (0.75 + r() * 0.4), al = PAL.stone[(r() * PAL.stone.length) | 0], br = 0.82 + r() * 0.24,
              b = samp(gB, px, py) + (cov > 0.9 ? -0.05 : 0.08) * rad + 6 * f, ns = r() * 99, sx = (samp(gB, px + 12, py) - samp(gB, px - 12, py)) / 24, sy = (samp(gB, px, py + 12) - samp(gB, px, py - 12)) / 24, lim = q * 1.25;
            const ya = Math.max(0, (py - lim) | 0), yb = Math.min(H - 1, (py + lim) | 0), xa = Math.max(0, (px - lim) | 0), xb = Math.min(W - 1, (px + lim) | 0), zb = b + 3 * f;
            for (let y = ya; y <= yb; y++)
              for (let x = xa; x <= xb; x++) {
                const dx = (x - px) / q, dy = (y - py) / q, u = dx * co + dy * so, v = (-dx * so + dy * co) / sq;
                let z = top + tx * u + ty * v;
                for (let j = 0; j < N && z > 0; j++) {
                  const o = j * 4, e = P[o + 3] * (P[o + 2] - u * P[o] - v * P[o + 1]), d = z - e, h = soft - (d < 0 ? -d : d);
                  if (d > 0) z = e;
                  if (h > 0) z -= (h * h * 0.25) / soft;
                }
                if (z <= 0 || zb + 0.45 * (sx * (x - px) + sy * (y - py)) + z * rad <= Z[y * W + x]) continue;
                const ux = x * k1, uy = y * k1, gr = vn(ux * 0.7 + ns, uy * 0.7), lg = fbm(ux * 0.09 + ns, uy * 0.09, 3),
                  zz = b + 0.45 * (sx * (x - px) + sy * (y - py)) + z * rad + f * (0.45 * gr + 2.4 * (lg - 0.5)), i = y * W + x;
                if (zz <= Z[i]) continue;
                const mo = cov * 1.5 - 0.62 + (1 - z / top) * 0.45 * (cov > 0 ? 1 : 0) + (lg - 0.5) * 1.6 + (gr - 0.5) * 0.3;
                if (mo > 0) { mossCol(ux, uy, 0.3 + 0.42 * lg + 0.2 * gr, cov > 0.9 ? 0.85 : null); put(i, zz + f * 3 * sm(0, 0.3, mo), c[0], c[1], c[2], 2); }
                else {
                  const vv = br * (0.8 + 0.3 * lg + 0.14 * gr), li = lg > 0.62 ? 0.25 : 0;
                  put(i, zz, (al[0] * (1 - li) + 150 * li) * vv, (al[1] * (1 - li) + 148 * li) * vv, (al[2] * (1 - li) + 96 * li) * vv, 4);
                }
              }
          }
          const r2 = rng(seed + 22), ns = (area / 620) * (s.stones ?? 1);
          for (let k = 0; k < ns; k++) {
            const x = r2() * W, y = r2() * H, e = r2(), rad = (4.5 + 17 * e * e * e * e + 4 * r2()) * f, cv = r2();
            if (samp(gI, x, y) < (mound ? 0.05 : 0.0) + (rad * 0.3) / (s.h * 0.5)) { continue; }
            if (!s.keep && samp(gM, x, y) < -0.35 && r2() < 0.72) continue;
            stone(x, y, rad, r2, (cv < 0.3 ? 0.5 : cv < 0.65 ? 0.28 : 0) * (s.cov ?? 1), 0.55 + r2() * 0.3);
          }
          const r3 = rng(seed + 33);
          (s.boulders || []).forEach(([x, y, rad, cov, tall]) => stone(x * R, y * R, rad, r3, cov, tall || 0.8));
          /* moss cushions: thousands of small fuzzy domes wherever moss is exposed */
          const r4 = rng(seed + 44), nt = area / (1.5 * (s.tuft || 1));
          for (let k = 0; k < nt; k++) {
            const x = (r4() * W) | 0, y = (r4() * H) | 0, e = r4(), t = r4(), i0 = y * W + x;
            if (M[i0] !== 2) continue;
            const q = Math.max(0.8, (0.7 + 1.25 * e * e) * f * R), z0 = Z[i0], ux = x * k1, uy = y * k1, hi = (1 + 1.3 * e) * f;
            mossCol(ux, uy, 0.2 + 0.5 * t * t + 0.42 * vn(ux * 0.17 + 9, uy * 0.17), null);
            const k0 = i0 * 3, cr = c[0] * 0.7 + C[k0] * 0.3, cg = c[1] * 0.7 + C[k0 + 1] * 0.3, cb = c[2] * 0.7 + C[k0 + 2] * 0.3, Q = Math.ceil(q);
            for (let yy = Math.max(0, y - Q); yy <= Math.min(H - 1, y + Q); yy++)
              for (let xx = Math.max(0, x - Q); xx <= Math.min(W - 1, x + Q); xx++) {
                const d = ((xx - x) * (xx - x) + (yy - y) * (yy - y)) / (q * q);
                if (d >= 1) continue;
                const i = yy * W + xx, g = T[(i * 7) & 65535], z = z0 + hi * (1 - d) - f * 1.2 + g * f * 0.9;
                if (z > Z[i] && M[i] === 2) { const v = 0.74 + 0.36 * (1 - d) + 0.18 * (g - 0.5); put(i, z, cr * v, cg * v, cb * v, 2); }
              }
          }
          /* twigs */
          const r5 = rng(seed + 55), Z0 = (s.twigs ?? 4) > 0 ? Z.slice() : Z;
          function twig(x, y, a, len, th, col, up) {
            const st = Math.ceil(len * R * 1.3), step = (len * R) / st, z0 = samp(gB, x, y) + 12 * f; let fork = 0.3 + r5() * 0.3, zl = null;
            for (let k = 0; k < st; k++) {
              const t = k / st, q = Math.max(0.7, th * (1 - 0.65 * t) * R), xi = x | 0, yi = y | 0;
              if (xi < 2 || yi < 2 || xi >= W - 2 || yi >= H - 2) return;
              const g = M[yi * W + xi] ? Z0[yi * W + xi] : z0; zl = zl === null ? g : zl + (g - zl) * 0.3;
              const z = zl + 1.2 * f + up * t * len, Q = Math.ceil(q);
              for (let yy = -Q; yy <= Q; yy++) for (let xx = -Q; xx <= Q; xx++) {
                const d = (xx * xx + yy * yy) / (q * q); if (d > 1) continue;
                const X = xi + xx, Y = yi + yy; if (X < 0 || Y < 0 || X >= W || Y >= H) continue;
                const i = Y * W + X, zz = z + (th * Math.sqrt(1 - d)); if (zz < Z[i]) continue;
                const v = 0.8 + 0.4 * T[(k * 13 + xx) & 65535]; put(i, zz, col[0] * v, col[1] * v, col[2] * v, 5);
              }
              x += Math.cos(a) * step; y += Math.sin(a) * step; a += (r5() - 0.5) * 0.09;
              if (t > fork && len > 20 * f) { fork = t + 0.25 + r5() * 0.2; twig(x, y, a + (r5() < 0.5 ? -1 : 1) * (0.5 + r5() * 0.4), len * 0.35, th * 0.6, col, up); }
            }
          }
          for (let k = 0; k < (s.twigs ?? 4); k++) {
            const x = (0.1 + 0.8 * r5()) * W, y = (0.15 + 0.7 * r5()) * H;
            if (samp(gI, x, y) < 0.2) continue;
            twig(x, y, r5() * 6.283, (50 + r5() * 90) * f, (1.1 + r5() * 1.3) * f, PAL.twig[(r5() * 3) | 0], 0);
          }
          /* a few leaves that landed last */
          const r6 = rng(seed + 66);
          for (let k = 0; k < (area / 2600) * (s.litter ?? 1); k++) {
            const x = r6() * W, y = r6() * H, i = (y | 0) * W + (x | 0);
            if (samp(gI, x, y) < 0.1 || M[i] === 4) continue;
            leaf(x, y, r6, (Z[i] - samp(gB, x, y)) / f + 1);
          }

          /* light it once */
          const lo = -60 * f, A = new Float32Array(n);
          for (let i = 0; i < n; i++) A[i] = M[i] ? Z[i] : NaN;
          const blur = (q) => {
            const t = new Float32Array(n), o = new Float32Array(n);
            for (let y = 0; y < H; y++) { let sum = 0, ct = 0; const r0 = y * W; for (let x = -q; x < W; x++) { const a = x + q, d = x - q - 1; if (a < W && M[r0 + a]) { sum += Z[r0 + a]; ct++; } if (d >= 0 && M[r0 + d]) { sum -= Z[r0 + d]; ct--; } if (x >= 0) t[r0 + x] = ct ? sum / ct : lo; } }
            const S = new Float64Array(W), K = new Int32Array(W);
            for (let y = -q; y < H; y++) { const a = y + q, d = y - q - 1; for (let x = 0; x < W; x++) { if (a < H && M[a * W + x]) { S[x] += t[a * W + x]; K[x]++; } if (d >= 0 && M[d * W + x]) { S[x] -= t[d * W + x]; K[x]--; } if (y >= 0) o[y * W + x] = K[x] ? S[x] / K[x] : lo; } }
            return o;
          };
          const q1 = Math.max(1, Math.round(2.5 * f * R)), q2 = Math.max(2, Math.round(11 * f * R)), B1 = blur(q1), B2 = blur(q2);
          const [lx, ly, lz] = s.sun || [0.52, -0.5, 0.69], lh = Math.hypot(lx, ly), sdx = lx / lh, sdy = ly / lh, tan = lz / lh, out = new Uint8ClampedArray(n * 4), hR = R / 2, gain = s.gain || 1;
          for (let y = 0; y < H; y++)
            for (let x = 0; x < W; x++) {
              const i = y * W + x, m = M[i]; if (!m) continue;
              const z = Z[i], zl = x && M[i - 1] ? Z[i - 1] : z, zr = x < W - 1 && M[i + 1] ? Z[i + 1] : z, zu = y && M[i - W] ? Z[i - W] : z, zd = y < H - 1 && M[i + W] ? Z[i + W] : z;
              let nx = (zl - zr) * hR, ny = (zu - zd) * hR; const sf = m === 2 ? 0.6 : 0.85; nx *= sf; ny *= sf;
              const mi = Math.max(0, (nx * lx + ny * ly + lz) / Math.sqrt(nx * nx + ny * ny + 1)),
                xa = x > q1 && M[i - q1] ? i - q1 : i, xb = x < W - q1 && M[i + q1] ? i + q1 : i, ya = y > q1 && M[i - q1 * W] ? i - q1 * W : i, yb = y < H - q1 && M[i + q1 * W] ? i + q1 * W : i, hq = R / (2 * q1),
                gx = (B1[xa] - B1[xb]) * hq, gy = (B1[ya] - B1[yb]) * hq, ma = Math.max(0, (gx * lx + gy * ly + lz) / Math.sqrt(gx * gx + gy * gy + 1)),
                dif = m === 2 ? 0.45 * mi + 0.55 * ma * (0.4 + 0.8 * mi) : 0.75 * mi + 0.25 * ma;
              let sh = 0; const jit = T[(i * 31 + y * 7) & 65535];
              for (let k = 1; k <= 11; k++) {
                const t = (k * k * 0.42 + k * 0.8) * f * R * (0.8 + 0.4 * jit), X = (x + sdx * t) | 0, Y = (y + sdy * t) | 0;
                if (X < 0 || Y < 0 || X >= W || Y >= H) break;
                const j = Y * W + X; if (!M[j]) continue;
                const ex = (Z[j] - z - (t / R) * tan) / (1.5 * f + 0.1 * t / R); if (ex > sh) sh = ex;
              }
              const shade = 1 - 0.8 * clamp(sh), o1 = clamp(1.04 - Math.max(0, B1[i] - z) / (4.2 * f)), o2 = clamp(1.06 - Math.max(0, B2[i] - z) / (20 * f)), ao = (0.25 + 0.75 * o1) * (0.18 + 0.82 * o2),
                d = dif * shade * 1.3, L0 = (0.3 + d * 1.0) * ao * gain, L1 = (0.29 + d * 0.95) * ao * gain, L2 = (0.31 + d * 0.84) * ao * gain, o = i * 4, kk = i * 3;
              out[o] = tone(C[kk] * L0); out[o + 1] = tone(C[kk + 1] * L1); out[o + 2] = tone(C[kk + 2] * L2); out[o + 3] = 255;
            }
          if (!s.el) return { w: W, h: H, data: out };

          /* stand the patch up: orthographic projection of the lit height field */
          const se = Math.sin(s.el), ce = Math.cos(s.el), OH = Math.round(s.oh * R), oy = s.oy * R, P = new Uint8ClampedArray(W * OH * 4);
          const [hb, hf] = s.haze || [0, 0], fog = [228, 219, 212];
          for (let x = 0; x < W; x++) {
            let top = null, pi = -1;
            for (let y = H - 1; y >= 0; y--) {
              const i = y * W + x; if (!M[i]) continue;
              const zt = M[i] === 5 ? Z[i] : 0.2 * Z[i] + 0.8 * B1[i], sy = Math.round(oy + (y - H / 2) * se - zt * R * ce);
              if (top === null) { top = sy + 2; pi = i; }
              if (sy < top) {
                const hz = hb + (hf - hb) * Math.pow(y / H, 0.8);
                for (let Y = Math.max(0, sy); Y < top && Y < OH; Y++) {
                  const u = (top - Y) / (top - sy), jt = top - sy > 3 ? 0.86 + 0.28 * T[(Y * 251 + x * 3) & 65535] : 1, o = (Y * W + x) * 4, a = i * 4, b = pi * 4;
                  P[o] = (out[a] * u + out[b] * (1 - u)) * jt; P[o + 1] = (out[a + 1] * u + out[b + 1] * (1 - u)) * jt; P[o + 2] = (out[a + 2] * u + out[b + 2] * (1 - u)) * jt; P[o + 3] = 255;
                  if (hz) { P[o] += (fog[0] - P[o]) * hz; P[o + 1] += (fog[1] - P[o + 1]) * hz; P[o + 2] += (fog[2] - P[o + 2]) * hz; }
                }
                top = sy;
              }
              pi = i;
            }
          }
          return { w: W, h: OH, data: P };
        }
        return { render, PAL };
      }

      /* every generated surface on the page */
      const SCANS = {
        hero: { shape: "mound", w: 1000, h: 500, rx: 470, ry: 232, R: 1.8, seed: 7, peak: 205, el: 0.42, oh: 420, oy: 300, moss: 0.25, stones: 1.05, twigs: 7, sun: [0.5, 0.12, 0.857], gain: 1.1,
          boulders: [[455, 238, 62, 1, 0.75], [585, 262, 44, 1, 0.85], [350, 300, 40, 1, 0.8], [520, 330, 30, 0.1, 0.8], [690, 300, 34, 0.2, 0.75], [255, 262, 30, 0, 0.9], [418, 372, 24, 0, 0.7], [765, 268, 26, 1, 0.8]] },
        rock: { shape: "mound", w: 300, h: 150, rx: 126, ry: 52, R: 2, f: 0.62, seed: 19, peak: 46, el: 0.42, oh: 130, oy: 92, moss: 0.5, twigs: 0, sun: [0.5, 0.12, 0.857], gain: 1.1, boulders: [[140, 70, 22, 1, 0.9], [188, 78, 13, 0, 0.8]] },
        near: { shape: "range", w: 800, h: 440, R: 2.6, f: 0.72, seed: 120, peak: 80, el: 0.4, oh: 330, oy: 232, moss: 0.22, stones: 0.9, twigs: 12, tuft: 1.3, sun: [0.62, 0.05, 0.783], gain: 1.12, haze: [0.4, 0],
          boulders: [[150, 300, 30, 1, 0.8], [310, 210, 24, 1, 0.8], [470, 330, 36, 1, 0.75], [520, 190, 20, 0.2, 0.9], [600, 270, 26, 0.1, 0.8], [690, 350, 22, 0, 0.8], [250, 360, 20, 0.15, 0.8], [400, 120, 22, 1, 0.8], [110, 150, 20, 0, 0.9]] },
        mid: { shape: "range", w: 1000, h: 330, R: 1.7, f: 0.5, seed: 205, peak: 58, el: 0.36, oh: 230, oy: 158, moss: 0.35, stones: 0.7, twigs: 0, tuft: 2, sun: [0.62, 0.05, 0.783], gain: 1.1, haze: [0.72, 0.42],
          boulders: [[300, 180, 20, 0, 0.9], [620, 120, 22, 1, 0.8], [760, 220, 18, 0.1, 0.9], [180, 90, 18, 1, 0.8]] },
        edge: { shape: "band", w: 1700, h: 126, R: 1.3, f: 0.85, seed: 64, moss: 0.3, stones: 1.3, twigs: 7 },
        litter: { w: 460, h: 460, R: 1.8, f: 1.25, seed: 31, moss: -0.55, stones: 0.5, twigs: 5, boulders: [[150, 300, 46, 1, 0.8], [330, 170, 26, 0.3, 0.8]] },
        bank: { w: 460, h: 460, R: 1.8, f: 1.15, seed: 42, moss: 0.2, stones: 2.3, twigs: 3, boulders: [[300, 220, 40, 0, 0.8], [120, 130, 32, 0.25, 0.8]] },
        cushion: { w: 460, h: 460, R: 1.8, f: 1.7, seed: 58, moss: 0.9, stones: 0.5, twigs: 1, boulders: [[250, 210, 120, 1, 0.75], [90, 370, 60, 1, 0.8], [405, 380, 40, 0, 0.8]] },
        bedBare: { w: 520, h: 380, R: 2, f: 1.3, seed: 77, moss: -3, cov: 0, keep: 1, litter: 0.55, stones: 2.6, twigs: 3 },
        bedMoss: { w: 520, h: 380, R: 2, f: 1.3, seed: 77, moss: 3, cov: 1.3, keep: 1, stones: 2.6, twigs: 3, litter: 0.3 },
        floor: { w: 900, h: 440, R: 1.5, f: 1.2, seed: 93, moss: 0.3, stones: 1.4, twigs: 6, boulders: [[690, 190, 74, 1, 0.8], [800, 320, 46, 1, 0.8], [590, 330, 34, 0.2, 0.8]] },
      };
      /* scan(name) -> Promise<canvas>. Two workers share the queue; if workers are blocked, jobs run here one at a time. */
      const scan = (() => {
        const cache = {}, wait = {}, lanes = [];
        const paint = (r) => { const c = document.createElement("canvas"); c.width = r.w; c.height = r.h; c.getContext("2d").putImageData(new ImageData(r.data, r.w, r.h), 0, 0); return c; };
        let local = null, chain = Promise.resolve(), turn = 0;
        const here = (name) => (chain = chain.then(() => new Promise((ok) => setTimeout(() => { local ||= ScanEngine(); ok(paint(local.render(SCANS[name]))); }, 30))));
        try {
          const url = URL.createObjectURL(new Blob([`const E=(${ScanEngine})();onmessage=(e)=>{const r=E.render(e.data.spec);postMessage({name:e.data.name,r},[r.data.buffer])}`], { type: "text/javascript" }));
          for (let k = 0; k < 2; k++) {
            const w = new Worker(url), mine = new Set();
            w.onmessage = (e) => { mine.delete(e.data.name); wait[e.data.name](paint(e.data.r)); };
            w.onerror = (e) => { e.preventDefault?.(); lanes.length = 0; mine.forEach((n) => here(n).then(wait[n])); mine.clear(); };
            lanes.push({ w, mine });
          }
        } catch { lanes.length = 0; }
        return (name) => (cache[name] ||= !lanes.length ? here(name) : new Promise((ok) => {
          const l = lanes[name === "hero" ? 0 : turn++ === 0 ? 1 : turn % 2];
          wait[name] = ok; l.mine.add(name); l.w.postMessage({ name, spec: SCANS[name] });
        }));
      })();
      scan("hero");
      scan("rock");
      scan("near");
      scan("mid");
    </script>
    <script>
      (() => {
        const REDUCE = matchMedia("(prefers-reduced-motion: reduce)").matches;
        const $ = (s) => document.querySelector(s),
          $$ = (s) => [...document.querySelectorAll(s)],
          clamp = (v) => Math.max(0, Math.min(1, v)),
          seg = (p, a, b) => clamp((p - a) / (b - a)),
          ease = (t) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);

        /* =====================================================================
           THE VALLEY: depth layers in a 1600×900 frame that a virtual camera
           dollies through as you scroll.
           ===================================================================== */
        const FW = 1600, FH = 900, VPX = 800, VPY = 410, ZEND = 4;
        const mk = (w, h) => Object.assign(document.createElement("canvas"), { width: w, height: h });
        const mkRng = (a) => () => {
          a |= 0; a = (a + 0x6d2b79f5) | 0;
          let t = Math.imul(a ^ (a >>> 15), 1 | a);
          t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
        const mkNoise = (seed) => {
          const r = mkRng(seed), v = new Float32Array(1024);
          for (let i = 0; i < 1024; i++) v[i] = r();
          const n = (x) => {
            const i = Math.floor(x), f = x - i, u = f * f * (3 - 2 * f);
            return v[i & 1023] * (1 - u) + v[(i + 1) & 1023] * u;
          };
          return (x, o = 4) => {
            let a = 0, am = 0.5, fr = 1, nm = 0;
            for (let k = 0; k < o; k++) { a += n(x * fr + k * 17.31) * am; nm += am; am *= 0.5; fr *= 2.07; }
            return a / nm;
          };
        };
        const mkNoise2 = (seed) => {
          const r = mkRng(seed), v = new Float32Array(65536);
          for (let i = 0; i < 65536; i++) v[i] = r();
          const at = (x, y) => v[((y & 255) << 8) | (x & 255)];
          const n = (x, y) => {
            const xi = Math.floor(x), yi = Math.floor(y), xf = x - xi, yf = y - yi,
              u = xf * xf * (3 - 2 * xf), w = yf * yf * (3 - 2 * yf),
              a = at(xi, yi), b = at(xi + 1, yi), c = at(xi, yi + 1), d = at(xi + 1, yi + 1);
            return a + (b - a) * u + (c - a) * w + (a - b - c + d) * u * w;
          };
          return (x, y, o = 4) => {
            let a = 0, am = 0.5, fr = 1, nm = 0;
            for (let k = 0; k < o; k++) { a += n(x * fr + k * 31.7, y * fr + k * 11.3) * am; nm += am; am *= 0.5; fr *= 2.03; }
            return a / nm;
          };
        };
        const hexA = (hex, a) => hex + Math.round(clamp(a) * 255).toString(16).padStart(2, "0");
        const lerpHex = (a, b, t) => {
          const A = parseInt(a.slice(1), 16), B = parseInt(b.slice(1), 16),
            ch = (s) => Math.round(((A >> s) & 255) * (1 - t) + ((B >> s) & 255) * t);
          return "#" + ((1 << 24) | (ch(16) << 16) | (ch(8) << 8) | ch(0)).toString(16).slice(1);
        };
        const lin = (g, x0, y0, x1, y1, stops) => {
          const gr = g.createLinearGradient(x0, y0, x1, y1);
          stops.forEach(([o, c]) => gr.addColorStop(o, c));
          return gr;
        };
        // vertical colour that holds until y1 then fades to transparent by y2
        const vfade = (g, y0, y1, y2, col) => lin(g, 0, y0, 0, y2, [[0, col], [clamp((y1 - y0) / (y2 - y0)), col], [1, hexA(col, 0)]]);
        function ridge(base, amp, freq, seed, step = 5) {
          const n = mkNoise(seed), pts = [], p = new Path2D();
          p.moveTo(-80, 1300);
          for (let x = -80; x <= 1680; x += step) {
            const y = base - amp * (n(x * freq + 50, 5) - 0.3) * 1.6;
            pts.push([x, y]); p.lineTo(x, y);
          }
          p.lineTo(1680, 1300); p.closePath();
          return { p, pts };
        }
        const fadeSolid = (d) => clamp((d - 0.05) / 0.4);
        function band(z, cy, half, a, col = "236,228,222", fade = fadeSolid) {
          return {
            z, fade,
            draw(g) {
              g.fillStyle = lin(g, 0, cy - half * 2, 0, cy + half * 2, [
                [0, `rgba(${col},0)`], [0.25, `rgba(${col},${a * 0.7})`], [0.5, `rgba(${col},${a})`],
                [0.75, `rgba(${col},${a * 0.7})`], [1, `rgba(${col},0)`],
              ]);
              g.fillRect(-4000, -4000, 9600, 9000);
            },
          };
        }

        function drawSky(g) {
          g.fillStyle = lin(g, 0, 0, 0, FH, [[0, "#d3c8c1"], [0.42, "#ece4de"], [0.62, "#f0e9e4"], [1, "#ddd1ca"]]);
          g.fillRect(-400, -400, 2400, 1700);
          const sun = g.createRadialGradient(1180, 160, 0, 1180, 160, 560);
          sun.addColorStop(0, "rgba(255,255,252,.6)"); sun.addColorStop(1, "rgba(255,255,252,0)");
          g.fillStyle = sun; g.fillRect(-400, -400, 2400, 1700);
          for (const [an, wd, al] of [[2.2, 0.05, 0.14], [2.45, 0.035, 0.1], [2.0, 0.03, 0.1], [2.7, 0.025, 0.08], [1.85, 0.04, 0.09]]) {
            const len = 1500;
            g.fillStyle = lin(g, 1180, 160, 1180 + Math.cos(an) * len, 160 + Math.sin(an) * len, [[0, `rgba(255,255,246,${al})`], [1, "rgba(255,255,246,0)"]]);
            g.beginPath(); g.moveTo(1180, 160);
            g.lineTo(1180 + Math.cos(an - wd) * len, 160 + Math.sin(an - wd) * len);
            g.lineTo(1180 + Math.cos(an + wd) * len, 160 + Math.sin(an + wd) * len);
            g.fill();
          }
        }

        /* ---------- plain misty ridges: the far horizon, and a stand-in until the terrain arrives ---------- */
        function buildRidges(z, rows, until) {
          const R = rows.map(([b, a, f, s, col]) => ({ ...ridge(b, a, f, s), col }));
          return { z, fade: fadeSolid, until, draw(g) { if (this.until && this.until.a >= 1) return; R.forEach((rd) => { g.fillStyle = vfade(g, 300, 560, 700, rd.col); g.fill(rd.p); }); } };
        }
        /* ---------- a bare beech sapling, lit from the right ---------- */
        function sapling(g, x, y, h, r, tint) {
          const limb = (x0, y0, a, len, w, depth) => {
            const n = 5, p = [[x0, y0]];
            for (let k = 1; k <= n; k++) { a += (r() - 0.5) * 0.22 - Math.cos(a) * 0.03; p.push([p[k - 1][0] + (Math.cos(a) * len) / n, p[k - 1][1] + (Math.sin(a) * len) / n]); }
            for (let k = 1; k <= n; k++) {
              const t = w * (1 - (0.55 * k) / n);
              g.lineWidth = t; g.strokeStyle = tint[0];
              g.beginPath(); g.moveTo(...p[k - 1]); g.lineTo(...p[k]); g.stroke();
              g.lineWidth = t * 0.4; g.strokeStyle = tint[1];
              g.beginPath(); g.moveTo(p[k - 1][0] + t * 0.25, p[k - 1][1]); g.lineTo(p[k][0] + t * 0.25, p[k][1]); g.stroke();
              if (depth && (k > 1 || depth < 3)) limb(p[k][0], p[k][1], a + (r() < 0.5 ? -1 : 1) * (0.45 + r() * 0.55), len * (0.62 - 0.07 * k) * (0.8 + r() * 0.4), t * 0.62, depth - 1);
            }
          };
          g.lineCap = "round";
          limb(x, y + 1, -Math.PI / 2 + (r() - 0.5) * 0.15, h * 0.85, h * 0.04, 3);
        }
        /* ---------- spore stalks: what a moss carpet sends up when it is ready to spread ---------- */
        function spores(g, x, y, n, h, r) {
          for (let k = 0; k < n; k++) {
            const bx = x + (r() - 0.5) * n * 0.9, by = y + r() * 5, l = h * (0.6 + r() * 0.6), lean = (r() - 0.4) * l * 0.35;
            g.strokeStyle = "#7c5138"; g.lineWidth = 0.35; g.lineCap = "round";
            g.beginPath(); g.moveTo(bx, by); g.quadraticCurveTo(bx, by - l * 0.6, bx + lean, by - l); g.stroke();
            g.fillStyle = r() < 0.4 ? "#a35734" : "#c0af55";
            g.beginPath(); g.ellipse(bx + lean + 0.5, by - l, 0.6, 1.3, 0.5, 0, 6.283); g.fill();
          }
        }
        /* ---------- generated terrain: one relief per depth, mirrored at the sides where only mist is ever seen ---------- */
        const topOf = (c) => {
          const d = c.getContext("2d").getImageData(0, 0, c.width, c.height).data, o = new Float32Array(c.width);
          for (let x = 0; x < c.width; x++) { let y = 0; while (y < c.height && d[(y * c.width + x) * 4 + 3] < 128) y++; o[x] = y; }
          return o;
        };
        function terrain(z, x0, y0, w, h, fadeFrom) {
          return {
            z, fade: fadeSolid, a: 0, img: null,
            set(src, dress) {
              const c = mk(src.width, src.height), g = c.getContext("2d"), k = src.width / w, top = topOf(src);
              g.drawImage(src, 0, 0);
              g.setTransform(k, 0, 0, k, -x0 * k, -y0 * k);
              dress?.(g, (x) => y0 + top[Math.max(0, Math.min(src.width - 1, Math.round((x - x0) * k)))] / k);
              g.globalCompositeOperation = "destination-in";
              g.fillStyle = lin(g, 0, fadeFrom, 0, y0 + h, [[0, "#000"], [1, "rgba(0,0,0,0)"]]);
              g.fillRect(x0, y0, w, h);
              this.img = c;
            },
            draw(g) {
              if (!this.img) return;
              g.globalAlpha *= this.a;
              g.drawImage(this.img, x0, y0, w, h);
              for (const s of [x0, x0 + w]) { g.save(); g.translate(2 * s, 0); g.scale(-1, 1); g.drawImage(this.img, x0, y0, w, h); g.restore(); }
            },
          };
        }
        const NEAR = terrain(7, 400, 362, 800, 330, 628), MID = terrain(10, 300, 372, 1000, 230, 540), FAR = terrain(13, 250, 372, 1100, 170, 480);
        function fluxTower(g, tx, tb, th) {
          const p = new Path2D(), L = (u) => tx - 9 + 6 * u, Rr = (u) => tx + 9 - 6 * u;
          p.moveTo(L(0), tb); p.lineTo(L(1), tb - th); p.moveTo(Rr(0), tb); p.lineTo(Rr(1), tb - th);
          for (let i = 0; i < 6; i++) {
            const u0 = i / 6, u1 = (i + 1) / 6;
            p.moveTo(L(u0), tb - th * u0); p.lineTo(Rr(u1), tb - th * u1); p.moveTo(Rr(u0), tb - th * u0); p.lineTo(L(u1), tb - th * u1);
            p.moveTo(L(u1), tb - th * u1); p.lineTo(Rr(u1), tb - th * u1);
          }
          p.moveTo(tx, tb - th); p.lineTo(tx, tb - th - 10); p.moveTo(tx - 9, tb - th - 6); p.lineTo(tx + 9, tb - th - 6);
          g.strokeStyle = "#2c2018"; g.lineWidth = 1.2; g.stroke(p);
          g.save(); g.translate(0.45, 0); g.strokeStyle = "rgba(206,183,176,.75)"; g.lineWidth = 0.4; g.stroke(p); g.restore();
          const gl = g.createRadialGradient(tx, tb - th - 11, 0, tx, tb - th - 11, 11);
          gl.addColorStop(0, "rgba(210,198,92,.85)"); gl.addColorStop(1, "rgba(210,198,92,0)");
          g.fillStyle = gl; g.fillRect(tx - 12, tb - th - 23, 24, 24);
          g.fillStyle = "#d2c65c"; g.beginPath(); g.arc(tx, tb - th - 11, 2, 0, 6.283); g.fill();
        }
        /* ---------- shared per-pixel shader: moss-capped floating rock ----------
           Analytic silhouette → height field → bump-mapped lighting (sun upper-right),
           moss clumps + spore speckles on top, lichen-flecked rock strata below,
           hanging moss strands over the lip, fog swallowing the base. */
        const sm = (a, b, x) => { const t = clamp((x - a) / (b - a)); return t * t * (3 - 2 * t); };
        const mixc = (a, b, t) => [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t, a[2] + (b[2] - a[2]) * t];
        const rgb = (c, f = 1) => `rgb(${Math.min(255, c[0] * f) | 0},${Math.min(255, c[1] * f) | 0},${Math.min(255, c[2] * f) | 0})`;
        const LX = 0.45, LY = -0.72, LZ = 0.53;
        function islandShader(o) {
          const { cx, cy, rx, back, front, depth, seed, x0, y0, w, h, R } = o,
            fog = o.fog || [226, 216, 210], haze = o.haze || 0, fogAlpha = !!o.fogAlpha,
            W = Math.ceil(w * R), Hh = Math.ceil(h * R),
            N = mkNoise2(seed), n1 = mkNoise(seed + 1), n2 = mkNoise(seed + 2), n3 = mkNoise(seed + 3), n4 = mkNoise(seed + 4),
            cBY = new Float32Array(W), cFY = new Float32Array(W), cDY = new Float32Array(W),
            cUY = new Float32Array(W), cU = new Float32Array(W), cS = new Float32Array(W);
          for (let px = 0; px < W; px++) {
            const fx = x0 + (px + 0.5) / R, u = (fx - cx) / rx, q = Math.max(0, 1 - u * u), sq = Math.sqrt(q);
            cU[px] = u; cS[px] = sq;
            if (q <= 0) { cBY[px] = 1e9; continue; }
            cBY[px] = cy - back * sq * (0.8 + 0.4 * n1(u * 6 + 3, 3));
            cFY[px] = cy + front * sq + front * 0.14 * (n2(u * 14, 3) - 0.5) * sq;
            cDY[px] = cFY[px] + front * sq * (0.2 + 0.8 * Math.pow(q, 0.7) * n4(u * 5, 3) + 0.7 * Math.pow(n4(u * 55 + 7, 3), 2) + 0.4 * Math.pow(n4(u * 260 + 3, 2), 3));
            const uu = (u + 1) / 2, s = Math.sin(Math.PI * Math.pow(uu, 1.08));
            cUY[px] = cFY[px] + depth * Math.pow(s, 2.6) * (0.86 + 0.28 * n3(u * 3, 3)) + depth * 0.07 * (n3(u * 22 + 9, 2) - 0.5) * s;
          }
          const n = W * Hh, H1 = new Float32Array(n), H2 = new Float32Array(n), RG = new Uint8Array(n),
            A1 = new Float32Array(n), A2 = new Float32Array(n);
          for (let py = 0; py < Hh; py++) {
            const fy = y0 + (py + 0.5) / R;
            for (let px = 0; px < W; px++) {
              const bY = cBY[px];
              if (fy < bY - 1 / R) continue;
              const i = py * W + px, u = cU[px], fY = cFY[px];
              if (fy < fY) {
                const v = (fy - bY) / (fY - bY + 1e-6), tx = u * 34, ty = (v - 0.5) * 2 * cS[px] * 34;
                H1[i] = 0.42 * N(tx * 0.17, ty * 0.17, 4) + 0.43 * N(tx, ty, 3) + 0.15 * N(tx * 4.6, ty * 4.6, 2);
                A1[i] = clamp((fy - bY) * R + 0.5); RG[i] = 1;
              } else {
                const uY = cUY[px], dY = cDY[px];
                if (fy < uY + 2 / R) {
                  const tx = u * 11, ty = ((fy - cy) / rx) * 30, rr = 1 - Math.abs(2 * N(tx * 0.6, ty * 0.35, 4) - 1);
                  H1[i] = 0.42 * rr + 0.3 * N(tx * 2.6, ty * 2.2, 3) + 0.28 * (0.5 + 0.5 * Math.sin(ty * 0.9 + 5 * N(tx * 0.2, ty * 0.2, 2)));
                  A1[i] = clamp((uY - fy) * R * 0.35); RG[i] = 2;
                }
                if (fy < dY + 1 / R) {
                  const tx = u * 150, ty = ((fy - cy) / rx) * 14;
                  H2[i] = 0.45 * N(tx, ty, 3) + 0.35 * N(tx * 0.3, ty * 2.5, 3) + 0.2 * N(tx * 3, ty * 0.6, 2);
                  A2[i] = clamp((dY - fy) * R * 0.3) * (0.75 + 0.25 * sm(0.2, 0.6, H2[i])); RG[i] |= 4;
                }
              }
            }
          }
          const c = mk(W, Hh), g = c.getContext("2d"), img = g.createImageData(W, Hh), D = img.data, bS = (rx * R) / 940,
            MD = [60, 57, 27], MM = [114, 105, 50], MB = [192, 175, 85], MS = [162, 173, 86], MK = [46, 57, 22],
            RD = [92, 76, 68], RL = [178, 156, 148], LI = [149, 137, 84], LO = [163, 87, 52], RW = [58, 44, 35],
            DD = [34, 24, 17], DL = [104, 82, 50];
          const shade = (nx, ny, nz) => Math.max(0, (nx * LX + ny * LY + nz * LZ) / Math.hypot(nx, ny, nz));
          for (let py = 1; py < Hh - 1; py++) {
            const fy = y0 + (py + 0.5) / R;
            for (let px = 1; px < W - 1; px++) {
              const i = py * W + px, rg = RG[i];
              if (!rg) continue;
              const u = cU[px], fY = cFY[px];
              let col = null, a = 0;
              if (rg === 1) {
                const hh = H1[i], b = 7 * bS, dx = (H1[i + 1] - H1[i - 1]) * b, dy = (H1[i + W] - H1[i - W]) * b,
                  dif = shade(-dx + u * 0.35, -dy - 0.9, 0.45),
                  v = (fy - cBY[px]) / (fY - cBY[px] + 1e-6), tx = u * 34, ty = (v - 0.5) * 2 * cS[px] * 34;
                let cl = mixc(MD, MM, sm(0.3, 0.72, hh));
                cl = mixc(cl, MB, sm(0.6, 0.88, hh) * 0.85);
                const cv = N(tx * 0.07 + 30, ty * 0.07, 3);
                cl = mixc(cl, MS, sm(0.6, 0.78, cv) * 0.45);
                cl = mixc(cl, MK, sm(0.42, 0.22, cv) * 0.45);
                const sp = N(tx * 7 + 90, ty * 7, 1);
                if (sp > 0.84) cl = mixc(cl, [218, 196, 100], Math.min(1, (sp - 0.84) / 0.1) * 0.7);
                const ao = 0.55 + 0.45 * sm(0.22, 0.7, hh), lip = 1 - 0.3 * sm(0.8, 1, v), L = (0.36 + 0.95 * dif) * ao * lip,
                  tr = sm(0.7, 0.95, hh) * dif * 28;
                col = [cl[0] * L * 0.97 + tr * 0.8, cl[1] * L + tr, cl[2] * L * 0.94 + tr * 0.3];
                a = A1[i];
              } else {
                let rc = null, ra = 0;
                if (rg & 2) {
                  const hh = H1[i], b = 4 * bS, dx = (H1[i + 1] - H1[i - 1]) * b, dy = (H1[i + W] - H1[i - W]) * b,
                    dif = shade(-dx + u * 0.95, -dy + 0.45, 0.8),
                    tx = u * 11, ty = ((fy - cy) / rx) * 30, gn = N(tx * 0.35 + 50, ty * 0.35, 3);
                  let cl = mixc(RD, RL, sm(0.25, 0.75, gn * 0.6 + hh * 0.4));
                  cl = mixc(cl, LI, sm(0.6, 0.72, N(tx * 1.3 + 80, ty * 0.9, 3)) * 0.75);
                  if (N(tx * 3.5 + 20, ty * 2.5, 2) > 0.76) cl = mixc(cl, LO, 0.55);
                  const dd = (fy - fY) / depth;
                  cl = mixc(cl, RW, (1 - sm(0, 0.22, dd)) * 0.55);
                  const ao = (0.55 + 0.45 * hh) * (0.35 + 0.65 * sm(0, 0.12, dd)), L = (0.42 + 0.9 * dif) * ao;
                  rc = [cl[0] * L, cl[1] * L, cl[2] * L * 1.03];
                  const f = sm(0.3, 1.0, dd) * 0.92;
                  if (fogAlpha) { ra = A1[i] * (1 - f * 0.85); rc = mixc(rc, fog, f * 0.5); }
                  else { rc = mixc(rc, fog, f); ra = A1[i]; }
                }
                if (rg & 4) {
                  const hh = H2[i], b = 3 * bS, dx = (H2[i + 1] - H2[i - 1]) * b,
                    dif = shade(-dx + u * 0.6, 0.05, 1), dd = (fy - fY) / (cDY[px] - fY + 1e-6),
                    cl = mixc(mixc(DD, DL, sm(0.25, 0.8, hh)), MM, (1 - sm(0, 0.35, dd)) * 0.35), L = (0.32 + 0.85 * dif) * (0.5 + 0.5 * (1 - dd)),
                    dc = [cl[0] * L, cl[1] * L, cl[2] * L], da = A2[i];
                  if (rc) {
                    a = da + ra * (1 - da);
                    const wr = (ra * (1 - da)) / (a || 1);
                    col = mixc(dc, rc, wr);
                  } else { col = dc; a = da; }
                } else { col = rc; a = ra; }
              }
              if (!col || a <= 0) continue;
              if (haze) col = mixc(col, fog, haze);
              const k = i * 4;
              D[k] = col[0]; D[k + 1] = col[1]; D[k + 2] = col[2]; D[k + 3] = a * 255;
            }
          }
          g.putImageData(img, 0, 0);
          const col = (fx) => Math.max(0, Math.min(W - 1, Math.round((fx - x0) * R)));
          c.mid = (fx) => (cBY[col(fx)] + cFY[col(fx)]) / 2;
          c.front = (fx) => cFY[col(fx)];
          c.drip = (fx) => cDY[col(fx)];
          return c;
        }
        /* ---------- distant floating rocks: the same rock as in the foreground, lost in haze ---------- */
        const MINIS = {
          z: 6, fade: fadeSolid, img: null,
          set(rock) {
            const c = (this.img = mk(600, 600)), g = c.getContext("2d");
            g.drawImage(rock, 0, 0);
            g.globalCompositeOperation = "source-atop"; g.fillStyle = "rgba(226,216,210,.42)"; g.fillRect(0, 0, 600, 600);
          },
          draw(g) {
            if (!this.img) return;
            [[470, 300, 17], [1140, 262, 14], [1320, 392, 9], [300, 420, 8], [1010, 345, 7]].forEach(([x, y, s], i) => {
              g.save(); g.translate(x, y); g.scale(i % 2 ? -1 : 1, 1); g.drawImage(this.img, -s * 1.25, -s * 0.75, s * 2.5, s * 2.5); g.restore();
            });
          },
        };
        /* ---------- the floating bank: generated relief on a broken rock underside ---------- */
        const ROOT = mkRng(36);
        function underside(o, roots) {
          const c = islandShader(o), g = c.getContext("2d");
          g.setTransform(o.R, 0, 0, o.R, -o.x0 * o.R, -o.y0 * o.R);
          g.lineCap = "round";
          for (let i = 0; i < roots; i++) {
            const x = o.cx + (ROOT() - 0.5) * o.rx * 1.6, k = o.rx / 470, y = c.drip(x) - 6 * k, len = (30 + ROOT() * 115) * k, sw = (ROOT() - 0.5) * 34 * k, p = new Path2D();
            p.moveTo(x, y); p.bezierCurveTo(x + 8 * k, y + len * 0.3, x - 10 * k + sw * 0.3, y + len * 0.65, x + sw, y + len);
            g.strokeStyle = lin(g, 0, y, 0, y + len, [[0, "rgba(67,49,36,.9)"], [1, "rgba(169,131,116,0)"]]);
            g.lineWidth = (1.2 + ROOT() * 1.5) * Math.max(0.6, k); g.stroke(p);
          }
          return c;
        }
        const BANK = {
          z: 2.9, fade: fadeSolid, top: null, shade: null, dim: 0, drawn: 0,
          base: underside({ cx: 800, cy: 520, rx: 452, back: 60, front: 78, depth: 330, seed: 35, x0: 320, y0: 430, w: 960, h: 470, R: 1.6, haze: 0.03 }, 30),
          draw(g) {
            if (!this.top) return;
            this.drawn = this.dim;
            g.drawImage(this.base, 320, 430, 960, 470);
            g.drawImage(this.top, 300, 220, 1000, 420);
            if (this.dim > 0.004) { const a = g.globalAlpha; g.globalAlpha = a * this.dim; g.drawImage(this.shade, 300, 220, 1000, 680); g.globalAlpha = a; }
          },
          setTop(top) {
            this.top = top;
            const c = (this.shade = mk(1000, 680)), g = c.getContext("2d");
            g.drawImage(this.base, 20, 210, 960, 470); g.drawImage(top, 0, 0, 1000, 420);
            g.globalCompositeOperation = "source-in"; g.fillStyle = "#120d0a"; g.fillRect(0, 0, 1000, 680);
          },
        };
        const LAYERS = [
          buildRidges(16, [[388, 48, 0.0035, 1, "#d0c5bd"], [408, 38, 0.0055, 2, "#c7bbb1"]]),
          buildRidges(13, [[436, 30, 0.008, 3, "#bfb3a7"]], FAR), FAR, band(12, 440, 46, 0.4),
          buildRidges(10, [[462, 30, 0.0065, 4, "#b3a899"]], MID), MID, band(8.6, 478, 46, 0.34),
          buildRidges(7, [[505, 28, 0.007, 6, "#8d8868"]], NEAR), NEAR, MINIS,
          band(5.4, 470, 90, 0.22, "236,228,222", (d) => clamp((d - 1.6) / 1.6)), band(3.5, 500, 150, 0.8, "236,228,222", (d) => clamp((d - 0.02) / 0.9)),
          BANK,
        ];
        // renders the scene at camera progress t (0..1) into a canvas, cover-fitted like object-fit: cover
        function renderScene(g, t, cw, ch, only) {
          const k = Math.max(cw / FW, ch / FH), ox = (cw - FW * k) / 2, oy = (ch - FH * k) / 2, c = t * ZEND;
          g.setTransform(1, 0, 0, 1, 0, 0); g.globalAlpha = 1;
          if (only) g.clearRect(0, 0, cw, ch);
          else { g.setTransform(k, 0, 0, k, ox, oy); drawSky(g); }
          g.imageSmoothingQuality = "high";
          for (const L of LAYERS) {
            if (only && L !== only) continue;
            const d = L.z - c, a = L.fade(d);
            if (a <= 0.002 || d <= 0) continue;
            const s = L.z / d;
            g.globalAlpha = a;
            g.setTransform(k * s, 0, 0, k * s, ox + k * VPX * (1 - s), oy + k * VPY * (1 - s));
            L.draw(g);
          }
          g.setTransform(1, 0, 0, 1, 0, 0); g.globalAlpha = 1;
        }

        /* =====================================================================
           PAGE LOGIC
           ===================================================================== */
        const story = $("#story"),
          stage = $(".stage"),
          nav = $("nav"),
          mistEl = $(".mist"),
          cam = $("#cam"),
          camF = $("#camF"),
          canvas = $("#cv"),
          ctx = canvas.getContext("2d", { alpha: false }),
          fog = $("#fog"),
          layers = ["#L0", "#L1", "#L2", "#L3", "#L4"].map($),
          acctText =
            "Bryo's growth engine models every colony at the millimetre scale — predicting where moss will spread, what it needs next, and when to step in — so living surfaces take hold in weeks, not seasons.";
        $("#acct").innerHTML = acctText
          .split(/(\s+)/)
          .map((w) => (w.trim() ? `<span>${w}</span>` : w))
          .join("");

        // floating rocks: the same relief on a smaller underside
        scan("rock").then((top) => {
          const o = { cx: 150, cy: 92, rx: 119, back: 14, front: 17, depth: 170, seed: 9, x0: 0, y0: 0, w: 300, h: 300, R: 2, fogAlpha: true }, base = underside(o, 9);
          $$("[data-rock]").forEach((c) => {
            c.width = c.height = 600;
            const g = c.getContext("2d");
            g.drawImage(base, 0, 0); g.drawImage(top, 0, 0);
          });
          MINIS.set($("[data-rock]"));
          dirty = true;
        });
        // the valley: near hills carry the flux tower, saplings and spore stalks; the far range is the mid one seen again, further off
        scan("near").then((src) => NEAR.set(src, (g, top) => {
          const r = mkRng(88);
          [[700, 30, 4], [742, 22, 2], [905, 34, 3], [948, 24, 5], [1010, 38, 6], [1086, 28, 3], [520, 30, 5], [478, 22, 3], [1150, 30, 5], [430, 34, 6]].forEach(([x, h, dy]) => sapling(g, x, top(x) + dy, h, r, ["#55463a", "#b9a698"]));
          fluxTower(g, 612, top(612) + 7, 64);
          for (let i = 0; i < 13; i++) { const x = 410 + r() * 780; spores(g, x, top(x) + 8 + r() * r() * 110, 4 + ((r() * 6) | 0), 5 + r() * 4, r); }
        }));
        scan("mid").then((src) => {
          MID.set(src, (g, top) => {
            const r = mkRng(91);
            for (let i = 0; i < 26; i++) { const x = 320 + r() * 960; sapling(g, x, top(x) + 1 + r() * 5, 9 + r() * 10, r, ["#9b8d80", "#c9bab0"]); }
          });
          const c = mk(src.width, src.height), g = c.getContext("2d");
          g.translate(src.width, 0); g.scale(-1, 1); g.drawImage(src, 0, 0);
          g.globalCompositeOperation = "source-atop"; g.fillStyle = "rgba(226,217,210,.55)"; g.fillRect(0, 0, src.width, src.height);
          FAR.set(c);
        });
        // the bank arrives from its worker; then bake the cut-out that sits in front of the headline
        scan("hero").then((top) => {
          BANK.setTop(top);
          const fc = mk(2400, 1350), fg = fc.getContext("2d");
          renderScene(fg, 0, 2400, 1350, BANK);
          fg.globalCompositeOperation = "destination-in";
          fg.fillStyle = lin(fg, 0, 380 * 1.5, 0, 470 * 1.5, [[0, "#000"], [1, "rgba(0,0,0,0)"]]);
          fg.fillRect(0, 0, 2400, 1350);
          $("#bankImg").src = fc.toDataURL("image/png");
          dirty = true;
          // everything below the fold, in page order
          ["edge", "litter", "bank", "cushion", "floor"].forEach((name) =>
            scan(name).then((src) => $$(`canvas[data-scan="${name}"]`).forEach((c) => {
              c.width = src.width; c.height = src.height;
              c.getContext("2d").drawImage(src, 0, 0);
              c.classList.add("ready");
            })));
        });

        let W = innerWidth,
          H = innerHeight,
          sp = 0, sx = 0, sy = 0, mx = 0, my = 0,
          want = 0, shown = -1, rendered = -1, dirty = true,
          NF = 121, lastT = 0, statsStarted = false;
        function layoutCanvas() {
          W = innerWidth;
          H = innerHeight;
          const d = Math.min(devicePixelRatio || 1, 1.5);
          canvas.width = Math.round(canvas.clientWidth * d);
          canvas.height = Math.round(canvas.clientHeight * d);
          dirty = true;
        }
        function layoutHero() {
          const hero = $("#heroCopy"),
            line = hero.querySelector("h1"),
            W = innerWidth,
            H = innerHeight;
          if (W < 821) {
            // phones: sit the headline on the summit, on one line when the screen is short
            const SH = $(".stage").clientHeight, ph = SH * 1.12, pk = Math.max((W * 1.06) / 1600, ph / 900),
              summit = -0.09 * SH + (ph - 900 * pk) / 2 + 243 * pk + 0.06 * SH;
            line.style.fontSize = "";
            if (summit - hero.offsetHeight < 58) line.style.fontSize = W * 0.084 + "px";
            hero.style.top = Math.max(58, Math.min(0.125 * SH, summit + 4 - hero.offsetHeight)) + "px";
            return;
          }
          const bw = W * 1.06,
            bh = H * 1.12,
            k = Math.max(bw / 1600, bh / 900),
            bankTop = -0.09 * H + (bh - 900 * k) / 2 + 243 * k + 0.06 * H;
          let fs = Math.min(104, 72 * k);
          line.style.fontSize = fs + "px";
          if (line.scrollWidth > W * 0.86) {
            fs *= (W * 0.86) / line.scrollWidth;
            line.style.fontSize = fs + "px";
          }
          requestAnimationFrame(() => {
            const blockH = hero.offsetHeight;
            hero.style.top = bankTop + 0.1 * fs - blockH + "px";
          });
        }
        addEventListener("resize", () => {
          layoutCanvas();
          layoutHero();
        });
        document.fonts?.ready.then(layoutHero);
        layoutCanvas();
        layoutHero();
        function drawWant(vp) {
          if (dirty || Math.abs(vp - rendered) > 1e-5) {
            renderScene(ctx, vp, canvas.width, canvas.height);
            rendered = vp;
            dirty = false;
          }
          shown = want;
        }
        const rocks = $$(".rock");
        // hotspots and feature rows toggle one at a time; buttons for keyboard and screen readers
        const toggles = (sel) => {
          const all = $$(sel);
          all.forEach((el) => {
            el.tabIndex = 0;
            el.setAttribute("role", "button");
            el.setAttribute("aria-pressed", "false");
            el.addEventListener("click", () => {
              const on = !el.classList.contains("on");
              all.forEach((x) => {
                x.classList.toggle("on", x === el && on);
                x.setAttribute("aria-pressed", String(x === el && on));
              });
            });
            el.addEventListener("keydown", (e) => {
              if (e.key === "Enter" || e.key === " ") { e.preventDefault(); el.click(); }
            });
          });
        };
        toggles(".hotspot");
        toggles(".feat");
        $$(".sol-card").forEach((card) => {
          card.addEventListener("pointermove", (e) => {
            const r = card.getBoundingClientRect(),
              x = (e.clientX - r.left) / r.width - 0.5,
              y = (e.clientY - r.top) / r.height - 0.5;
            card.style.transform = `perspective(1000px) rotateY(${x * 6}deg) rotateX(${-y * 6}deg)`;
          });
          card.addEventListener("pointerleave", () => (card.style.transform = ""));
        });
        const statEls = $$(".stat strong");
        function startStats() {
          if (statsStarted) return;
          statsStarted = true;
          const start = performance.now();
          function tick(now) {
            const t = REDUCE ? 1 : ease(clamp((now - start) / 1600));
            statEls.forEach((el) => {
              const n = Number(el.dataset.count),
                v = n * t,
                d = Number(el.dataset.decimals || 0);
              el.textContent = el.dataset.format === "comma" ? Math.round(v).toLocaleString("en-US") : v.toFixed(d);
            });
            if (t < 1) requestAnimationFrame(tick);
          }
          requestAnimationFrame(tick);
        }
        function frame(now) {
          const dt = Math.min(64, now - (lastT || now));
          lastT = now;
          const rect = story.getBoundingClientRect(),
            p = clamp(-rect.top / (story.offsetHeight - innerHeight));
          sp += (p - sp) * (1 - Math.pow(0.86, dt / 16.7));
          if (Math.abs(p - sp) < 0.0002) sp = p;
          const vp = ease(seg(sp, 0.05, 0.7));
          // the bank falls into shade while the headline sits on it
          BANK.dim = 0.68 * seg(sp, 0.13, 0.22) * (1 - seg(sp, 0.36, 0.44));
          if (Math.abs(BANK.dim - BANK.drawn) > 0.004) dirty = true;
          want = Math.round(vp * (NF - 1));
          for (const L of [NEAR, MID, FAR]) if (L.img && L.a < 1) { L.a = REDUCE ? 1 : Math.min(1, L.a + dt / 900); dirty = true; }
          drawWant(vp);
          mx = pointerX / innerWidth - 0.5;
          my = pointerY / innerHeight - 0.5;
          sx += (mx - sx) * 0.06;
          sy += (my - sy) * 0.06;
          const camTransform = `translate3d(${-sx * 18}px,${-sy * 12 + (1 - vp) * innerHeight * 0.06}px,0) scale(${1 + 0.02 * (1 - vp)})`;
          cam.style.transform = camTransform;
          camF.style.transform = camTransform;
          mistEl.style.opacity = 1 - 0.7 * seg(sp, 0.3, 0.7);
          const ho = shown < 0 ? 0 : shown === 0 ? seg(sp, 0.06, 0.105) : 1;
          camF.style.opacity = 1 - ho;
          camF.style.visibility = ho < 1 ? "visible" : "hidden";
          const h = seg(sp, 0.02, 0.1),
            hero = $("#heroCopy");
          hero.style.transform = `translate3d(${-sx * 10}px,${-h * 80 - sy * 6}px,0) scale(${1 + h * 0.12})`;
          hero.style.filter = `blur(${h * 14}px)`;
          hero.style.opacity = 1 - h;
          layers[0].style.visibility = h >= 1 ? "hidden" : "visible";
          $("#hud").style.transform = `translate3d(${sx * 26}px,${sy * 18 - h * 40}px,0)`;
          $("#hud").style.opacity = 1 - seg(sp, 0.02, 0.08);
          $("#caption").style.opacity = 1 - seg(sp, 0.01, 0.05);
          $("#hint").style.opacity = 1 - seg(sp, 0.01, 0.05);
          layers[1].style.visibility = h >= 1 ? "hidden" : "visible";
          const vIn = seg(sp, 0.16, 0.27),
            vOut = seg(sp, 0.34, 0.42),
            vision = $("#vision"),
            words = vision.querySelectorAll("h2 span");
          words.forEach((w, i) => {
            const k = clamp(vIn * 1.6 - i * 0.08);
            w.style.transform = `translate3d(0,${(1 - k) * 30 - vOut * 60}px,0)`;
            w.style.filter = `blur(${(1 - k) * 12 + vOut * 14}px)`;
            w.style.opacity = k * (1 - vOut);
          });
          const vOpacity = clamp(vIn * 2 - 0.6) * (1 - vOut);
          vision.querySelector(".chip").style.opacity = vOpacity;
          vision.querySelector("p").style.opacity = vOpacity;
          vision.querySelector(".chip").style.transform = `translateY(${-vOut * 50}px)`;
          vision.querySelector("p").style.transform = `translateY(${-vOut * 50}px)`;
          layers[2].style.visibility = vOpacity > 0 ? "visible" : "hidden";
          const fg = ease(seg(sp, 0.38, 0.47));
          fog.style.visibility = fg > 0 ? "visible" : "hidden";
          fog.style.opacity = fg;
          fog.style.transform = `translate3d(${(fg - 1) * 18 + sx * -10}vw,${sy * -6}px,0)`;
          const aIn = seg(sp, 0.45, 0.55),
            aOut = seg(sp, 0.63, 0.68),
            acct = $$("#acct span");
          acct.forEach((w, i) => {
            const k = clamp(aIn * 2.2 - (i / acct.length) * 1.2);
            w.style.opacity = (0.15 + 0.85 * k) * (1 - aOut);
            w.style.filter = `blur(${(1 - k) * 6 + aOut * 10}px)`;
          });
          $$(".hotspot").forEach((hot, i) => {
            const k = seg(sp, 0.49 + i * 0.02, 0.53 + i * 0.02);
            hot.style.transform = `translate3d(${-sx * 30}px,${-sy * 20}px,0) scale(${k * (1 - aOut)})`;
            hot.style.visibility = k * (1 - aOut) > 0 ? "visible" : "hidden";
          });
          layers[3].style.visibility = aIn > 0 && aOut < 1 ? "visible" : "hidden";
          const sIn = seg(sp, 0.72, 0.82),
            cred = $("#cred");
          cred.style.opacity = sIn;
          cred.style.transform = `translateY(${(1 - sIn) * 30}px)`;
          cred.style.filter = `blur(${(1 - sIn) * 8}px)`;
          const cIn = ease(seg(sp, 0.74, 0.86)),
            carbon = $("#carbon");
          carbon.style.opacity = cIn;
          carbon.style.transform = `translate3d(${-sx * 14}px,${(1 - cIn) * 60 + sy * -10}px,0) rotateY(${sx * 8}deg) rotateX(${-sy * 8}deg)`;
          $("#carbonNum").textContent = Math.round(86 * seg(sp, 0.76, 0.9));
          const dash = 1 - seg(sp, 0.77, 0.92);
          $("#sparkline").style.strokeDashoffset = 260 * dash;
          $$(".feat").forEach((f, i) => {
            const k = ease(seg(sp, 0.76 + i * 0.025, 0.82 + i * 0.025));
            f.style.opacity = k;
            f.style.transform = `translateX(${(1 - k) * 40}px)`;
          });
          layers[4].style.visibility = sIn > 0 ? "visible" : "hidden";
          $("#progress").style.transform = `scaleX(${sp})`;
          rocks.forEach((r) => {
            const fp = seg(sp, 0.02, 0.2),
              fe = fp * fp,
              x = Number(r.dataset.x),
              y = Number(r.dataset.y),
              d = Number(r.dataset.d);
            r.style.transform = `translate3d(${x * fp * 70 - sx * 24 * d}vw,${y * fp * 60 - sy * 16 * d}vh,0) scale(${1 + fe * 1.6 * d})`;
            r.style.filter = `blur(${fe * 5 * d}px)`;
            r.style.opacity = fp >= 1 ? 0 : 1;
          });
          const solTop = $("#sol").getBoundingClientRect().top;
          if (solTop < innerHeight * 0.6) startStats();
          nav.classList.toggle("solid", solTop < 60);
          requestAnimationFrame(frame);
        }
        let pointerX = innerWidth / 2,
          pointerY = innerHeight / 2;
        if (!REDUCE)
          addEventListener(
            "pointermove",
            (e) => {
              pointerX = e.clientX;
              pointerY = e.clientY;
            },
            { passive: true },
          );
        requestAnimationFrame(frame);
      })();
    </script>
    <script>
      /* reveal-on-scroll + live moss growth simulation (pure code) */
      (() => {
        const io = new IntersectionObserver(
          (es) => es.forEach((e) => e.isIntersecting && (e.target.classList.add("in"), io.unobserve(e.target))),
          { threshold: 0.15 },
        );
        document.querySelectorAll(".rv").forEach((el) => io.observe(el));

        const cv = document.getElementById("grow");
        if (!cv) return;
        /* two renders of the same bed, one bare and one overgrown, blended by a growth front */
        const g = cv.getContext("2d"), W = 400, H = 292, off = document.createElement("canvas"), lay = document.createElement("canvas");
        off.width = W; off.height = H; lay.width = cv.width; lay.height = cv.height;
        const og = off.getContext("2d"), lg = lay.getContext("2d"), img = og.createImageData(W, H), D = img.data;
        let a = 1234, bare = null, mossy = null;
        const rnd = () => {
          a |= 0; a = (a + 0x6d2b79f5) | 0;
          let t = Math.imul(a ^ (a >>> 15), 1 | a);
          t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
        const T = new Float32Array(65536);
        for (let i = 0; i < 65536; i++) T[i] = rnd();
        const at = (x, y) => T[((y & 255) << 8) | (x & 255)];
        const vn = (x, y) => {
          const xi = Math.floor(x), yi = Math.floor(y), xf = x - xi, yf = y - yi, u = xf * xf * (3 - 2 * xf), v = yf * yf * (3 - 2 * yf),
            p = at(xi, yi), q = at(xi + 1, yi), r = at(xi, yi + 1), s = at(xi + 1, yi + 1);
          return p + (q - p) * u + (r - p) * v + (p - q - r + s) * u * v;
        };
        const fbm = (x, y, o) => { let s = 0, am = 0.5, f = 1, nm = 0; for (let k = 0; k < o; k++) { s += vn(x * f + k * 31, y * f + k * 17) * am; nm += am; am *= 0.5; f *= 2.03; } return s / nm; };
        const seeds = [[62, 58], [214, 146], [128, 176], [238, 46], [36, 168]].map(([x, y]) => [(x * W) / 300, (y * H) / 219]), Q = W / 300;
        const F = new Float32Array(W * H);
        let mn = 9, mx = -9;
        for (let y = 0; y < H; y++)
          for (let x = 0; x < W; x++) {
            let d = 9;
            seeds.forEach(([sx, sy], k) => (d = Math.min(d, Math.hypot(x - sx, y - sy) / ((150 + k * 12) * Q))));
            const f = d * 0.8 + fbm(x * 0.027, y * 0.027, 4) * 0.5 + fbm(x * 0.22, y * 0.22, 2) * 0.16;
            F[y * W + x] = f; mn = Math.min(mn, f); mx = Math.max(mx, f);
          }
        for (let i = 0; i < W * H; i++) F[i] = (F[i] - mn) / (mx - mn);
        const sm = (e0, e1, x) => { const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0))); return t * t * (3 - 2 * t); };
        let vis = false, t0 = performance.now(), asked = false;
        new IntersectionObserver((es) => {
          vis = es[0].isIntersecting;
        }).observe(cv);
        // render the two beds shortly before the section is reached
        new IntersectionObserver((es, o) => {
          if (!es[0].isIntersecting || asked) return;
          asked = true; o.disconnect();
          Promise.all([scan("bedBare"), scan("bedMoss")]).then(([b, m]) => { bare = b; mossy = m; t0 = performance.now(); });
        }, { rootMargin: "1800px" }).observe(cv);
        const vDay = document.getElementById("vDay"), vCov = document.getElementById("vCov"), vHum = document.getElementById("vHum"), vMist = document.getElementById("vMist");
        const REDUCE = matchMedia("(prefers-reduced-motion: reduce)").matches;
        let still = false;
        function draw(now) {
          if (!still) requestAnimationFrame(draw);
          if (!vis) { t0 = now; return; }
          if (!bare) return;
          if (REDUCE) still = true;
          const cyc = 12000, p = REDUCE ? 0.6 : ((now - t0) % cyc) / cyc, gr = sm(0, 0.8, p), thr = gr * 1.04, s = cv.width / W;
          let cov = 0;
          for (let i = 0; i < W * H; i++) {
            const e = (thr - F[i]) * 28;
            D[i * 4 + 3] = e <= 0 ? 0 : e >= 1 ? 255 : e * 255;
            if (e > 0.5) cov++;
          }
          og.putImageData(img, 0, 0);
          const cw = cv.width, ch = cv.height;
          lg.globalCompositeOperation = "copy"; lg.imageSmoothingQuality = "high"; lg.drawImage(off, 0, 0, cw, ch);
          lg.globalCompositeOperation = "source-in"; lg.drawImage(mossy, 0, 0, cw, ch);
          g.drawImage(bare, 0, 0, cw, ch);
          g.save(); g.shadowColor = "rgba(18,13,10,.75)"; g.shadowBlur = 7; g.shadowOffsetX = -3; g.shadowOffsetY = 4; g.drawImage(lay, 0, 0); g.restore();
          // AI overlay: scan line + colony detection boxes
          const sy = ((now / 14) % (ch + 80)) - 40;
          const sg = g.createLinearGradient(0, sy - 40, 0, sy);
          sg.addColorStop(0, "rgba(210,198,92,0)"); sg.addColorStop(1, "rgba(210,198,92,.18)");
          g.fillStyle = sg; g.fillRect(0, sy - 40, cw, 40);
          g.fillStyle = "rgba(210,198,92,.9)"; g.fillRect(0, sy, cw, 2);
          g.font = "500 18px 'JetBrains Mono', monospace";
          seeds.forEach(([x, y], k) => {
            const rad = Math.max(0, gr * 1.04 - 0.02 - k * 0.04) * (150 + k * 12) * 0.62 * s;
            if (rad < 14) return;
            const bx = Math.max(4, x * s - rad), by = Math.max(4, y * s - rad), bw = Math.min(cw - 4, x * s + rad) - bx, bh = Math.min(ch - 4, y * s + rad) - by;
            g.strokeStyle = "rgba(210,198,92,.85)"; g.lineWidth = 3; g.setLineDash([12, 7]); g.shadowColor = "#120d0a"; g.shadowBlur = 6; g.strokeRect(bx, by, bw, bh); g.shadowBlur = 0; g.setLineDash([]);
            const label = `COLONY 0${k + 1} · ${Math.min(99, Math.round(60 + gr * 39 - k * 3))}%`, tw = g.measureText(label).width;
            g.fillStyle = "#d2c65c"; g.fillRect(bx, by, tw + 16, 30);
            g.fillStyle = "#1d1714"; g.fillText(label, bx + 8, by + 21);
          });
          vDay.textContent = "Day " + Math.round(gr * 84);
          vCov.textContent = Math.round((cov / (W * H)) * 100) + "%";
          vHum.textContent = 90 + Math.round(3 * Math.sin(now / 1300)) + "%";
          vMist.textContent = 14 - (Math.floor(now / 700) % 15) + " min";
        }
        requestAnimationFrame(draw);
      })();
    </script>
  </body>
</html>
```
