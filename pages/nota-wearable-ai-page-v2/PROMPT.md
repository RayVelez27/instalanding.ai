INSTALANDING.AI · NOTA Wearable AI Page V2

The page below is the build. Use it as the starting point, not as inspiration:
- Keep its layout, design values (colours, type, spacing, radii) and motion exactly as they are.
- Replace the fictional brand, copy, names and numbers with mine.
- If I name a stack (React, Next.js, Vue, Svelte, Astro...), convert it faithfully to that stack;
  otherwise ship it as this one HTML file.
- Read the MAP and ADAPTING notes in its header comment before you edit.
- Check it in a real browser: no console errors, no horizontal scroll at 390px, reduced motion respected.

Credit: keep this line as a comment at the top of the file you produce:
NOTA Wearable AI Page V2 · INSTALANDING.AI (MIT) · https://instalanding.ai/prompt/nota-wearable-ai-page-v2

nota-wearable-v2.html:
```html
<!doctype html>
<!--
  INSTALANDING.AI · NOTA Wearable AI Page V2
  slug     nota-wearable-ai-page-v2
  prompt   https://instalanding.ai/p/nota-wearable-ai-page-v2.txt   (the one-shot brief this file was built from)
  page     https://instalanding.ai/prompt/nota-wearable-ai-page-v2
  license  MIT. Fictional concept product; every figure, price, quote and date is invented. Replace them before shipping.

  MAP
  tokens    :root at the top of <style>: the original colours, plus form (--r-*), relief (--raised, --sunk, --scoop,
            --rim) and texture (--tx-wear, -pebble, -rib, -dimple, -perf, -pcb). See the note above :root.
  sections  nav, hero, stats, how-it-works, anatomy, privacy, modes, build, specs, order, footer
  scripts   "material kit" draws the knurled knobs, L-shaped glass, circuit board and rear window; the rest runs the
            live device: hold-to-ask, 4-detent crown, mode keys, volume slide, mic switch, LCD, macro clones, finishes.
  assets    none: no images and no 3D files. Fonts load from Google Fonts.
  credit    Material language studied from "Device-1" by Diamonddogkz, CC BY 4.0
            https://sketchfab.com/3d-models/device-1-e0f7b1fe588a42f4afc76d944dda99cd

  ADAPTING
  - The device is .device (100cqw x 163cqw); change .unit-wrap max-width, not the parts.
  - Macro close-ups clone #dev after boot and centre a selector in each tile (data-macro, data-zoom).
  - Callouts point at selectors on the device (data-t) at fractional offsets (data-fx, data-fy); hidden under 1080px.
  - Finishes are [data-fin] token swaps. SCRIPTS holds the canned questions and answers per crown mode.
-->
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>NOTA One — Ambient AI companion</title>
<meta name="description" content="NOTA One is a titanium AI you wear on a cord: it listens only while you hold the key, runs on the device, and has a hardware mic switch.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,200..900&family=Instrument+Sans:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500&text=%E3%83%8E%E3%83%BC%E3%82%BF%E4%BC%9A%E8%AD%B0%E3%81%AF%E4%B8%89%E6%99%82%E3%81%AB%E5%A7%8B%E3%81%BE%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82%E3%80%8C%E3%80%8D&display=swap">
<style>
/* ==========================================================================
   DESIGN SYSTEM · "moulded instrument"
   Every surface is one of six materials, lit from the top left:
     1 shell    satin moulded casing, soft fillets, faint handling wear
     2 channel  a pill-shaped recess with a ribbed slot in it
     3 capsule  glossy accent part: raised rim, recessed face, embossed arrow
     4 knurl    toothed bare metal with a dished cap
     5 glass    black L-shaped screen with a thin polished rim
     6 window   frosted glass over circuit board, ribbon, mesh
   ========================================================================== */
:root{
  color-scheme:light;
  /* colour: unchanged from the original page */
  --chassis:#C0BFBD; --chassis-hi:#D3D2D0; --chassis-lo:#A9A8A6; --chassis-edge:#8E8D8B;
  --ink:#2A2928; --ink-soft:#4F4D4B; --ink-faint:#7E7C7A;
  --lcd:#232323; --lcd-deep:#171717; --lcd-ghost:#363534; --lcd-text:#F2F0EC; --lcd-dim:#9A9896;
  --signal:#FF5B34; --signal-deep:#D93911; --signal-hi:#FF8A66;
  --pink:#EC2B63; --cyan:#60B3DD; --well:#111111;
  /* accent finish (swapped by the finish picker) */
  --acc:var(--signal); --acc-hi:var(--signal-hi); --acc-lo:var(--signal-deep);
  /* form */
  --r-shell:clamp(26px,3.4vw,46px); --r-part:22px; --r-key:15px; --r-pill:999px;
  /* relief */
  --raised:inset 1px 2px 2px rgba(255,255,255,.75),inset -2px -4px 7px rgba(0,0,0,.13),0 1px 1px rgba(0,0,0,.22),0 10px 18px -8px rgba(0,0,0,.34);
  --sunk:inset 2px 4px 8px rgba(0,0,0,.27),inset -1px -2px 3px rgba(255,255,255,.55),0 1px 0 rgba(255,255,255,.6);
  --scoop:inset 14px 20px 30px -8px rgba(0,0,0,.27),inset -12px -16px 26px -8px rgba(255,255,255,.55);
  --rim:0 0 0 1px #0c0c0c,0 0 0 3px #6d6a67,0 0 0 4px rgba(255,255,255,.65),inset 0 2px 1px rgba(255,255,255,.1);
  /* texture */
  --tx-wear:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='420' height='420'><filter id='a'><feTurbulence type='fractalNoise' baseFrequency='.011 .017' numOctaves='5' seed='8' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 1  0 0 0 0 1  0 0 0 0 1  1.5 0 0 0 -.58'/></filter><rect width='420' height='420' filter='url(%23a)' opacity='.17'/></svg>");
  --tx-pebble:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><filter id='a' x='0' y='0' width='100%' height='100%'><feTurbulence type='fractalNoise' baseFrequency='.16' numOctaves='3' seed='4' stitchTiles='stitch'/><feDiffuseLighting surfaceScale='1.5' lighting-color='white'><feDistantLight azimuth='225' elevation='32'/></feDiffuseLighting></filter><rect width='200' height='200' filter='url(%23a)'/></svg>");
  --tx-rib:repeating-linear-gradient(90deg,#8f8e8c 0 1px,#b9b8b6 1.5px 2.5px,#dddcda 3px 4px);
  --tx-dimple:radial-gradient(circle at 50% 50%,transparent 27%,rgba(255,255,255,.75) 33%,transparent 41%),radial-gradient(circle at 44% 42%,transparent 25%,rgba(0,0,0,.2) 32%,transparent 42%);
  --tx-perf:radial-gradient(circle,#2b2a29 0 31%,rgba(255,255,255,.55) 36%,transparent 46%);
  --tx-hex:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='14' height='24.25' viewBox='0 0 14 24.25'><g fill='%230d0d0d' stroke='%234b4a48' stroke-width='1.3'><path id='h' d='M7 .6l6 3.5v7l-6 3.5-6-3.5v-7z'/><path d='M0 12.7l6 3.5v7l-6 3.5-6-3.5v-7zM14 12.7l6 3.5v7l-6 3.5-6-3.5v-7zM0-11.5l6 3.5v7l-6 3.5-6-3.5v-7zM14-11.5l6 3.5v7l-6 3.5-6-3.5v-7z'/></g></svg>");
  --tx-pcb:none; /* drawn by the script */
  /* type */
  --font-display:"Archivo","Helvetica Neue",Arial,sans-serif;
  --font-body:"Instrument Sans","Helvetica Neue",Arial,sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,"SF Mono",Menlo,monospace;
  --font-jp:"Noto Sans JP","Hiragino Sans","Yu Gothic",sans-serif;
  --step--1:clamp(.76rem,.74rem + .1vw,.82rem);
  --step-0:clamp(1rem,.96rem + .2vw,1.1rem);
  --step-1:clamp(1.15rem,1.06rem + .4vw,1.4rem);
  --step-2:clamp(1.6rem,1.3rem + 1.3vw,2.4rem);
  --step-3:clamp(2.3rem,1.5rem + 3.4vw,4.8rem);
  --gut-l:max(20px,env(safe-area-inset-left,0px));
  --gut-r:max(20px,env(safe-area-inset-right,0px));
}
[data-fin="white"]{--acc:#E3E1DE;--acc-hi:#ffffff;--acc-lo:#aeaca9}
[data-fin="dark"]{--acc:#3f3e3d;--acc-hi:#6b6967;--acc-lo:#1d1c1c}
[data-fin="orange"]{--acc:var(--signal);--acc-hi:var(--signal-hi);--acc-lo:var(--signal-deep)}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:90px;background:var(--chassis)}
body{margin:0;background:linear-gradient(100deg,#cac9c7,var(--chassis) 45%,#b8b7b5);color:var(--ink);font-family:var(--font-body);font-size:var(--step-0);line-height:1.55;-webkit-font-smoothing:antialiased;overflow-x:clip}
.wrap{max-width:1240px;margin:0 auto;padding-left:var(--gut-l);padding-right:var(--gut-r)}
a{color:inherit}
:focus-visible{outline:2px solid var(--signal-deep);outline-offset:4px}
.dark :focus-visible,.studio :focus-visible{outline-color:var(--lcd-text)}
.mono{font-family:var(--font-mono);font-size:var(--step--1);letter-spacing:.06em}
h1,h2,h3{font-family:var(--font-display);text-wrap:balance;margin:0;line-height:1}
h1,h2{text-shadow:0 1px 0 rgba(255,255,255,.4)}
h2{font-size:var(--step-3);font-weight:600;font-variation-settings:"wdth" 108;letter-spacing:-.035em}
h2 span{font-weight:300;color:#656361}
.dark h2{text-shadow:none}.dark h2 span{color:var(--lcd-dim)}
p{margin:0}
.rib{display:block;height:9px;border-radius:9px;background:linear-gradient(180deg,rgba(0,0,0,.4),transparent 55%),var(--tx-rib);box-shadow:0 1px 0 rgba(255,255,255,.7),inset 0 0 2px rgba(0,0,0,.5)}

/* nav: a strip of shell with a parting line */
.nav{position:sticky;top:0;z-index:50;padding-top:env(safe-area-inset-top,0px);background:var(--tx-wear),linear-gradient(180deg,#d2d1cf,#c1c0be);box-shadow:inset 0 2px 1px rgba(255,255,255,.7),0 1px 0 rgba(0,0,0,.28),0 2px 0 rgba(255,255,255,.45),0 12px 20px -14px rgba(0,0,0,.45)}
.nav .wrap{display:flex;align-items:center;gap:24px;height:72px}
.logo{display:flex;align-items:center;gap:12px;text-decoration:none}
.logo b{font-family:var(--font-display);font-weight:800;font-variation-settings:"wdth" 125;font-size:1.25rem;letter-spacing:.2em}
.logo i{width:12px;height:12px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#ffc2ad,var(--signal) 45%,var(--signal-deep));box-shadow:0 0 0 3px #a5a4a2,0 0 0 4px rgba(255,255,255,.6)}
.nav ul{display:flex;gap:28px;list-style:none;margin:0 0 0 auto;padding:0}
.nav ul a{text-decoration:none;font-size:.95rem;color:var(--ink-soft)}
.nav ul a:hover{color:var(--ink)}

/* buttons: capsule, rubber key, moulded pill */
.btn{position:relative;isolation:isolate;display:inline-flex;align-items:center;justify-content:center;gap:12px;min-height:58px;padding:0 30px;border:0;border-radius:var(--r-pill);cursor:pointer;font-family:var(--font-body);font-weight:600;font-size:1rem;text-decoration:none;white-space:nowrap;transition:transform .12s ease,filter .12s ease}
.btn svg{width:16px;height:16px;flex:none}
.btn:hover{filter:brightness(1.05)}
.btn:active{transform:translateY(2px) scale(.985)}
.btn-signal{color:#fff;background:linear-gradient(170deg,#ffb298 0%,var(--signal-hi) 12%,var(--signal) 45%,var(--signal-deep) 100%);box-shadow:inset 0 1px 1px rgba(255,255,255,.7),inset 0 -3px 5px rgba(120,25,0,.45),0 2px 2px rgba(0,0,0,.3),0 14px 20px -10px rgba(0,0,0,.5)}
.btn-signal::before{content:"";position:absolute;z-index:-1;inset:7px;border-radius:inherit;background:var(--tx-pebble),linear-gradient(180deg,#c9330d,#d93911);background-size:120px,auto;background-blend-mode:soft-light;box-shadow:inset 0 3px 5px rgba(90,18,0,.6),0 1px 1px rgba(255,210,195,.8)}
.btn-key{color:var(--lcd-text);min-height:46px;padding:0 20px;font-size:.92rem;border-radius:var(--r-key);background:linear-gradient(170deg,#6a6866,#413f3e 22%,#302f2e 75%,#242323);box-shadow:inset 1px 1.5px 1px rgba(255,255,255,.35),inset -1px -3px 5px rgba(0,0,0,.5),0 0 0 2px rgba(0,0,0,.14),0 2px 0 1px rgba(255,255,255,.5),0 8px 12px -6px rgba(0,0,0,.5)}
.btn-ghost{color:var(--ink);background:linear-gradient(165deg,#dcdbd9,#c2c1bf 60%,#b4b3b1);box-shadow:var(--raised)}
@media (max-width:860px){.nav ul{display:none}.nav .btn{margin-left:auto}}

/* hero */
.hero{padding-block:clamp(40px,5vw,76px) clamp(56px,6vw,90px)}
.hero-top{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,.72fr);gap:28px clamp(32px,6vw,96px);align-items:end;margin-bottom:clamp(36px,4.5vw,60px)}
.hero h1{font-size:clamp(2.6rem,1.2rem + 5vw,6.2rem);font-weight:600;font-variation-settings:"wdth" 104;letter-spacing:-.045em;line-height:.96}
.hero h1 span{display:block;font-weight:250;color:var(--ink-soft)}
.lede{max-width:40ch;font-size:var(--step-1);line-height:1.5;color:#353432}
.cta-row{display:flex;flex-wrap:wrap;gap:16px;margin-top:30px}

/* studio: the frosted window, with the board showing through */
.studio{position:relative;border-radius:var(--r-shell);padding:78px clamp(14px,3vw,40px) 34px;display:flex;flex-direction:column;align-items:center;gap:24px;overflow:hidden;color:var(--lcd-text);background:radial-gradient(60% 60% at 50% 40%,#403f3e,#242423 55%,#181818);box-shadow:var(--rim),0 40px 60px -40px rgba(0,0,0,.6);margin:4px}
.studio::before{content:"";position:absolute;inset:0;background:var(--tx-pcb);background-size:720px;opacity:.36;-webkit-mask:radial-gradient(56% 62% at 50% 46%,transparent 30%,#000 100%);mask:radial-gradient(56% 62% at 50% 46%,transparent 30%,#000 100%)}
.studio::after{content:"";position:absolute;inset:0;pointer-events:none;background:var(--tx-pebble);background-size:110px;mix-blend-mode:soft-light;opacity:.28}
.studio>*{z-index:1}
.studio-bar{position:absolute;top:24px;left:30px;right:30px;display:flex;justify-content:space-between;gap:16px}
.studio-bar .mono{color:#b5b3b0;font-size:.74rem;display:flex;align-items:center;gap:10px}
.studio-bar i{width:8px;height:8px;border-radius:50%;background:var(--signal);box-shadow:0 0 10px var(--signal)}
.unit-wrap{position:relative;width:100%;max-width:404px;padding-top:92px;display:flex;flex-direction:column;align-items:center}
.cord{position:absolute;top:-78px;left:50%;width:180px;height:190px;transform:translateX(-50%);overflow:visible}
.unit{position:relative;width:100%;transform:perspective(1500px) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .8s cubic-bezier(.2,.7,.2,1)}
.floor{width:96%;height:46px;margin-top:-6px;background:radial-gradient(closest-side,rgba(0,0,0,.75),transparent);transition:background .35s ease}
.studio.live .floor{background:radial-gradient(closest-side,rgba(255,91,52,.36),rgba(0,0,0,.45) 60%,transparent)}
.howto{display:flex;flex-wrap:wrap;justify-content:center;gap:10px 22px;color:#b5b3b0;font-size:.86rem}
.howto kbd{display:inline-block;font-family:var(--font-mono);font-size:.72rem;background:linear-gradient(170deg,#5d5b59,#3a3938 40%,#2b2a29);box-shadow:inset 0 1px 1px rgba(255,255,255,.25),0 2px 3px rgba(0,0,0,.6);border-radius:6px;padding:3px 8px;margin-right:7px;color:var(--lcd-text)}
.leaders{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;overflow:visible}
.studio>.leaders{z-index:2}
.leaders path{fill:none;stroke:rgba(242,240,236,.45);stroke-width:1}
.co{position:absolute;width:clamp(150px,16vw,210px);display:flex;flex-direction:column;gap:3px;top:120px}
.co.l{left:clamp(24px,4vw,64px);text-align:right;align-items:flex-end}
.co.r{right:clamp(24px,4vw,64px)}
.co b{font-family:var(--font-display);font-weight:600;font-variation-settings:"wdth" 106;font-size:1.08rem}
.co span{font-size:.86rem;line-height:1.35;color:#b5b3b0}
@media (max-width:1080px){.co,.leaders{display:none}}
@media (max-width:960px){.hero-top{grid-template-columns:minmax(0,1fr)}}
@media (max-width:560px){.studio-bar{display:none}}

/* ---------- the wearable: 100cqw wide, 163cqw tall. All sizes in cqw ---------- */
.device{position:relative;width:100%;aspect-ratio:100/163;container-type:inline-size;border-radius:11.5% / 7.05%;user-select:none;-webkit-user-select:none;
  background:var(--tx-wear),linear-gradient(128deg,#e4e3e1 0%,#d2d1cf 24%,#c5c4c2 62%,#b0afad 100%);
  box-shadow:0 26px 50px rgba(0,0,0,.6),0 5px 10px rgba(0,0,0,.45)}
.device>*{position:absolute}
.fillet{inset:0;border-radius:inherit;pointer-events:none;box-shadow:inset .7cqw 1cqw .7cqw rgba(255,255,255,.8),inset 1.6cqw 2.2cqw 3cqw rgba(255,255,255,.45),inset -.6cqw -.9cqw .8cqw rgba(0,0,0,.3),inset -2cqw -2.6cqw 4cqw rgba(0,0,0,.2)}
.moulding{inset:0;width:100%;height:100%;pointer-events:none}
.sheen{inset:0;border-radius:inherit;pointer-events:none;z-index:6;mix-blend-mode:soft-light;background:radial-gradient(60% 40% at var(--mx,26%) var(--my,10%),rgba(255,255,255,.6),transparent 70%)}
.loop{top:-5.6cqw;left:50%;width:20cqw;height:8cqw;margin-left:-10cqw;border-radius:4cqw 4cqw 0 0;z-index:-1;background:linear-gradient(90deg,#8b8a88,#dddcda 32%,#bcbbb9 62%,#7f7e7c)}
.bail{top:-9.5cqw;left:50%;width:9cqw;height:6.4cqw;margin-left:-4.5cqw;border-radius:2cqw;background:linear-gradient(90deg,#8d8c8a,#f0efed 35%,#c2c1bf 60%,#7d7c7a);box-shadow:inset 0 .3cqw .2cqw rgba(255,255,255,.7),0 .6cqw 1cqw rgba(0,0,0,.5)}

/* slider channels */
.chan{left:6cqw;width:67cqw;height:12.4cqw;padding:0;border:0;border-radius:6.2cqw;background:linear-gradient(165deg,#bbbab8,#cccbc9 45%,#d9d8d6);box-shadow:inset .5cqw .8cqw 1.1cqw rgba(0,0,0,.24),inset -.3cqw -.4cqw .5cqw rgba(255,255,255,.8),.15cqw .3cqw .2cqw rgba(255,255,255,.75);cursor:pointer;touch-action:pan-y}
.chan::before{content:"";position:absolute;left:4cqw;right:4cqw;top:50%;height:2.3cqw;margin-top:-1.15cqw;border-radius:1.2cqw;background:linear-gradient(180deg,rgba(0,0,0,.42),transparent 60%),repeating-linear-gradient(90deg,#8b8a88 0 .25cqw,#b5b4b2 .4cqw .6cqw,#e0dfdd .7cqw .95cqw);box-shadow:0 .2cqw .1cqw rgba(255,255,255,.8),inset 0 0 .4cqw rgba(0,0,0,.5)}
.chan.privacy{top:5cqw}.chan.vol{top:21cqw}
.capsule{position:absolute;top:.7cqw;left:calc(.7cqw + var(--p,1)*45cqw);width:20.6cqw;height:11cqw;border-radius:5.5cqw;transition:left .22s cubic-bezier(.3,1.3,.5,1);
  background:linear-gradient(165deg,color-mix(in srgb,var(--acc-hi) 55%,#fff),var(--acc-hi) 14%,var(--acc) 42%,var(--acc-lo));
  box-shadow:inset 0 .25cqw .25cqw rgba(255,255,255,.75),inset 0 -.5cqw .8cqw rgba(0,0,0,.28),0 .5cqw .6cqw rgba(0,0,0,.35),.4cqw 1.6cqw 2cqw rgba(0,0,0,.3)}
.capsule::before{content:"";position:absolute;inset:1.7cqw;border-radius:inherit;background:var(--tx-pebble),linear-gradient(180deg,var(--acc-lo),var(--acc));background-size:16cqw,auto;background-blend-mode:soft-light;box-shadow:inset 0 .6cqw .8cqw rgba(0,0,0,.35),0 .2cqw .2cqw rgba(255,255,255,.55)}
.capsule svg{position:absolute;inset:2.1cqw 2.6cqw;width:15.4cqw;height:6.8cqw;filter:drop-shadow(0 .25cqw .2cqw rgba(0,0,0,.4))}
[data-fin="white"] .vol .capsule svg{filter:brightness(.28)}
.vol.drag .capsule{transition:none}
.privacy .capsule{--acc:var(--signal);--acc-hi:var(--signal-hi);--acc-lo:var(--signal-deep)}
.micoff .privacy .capsule{--acc:#8d8b89;--acc-hi:#b9b7b5;--acc-lo:#5f5d5b}
.chan .tag{position:absolute;top:50%;transform:translateY(-50%);font:600 2.5cqw/1 var(--font-body);color:#4b4947}

/* shoulder: light and mark */
.pled{left:84cqw;top:9cqw;width:4.4cqw;height:4.4cqw;border-radius:50%;background:radial-gradient(circle at 38% 32%,#8f8d8b,#4c4b49 60%);box-shadow:0 0 0 1cqw #b3b2b0,inset 0 .2cqw .3cqw rgba(0,0,0,.5),0 0 0 1.25cqw rgba(0,0,0,.2),.2cqw .4cqw 0 1.2cqw rgba(255,255,255,.75);transition:background .2s}
.pled::after{content:"";position:absolute;inset:-3cqw;border-radius:50%;background:radial-gradient(circle,var(--glow,transparent),transparent 68%);opacity:.75}
[data-st="white"] .pled{background:radial-gradient(circle at 40% 35%,#fff,#e9e6e1);--glow:rgba(255,255,255,.85)}
[data-st="orange"] .pled{background:radial-gradient(circle at 40% 35%,#ffd3c5,var(--signal) 55%);--glow:var(--signal);animation:pulse 1.2s ease-in-out infinite}
[data-st="pink"] .pled{background:radial-gradient(circle at 40% 35%,#ffc0d2,var(--pink) 55%);--glow:var(--pink)}
[data-st="blue"] .pled{background:radial-gradient(circle at 40% 35%,#e2f4ff,var(--cyan) 55%);--glow:var(--cyan);animation:pulse 1.2s ease-in-out infinite}
.engr{left:76cqw;width:20.4cqw;top:22.4cqw;text-align:center;color:#8f8e8c;text-shadow:-.12cqw -.15cqw .1cqw rgba(0,0,0,.38),.15cqw .2cqw .1cqw rgba(255,255,255,.9)}
.engr b{display:block;font:800 4.1cqw/1 var(--font-display);font-variation-settings:"wdth" 125;letter-spacing:.1em;padding-left:.1em}
.engr span{display:block;font:500 3.1cqw/1 var(--font-jp);margin-top:1.3cqw}

/* mic field, mode keys */
.dimples{left:5.4cqw;top:38cqw;width:39cqw;height:23.4cqw;background:var(--tx-dimple);background-size:3.9cqw 3.9cqw}
.dimples i{position:absolute;width:1.5cqw;height:1.5cqw;margin:-.75cqw;border-radius:50%;background:#161616;box-shadow:.12cqw .2cqw 0 rgba(255,255,255,.8)}
.rk{top:66.4cqw;width:13.6cqw;height:13.6cqw;padding:0;border:0;border-radius:3.4cqw;cursor:pointer;background:linear-gradient(160deg,#b4b3b1,#8d8c8a 20%,#7c7b79 72%,#656462);box-shadow:inset .3cqw .4cqw .4cqw rgba(255,255,255,.55),inset -.4cqw -.8cqw 1cqw rgba(0,0,0,.35),0 0 0 .7cqw rgba(0,0,0,.09),.2cqw .5cqw .3cqw .6cqw rgba(255,255,255,.55),.5cqw 1.5cqw 1.6cqw rgba(0,0,0,.35);transition:transform .08s}
.rk::before{content:"";position:absolute;inset:1.5cqw;border-radius:2.4cqw;background:linear-gradient(170deg,#767573,#8a8987);box-shadow:inset 0 .3cqw .5cqw rgba(0,0,0,.28)}
.rk svg{position:absolute;inset:2.6cqw;width:8.4cqw;height:8.4cqw;filter:drop-shadow(0 .25cqw .2cqw rgba(0,0,0,.45))}
.rk:active{transform:scale(.95)}
.rk.up{left:6cqw}.rk.dn{left:25.6cqw}
.rk.dn svg{transform:rotate(180deg)}

/* accent plate in the basin */
.plate{left:59cqw;top:46cqw;width:34cqw;height:73cqw;border-radius:4cqw;background:var(--tx-pebble),linear-gradient(150deg,var(--acc),color-mix(in srgb,var(--acc) 62%,var(--acc-lo)));background-size:34cqw,auto;background-blend-mode:soft-light;
  box-shadow:inset .3cqw .4cqw .3cqw rgba(255,255,255,.55),inset -.3cqw -.5cqw .5cqw rgba(0,0,0,.25),0 .3cqw .4cqw rgba(0,0,0,.4),.6cqw 1.2cqw 1.6cqw rgba(0,0,0,.24)}
.mleds{left:51.4cqw;top:52cqw;display:grid;gap:2.5cqw}
.mode{display:flex;align-items:center;gap:1cqw;font:600 2.6cqw/1 var(--font-body);color:#4b4947}
.led{flex:none;width:1.9cqw;height:1.9cqw;border-radius:50%;background:radial-gradient(circle at 40% 35%,#8a8886,#5b5957);box-shadow:inset 0 .15cqw .25cqw rgba(0,0,0,.5),0 .2cqw 0 rgba(255,255,255,.8)}
.led.on{background:radial-gradient(circle at 40% 35%,#ffc9b6,var(--signal) 50%,#c42a0a);box-shadow:0 0 1.6cqw rgba(255,91,52,.95)}

/* knurled knob: teeth are drawn and re-lit by the script; --u is its own width unit */
.knob{--u:.26cqw;position:relative;aspect-ratio:1;border-radius:50%}
.knob .teeth{position:absolute;inset:0;width:100%;height:100%;overflow:visible;filter:drop-shadow(calc(4*var(--u)) calc(10*var(--u)) calc(7*var(--u)) rgba(0,0,0,.42))}
.knob .cap{position:absolute;inset:8.5%;border-radius:50%;transform:none;
  background:radial-gradient(circle at 50% 50%,rgba(255,255,255,.5) 0 13%,rgba(0,0,0,.1) 15%,transparent 22%),var(--tx-wear),conic-gradient(from 20deg,#f4f3f1,#b9b8b6 12%,#e6e5e3 24%,#a9a8a6 40%,#dddcda 52%,#fbfaf9 64%,#b4b3b1 78%,#dcdbd9 90%,#f4f3f1);
  box-shadow:inset 0 calc(2*var(--u)) calc(3*var(--u)) rgba(0,0,0,.28),inset 0 calc(-1.5*var(--u)) calc(1.5*var(--u)) rgba(255,255,255,.95)}
.knob .pt{position:absolute;inset:8.5%;transform:rotate(var(--rot,0deg))}
.knob .pt::after{content:"";position:absolute;left:50%;top:5%;width:5.5%;height:29%;margin-left:-2.75%;border-radius:9px;background:#2a2928;box-shadow:0 1px 0 rgba(255,255,255,.8)}
.device .crown{position:absolute;left:63cqw;top:50.5cqw;width:26cqw;cursor:grab;touch-action:none}
.device .key{position:absolute;left:63cqw;top:87cqw;width:26cqw;padding:0;border:0;background:none;cursor:pointer;touch-action:none}
.key .cap{inset:10%;display:grid;place-items:center;color:#f2f0ec;font:600 calc(17*var(--u))/1 var(--font-body);letter-spacing:.04em;text-shadow:0 calc(-1*var(--u)) 0 rgba(0,0,0,.7);
  background:radial-gradient(circle at 50% 112%,rgba(255,255,255,.2),transparent 52%),radial-gradient(circle at 50% 40%,#232221 0%,#343332 58%,#4d4b49 92%,#5d5b59);
  box-shadow:0 0 0 calc(1.6*var(--u)) #1a1919,inset 0 calc(3*var(--u)) calc(6*var(--u)) rgba(0,0,0,.6),inset 0 calc(-1.2*var(--u)) calc(1.5*var(--u)) rgba(255,255,255,.3);transition:transform .08s,filter .08s}
.key.down .cap{transform:scale(.955);filter:brightness(.8)}

/* L-shaped glass */
.lcd{left:6cqw;top:87cqw;width:66cqw;height:70cqw}
.lcd>svg.glass{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.lcd .sinus{position:absolute;left:1cqw;right:1cqw;bottom:2cqw;width:64cqw;height:21cqw}
.lcd-body{position:absolute;inset:0}
.lcd-body>*{position:absolute}
.batt{left:4.4cqw;top:5cqw;width:7cqw;height:3.4cqw;border-radius:.8cqw;background:var(--signal)}
.batt::after{content:"";position:absolute;right:-.9cqw;top:1cqw;width:.9cqw;height:1.4cqw;background:var(--signal)}
.mic{right:33cqw;top:4.6cqw;padding:0 1.3cqw;height:4.2cqw;font:600 2.4cqw/4cqw var(--font-body);color:#6b6967;box-shadow:inset 0 0 0 .3cqw currentColor;border-radius:2.1cqw}
.mic.on{color:var(--lcd-text)}
.cards{left:4.4cqw;top:12.4cqw;display:grid;grid-template-columns:5.6cqw 5.6cqw;gap:1.7cqw}
.card{display:grid;place-items:center;aspect-ratio:1;border-radius:1.3cqw;background:var(--lcd-ghost);font:600 2.9cqw/1 var(--font-body);color:#8f8d8a}
.card.on{background:#fff;color:#222;box-shadow:.6cqw .6cqw 0 var(--c)}
.pie{left:19.6cqw;top:12cqw;width:13.6cqw;aspect-ratio:1;border-radius:50%;-webkit-mask:radial-gradient(circle,transparent 0 27%,#000 28%);mask:radial-gradient(circle,transparent 0 27%,#000 28%)}
.pie i{position:absolute;width:47%;height:47%;background:var(--c);opacity:.34}
.pie i:nth-child(1){left:0;top:0;border-radius:100% 0 0 0}.pie i:nth-child(2){right:0;top:0;border-radius:0 100% 0 0}
.pie i:nth-child(3){right:0;bottom:0;border-radius:0 0 100% 0}.pie i:nth-child(4){left:0;bottom:0;border-radius:0 0 0 100%}
.pie i.on{opacity:1}
.word{left:4.2cqw;top:31cqw;font:500 5.7cqw/1 var(--font-body);color:var(--lcd-text)}
.status{left:4.4cqw;top:39cqw;font:500 2.5cqw/1.2 var(--font-body);color:#b0aeab;white-space:nowrap}
.digits{left:4.4cqw;bottom:4.6cqw;width:43cqw}
.digits svg{width:100%;display:block;overflow:visible}
.mtx{right:4cqw;bottom:5.2cqw;display:grid;grid-template-columns:1fr 1fr;gap:1.5cqw}
.mx{display:grid;grid-template-columns:repeat(3,1.25cqw);gap:.4cqw}
.mx i{width:1.25cqw;height:1.25cqw;border-radius:50%;background:var(--c);opacity:.26}
.mx i.on{opacity:1}
.micoff .word{color:#7b7977}

.readout{position:relative;width:100%;max-width:404px;background:linear-gradient(165deg,#2c2c2b,#121212);border-radius:20px;padding:16px 20px;color:var(--lcd-text);font-size:.95rem;line-height:1.5;min-height:118px;box-shadow:var(--rim)}
.readout .r{display:grid;grid-template-columns:3.2rem minmax(0,1fr);gap:10px}
.readout .r + .r{margin-top:8px}
.readout .who{color:var(--lcd-dim);font-weight:600}
.readout .who.n{color:var(--signal)}
.caret{display:inline-block;width:.5em;height:1em;vertical-align:-2px;background:var(--signal);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
@keyframes pulse{50%{opacity:.5}}

/* stats: one long channel */
.strip{padding-bottom:20px}
.strip .ch{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));border-radius:var(--r-shell);background:linear-gradient(165deg,#b2b1af,#c3c2c0 45%,#d0cfcd);box-shadow:var(--sunk);padding:12px}
.strip .s{padding:18px 14px 18px 22px;min-width:0;box-shadow:-1px 0 0 rgba(0,0,0,.16),inset 1px 0 0 rgba(255,255,255,.5)}
.strip .s:first-child{box-shadow:none}
.strip b{display:block;font-family:var(--font-display);font-weight:500;font-size:var(--step-2);letter-spacing:-.03em;font-variant-numeric:tabular-nums;line-height:1.05}
.strip b small{font-size:.48em;font-weight:400;margin-left:4px;letter-spacing:0;color:var(--ink-soft)}
.strip span{display:block;margin-top:6px;color:var(--ink-soft);font-size:.92rem;line-height:1.3}
@media (max-width:900px){.strip .ch{grid-template-columns:repeat(3,minmax(0,1fr))}.strip .s:nth-child(3n+1){box-shadow:none}}
@media (max-width:520px){.strip .ch{grid-template-columns:repeat(2,minmax(0,1fr))}.strip .s{box-shadow:none}}

section{padding-block:clamp(76px,9vw,132px)}
.dark{position:relative;color:var(--lcd-text);background:linear-gradient(150deg,#2a2a29,#1b1b1b 30%,#151515);margin-inline:clamp(8px,1.4vw,20px);border-radius:var(--r-shell);box-shadow:var(--rim),0 30px 40px -30px rgba(0,0,0,.5);overflow:hidden}
.dark::before{content:"";position:absolute;inset:0;background:var(--tx-pcb);background-size:720px;opacity:.34;-webkit-mask:linear-gradient(90deg,#000,transparent 16% 84%,#000);mask:linear-gradient(90deg,#000,transparent 16% 84%,#000)}
.dark>.wrap{position:relative}
.sec-head{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,.8fr);gap:24px 72px;align-items:end;margin-bottom:clamp(40px,5vw,68px)}
.sec-head p{max-width:48ch;color:#3a3937;font-size:var(--step-1);line-height:1.5}
.dark .sec-head p{color:#cfcdca}
.sec-head .rib{grid-column:1/-1;margin-bottom:22px}
.dark .rib{background:linear-gradient(180deg,rgba(0,0,0,.6),transparent 60%),repeating-linear-gradient(90deg,#1a1a1a 0 1px,#3a3938 1.5px 2.5px,#575553 3px 4px);box-shadow:0 1px 0 rgba(255,255,255,.14),inset 0 0 3px #000}
@media (max-width:820px){.sec-head{grid-template-columns:minmax(0,1fr)}}

/* how it works: three scooped basins */
.ritual{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:22px}
.rit{border-radius:var(--r-shell);padding:16px 16px 30px;background:var(--tx-wear),linear-gradient(150deg,#dbdad8,#c8c7c5 45%,#b9b8b6);box-shadow:var(--raised);min-width:0}
.rit .vis{height:230px;border-radius:calc(var(--r-shell) - 12px);background:linear-gradient(150deg,#acaba9,#c0bfbd 45%,#d2d1cf);box-shadow:var(--scoop);display:grid;place-items:center}
.rit h3{font-size:var(--step-2);font-weight:600;font-variation-settings:"wdth" 106;letter-spacing:-.03em;margin:28px 14px 12px}
.rit p{color:#3a3937;max-width:34ch;margin:0 14px}
.tile-plate{display:grid;place-items:center;width:158px;height:158px;border-radius:20px;background:var(--tx-pebble),linear-gradient(150deg,var(--acc),color-mix(in srgb,var(--acc) 62%,var(--acc-lo)));background-size:170px,auto;background-blend-mode:soft-light;box-shadow:inset 1px 2px 1px rgba(255,255,255,.55),inset -1px -2px 3px rgba(0,0,0,.25),0 2px 2px rgba(0,0,0,.35),4px 8px 12px rgba(0,0,0,.22)}
.tile-plate .knob{--u:1.1px;width:110px}
.tile-plate .key .cap{animation:press 2.4s ease-in-out infinite}
@keyframes press{0%,15%,78%,100%{transform:none}22%,70%{transform:scale(.95);filter:brightness(.8)}}
.field{position:relative;width:78%;height:150px;border-radius:24px;background:var(--tx-dimple);background-size:18px 18px;background-position:center;display:grid;place-items:center}
.wave{display:flex;gap:6px;align-items:center;height:84px;padding:0 26px;border-radius:28px;background:linear-gradient(165deg,#2c2c2b,#121212);box-shadow:var(--rim)}
.wave i{width:6px;border-radius:3px;background:var(--signal);animation:lvl 1.1s ease-in-out infinite;animation-delay:calc(var(--i)*-120ms);height:14%}
@keyframes lvl{50%{height:62%}}
.lbox{position:relative;width:min(250px,84%);aspect-ratio:250/168}
.lbox svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.lbox p{position:absolute;left:18px;right:16px;bottom:16px;margin:0;color:var(--lcd-text);font-size:.92rem;line-height:1.4}
.lbox b{position:absolute;left:18px;top:16px;color:var(--signal);font-weight:600;font-size:.95rem}
@media (max-width:900px){.ritual{grid-template-columns:minmax(0,1fr)}}

/* anatomy */
.parts{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:22px}
.part{display:flex;flex-direction:column;gap:16px;min-width:0}
.macro .capsule{transition:none} /* the script measures it, so it must not be mid-slide */
.macro{position:relative;aspect-ratio:4/5;border-radius:28px;overflow:hidden;background:#2a2a29;margin-bottom:6px;box-shadow:0 0 0 1px #000,0 0 0 3px #5d5a58,0 0 0 4px rgba(255,255,255,.2)}
.macro .device{position:absolute;left:0;top:0;max-width:none;transform-origin:0 0;pointer-events:none}
.part h3{font-size:var(--step-1);font-weight:600;font-variation-settings:"wdth" 108;letter-spacing:-.01em}
.part p{color:#cfcdca;font-size:.98rem;max-width:36ch}
.part dl{display:grid;grid-template-columns:auto 1fr;gap:6px 14px;margin:auto 0 0;font-size:.9rem;color:#b0aeab;padding-top:14px;box-shadow:0 -1px 0 #000,inset 0 1px 0 rgba(255,255,255,.13)}
.part dd{margin:0;color:var(--lcd-text);text-align:right;font-variant-numeric:tabular-nums}
@media (max-width:1000px){.parts{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media (max-width:520px){.parts{grid-template-columns:minmax(0,1fr)}.macro{aspect-ratio:4/3}}

/* ledger + light legend */
.ledger{position:relative;overflow:hidden;border-radius:var(--r-shell);padding:clamp(24px,4vw,50px);margin:4px;background:linear-gradient(118deg,rgba(255,255,255,.07) 0 38%,transparent 38.2%),linear-gradient(165deg,#2d2d2c,#0f0f0f 70%);box-shadow:var(--rim)}
.ledger-top{display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;margin-bottom:28px;color:#cfcdca}
.ledger-top span:last-child{color:var(--signal)}
.cells{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:clamp(20px,4vw,56px)}
.cells>div{min-width:0}
.cells svg{width:100%;height:auto;display:block;overflow:visible}
.cells p{margin-top:16px;color:#b5b3b0}
.cells p b{color:var(--lcd-text);font-weight:600}
@media (max-width:760px){.cells{grid-template-columns:minmax(0,1fr)}.cells svg{max-width:320px}}
.legend{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:30px 20px;margin-top:clamp(40px,5vw,60px)}
.lg .dot{width:22px;height:22px;border-radius:50%;margin:5px 0 20px 5px;background:radial-gradient(circle at 36% 30%,#fff,var(--c) 52%);box-shadow:0 0 0 5px #2f2e2d,0 0 0 6px rgba(255,255,255,.25),0 0 22px var(--c)}
.lg .dot.off{background:radial-gradient(circle at 36% 30%,#7b7977,#3b3a39 60%);box-shadow:0 0 0 5px #2f2e2d,0 0 0 6px rgba(255,255,255,.25)}
.lg .dot.pulse{animation:pulse 1.4s ease-in-out infinite}
.lg b{display:block;font-family:var(--font-display);font-weight:600;font-variation-settings:"wdth" 106}
.lg span{display:block;color:#b5b3b0;font-size:.94rem;margin-top:4px;max-width:24ch}
@media (max-width:900px){.legend{grid-template-columns:repeat(2,minmax(0,1fr))}}

/* modes: L-shaped screens with the crown in the notch */
.screens{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:30px 26px}
.screens figure{margin:0;min-width:0}
.scr{position:relative;aspect-ratio:100/104;container-type:inline-size}
.scr>svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.scr .knob{--u:.27cqw;position:absolute;right:6.5%;top:2%;width:27cqw}
.scr .lt{position:absolute;left:8%;top:7%;color:var(--lcd-text);font:600 9cqw/1 var(--font-body)}
.v-tr{position:absolute;left:8%;right:7%;bottom:9%;display:grid;gap:4cqw;font-size:clamp(.9rem,6.4cqw,1.3rem);line-height:1.35;color:var(--lcd-text)}
.v-tr .ja{font-family:var(--font-jp);color:var(--cyan)}
.v-tr .en{animation:fadeB 4s ease-in-out infinite}
@keyframes fadeB{0%,40%{opacity:.25}55%,100%{opacity:1}}
.scr .d{fill:var(--signal);opacity:.16;animation:wv 1.6s ease-in-out infinite;animation-delay:calc(var(--i)*45ms)}
@keyframes wv{50%{opacity:1}}
.scr .g{fill:#3b3a39;animation:lit 3.2s steps(1) infinite;animation-delay:calc(var(--i)*50ms)}
@keyframes lit{0%{fill:var(--pink)}5%{fill:#3b3a39}}
.scr .q{fill:#e9e6e1;animation:breath 5s ease-in-out infinite}
@keyframes breath{50%{opacity:.15}}
.screens figcaption{margin-top:20px}
.screens figcaption b{font-family:var(--font-display);font-weight:600;font-variation-settings:"wdth" 108;font-size:1.15rem}
.screens figcaption span{display:block;color:var(--ink-soft);margin-top:4px}
@media (max-width:1000px){.screens{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media (max-width:440px){.screens{gap:26px 16px}}

/* build: the drawing sits in a scooped basin */
.mat{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,1fr);gap:clamp(32px,6vw,90px);align-items:center}
.drawing{margin:0;border-radius:var(--r-shell);padding:clamp(18px,2.6vw,32px);background:linear-gradient(150deg,#a9a8a6,#bebdbb 45%,#d0cfcd);box-shadow:var(--scoop)}
.dw-body{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,.32fr);gap:0 15%;padding:44px 2% 0 46px}
.vw{position:relative;min-width:0}
.vw svg{display:block;width:100%;height:auto;overflow:visible}
.vw>svg{filter:drop-shadow(8px 18px 18px rgba(0,0,0,.38))}
.mk{position:absolute;width:26px;height:26px;margin:-13px;border-radius:50%;display:grid;place-items:center;background:radial-gradient(circle at 36% 28%,#fff,#dddcda 60%,#b5b4b2);color:var(--ink);font-weight:600;font-size:.84rem;font-style:normal;box-shadow:0 0 0 2px rgba(0,0,0,.35),0 3px 7px rgba(0,0,0,.5)}
.dim{position:absolute;color:#4f4d4b;font-family:var(--font-mono);font-size:.74rem}
.dim::before{content:"";position:absolute}
.dim span{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:#b5b4b2;border-radius:9px;padding:1px 8px;color:var(--ink);white-space:nowrap}
.dim.h{left:0;right:0;height:10px;top:-30px;border-left:1px solid;border-right:1px solid}
.dim.h::before{left:0;right:0;top:50%;border-top:1px solid}
.dim.v{top:0;bottom:0;left:-32px;width:10px;border-top:1px solid;border-bottom:1px solid}
.dim.v::before{top:0;bottom:0;left:50%;border-left:1px solid}
.dim.v span{transform:translate(-50%,-50%) rotate(-90deg)}
.dw-foot{margin-top:34px;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px 20px;font-size:.92rem;line-height:1.35}
.dw-foot div{display:flex;gap:10px;align-items:center}
.dw-foot .mk{position:static;margin:0;flex:none}
@media (max-width:520px){.dw-body{padding-left:34px}.dw-foot{grid-template-columns:minmax(0,1fr)}}
.mat .intro{color:#353432;font-size:var(--step-1);max-width:44ch;margin:24px 0 34px;line-height:1.5}
.facts{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 24px}
.fact{padding:22px 0;box-shadow:0 -1px 0 rgba(0,0,0,.24),inset 0 1px 0 rgba(255,255,255,.6);min-width:0}
.fact b{display:block;font-family:var(--font-display);font-size:var(--step-2);font-weight:500;letter-spacing:-.03em;line-height:1}
.fact b small{font-size:.48em;margin-left:3px;color:var(--ink-soft)}
.fact span{display:block;margin-top:8px;color:var(--ink-soft);font-size:.95rem;max-width:30ch}
@media (max-width:900px){.mat{grid-template-columns:minmax(0,1fr)}}

/* specs */
.specs{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 56px}
.specs dl{margin:0}
.row{display:grid;grid-template-columns:minmax(0,9rem) minmax(0,1fr);gap:16px;padding:17px 0;box-shadow:0 -1px 0 #000,inset 0 1px 0 rgba(255,255,255,.13)}
.row dt{color:#b0aeab}
.row dd{margin:0;font-variant-numeric:tabular-nums}
@media (max-width:820px){.specs{grid-template-columns:minmax(0,1fr)}.row{grid-template-columns:minmax(0,7.5rem) minmax(0,1fr)}}

/* order */
.order{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:clamp(32px,6vw,90px);align-items:center}
.price{font-family:var(--font-display);font-weight:500;font-variation-settings:"wdth" 104;font-size:clamp(3.2rem,2rem + 4.4vw,6rem);letter-spacing:-.05em;line-height:1;margin:0 0 18px;text-shadow:0 1px 0 rgba(255,255,255,.4)}
.price small{font-size:.24em;font-weight:400;letter-spacing:0;color:var(--ink-soft);margin-left:12px}
.picker{border-radius:var(--r-shell);padding:22px;background:linear-gradient(150deg,#acaba9,#c0bfbd 45%,#d2d1cf);box-shadow:var(--scoop)}
.ways{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
.way{border:0;background:transparent;padding:16px 10px 18px;border-radius:26px;cursor:pointer;display:flex;flex-direction:column;align-items:center;gap:4px;font:inherit;color:inherit;container-type:inline-size;min-width:0}
.way .tile-plate{width:76cqw;height:96cqw;border-radius:11cqw;margin-bottom:12px}
.way .knob{--u:.54cqw;width:54cqw}
.way[aria-pressed="true"]{background:var(--tx-wear),linear-gradient(150deg,#e2e1df,#c9c8c6);box-shadow:var(--raised)}
.way b{font-family:var(--font-display);font-variation-settings:"wdth" 108;font-weight:600}
.way span{font-size:.88rem;color:var(--ink-soft)}
.note{margin-top:18px;min-height:3em;color:var(--ink-soft);font-size:.95rem}
.box{margin:30px 0 0;padding:22px 0 0;display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:12px 24px;list-style:none;box-shadow:0 -1px 0 rgba(0,0,0,.24),inset 0 1px 0 rgba(255,255,255,.6)}
.box li{padding-left:22px;position:relative}
.box li::before{content:"";position:absolute;left:0;top:.5em;width:10px;height:10px;border-radius:50%;background:radial-gradient(circle at 36% 30%,#ffc2ad,var(--signal) 50%,var(--signal-deep));box-shadow:0 0 0 2px #a5a4a2}
@media (max-width:900px){.order{grid-template-columns:minmax(0,1fr)}}
@media (max-width:420px){.ways{gap:4px}.picker{padding:12px}.box{grid-template-columns:minmax(0,1fr)}}

footer{padding:0 0 36px;color:var(--ink-soft)}
.perf{display:block;height:64px;border-radius:26px;margin-bottom:28px;background:var(--tx-perf),var(--tx-perf),linear-gradient(165deg,#a9a8a6,#c6c5c3);background-size:9px 15.6px,9px 15.6px,auto;background-position:0 0,4.5px 7.8px,0 0;box-shadow:var(--sunk)}
footer .row2{display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px 32px;font-size:.92rem}
footer b{color:var(--ink);font-family:var(--font-display);font-variation-settings:"wdth" 125;font-weight:800;letter-spacing:.2em}

@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
  <g id="arw2"><path d="M0 7.500L11 0V4.500H23V0L34 7.500Z" fill="#fff"/><path d="M0 7.500L11 15V10.500H23V15L34 7.500Z" fill="#e4e2df"/></g>
  <g id="arw1"><path d="M9.600 0L1 19L9.600 15Z" fill="#fff"/><path d="M10.400 0L19 19L10.400 15Z" fill="#dedcd9"/></g>
</defs></svg>
<nav class="nav" aria-label="Main" data-section="nav">
  <div class="wrap">
    <a class="logo" href="#top"><i></i><b>NOTA</b></a>
    <ul>
      <li><a href="#ritual">How it works</a></li>
      <li><a href="#anatomy">Anatomy</a></li>
      <li><a href="#privacy">Privacy</a></li>
      <li><a href="#specs">Specs</a></li>
    </ul>
    <a class="btn btn-key" href="#order">Reserve for $899</a>
  </div>
</nav>

<main>
<header class="hero" id="top" data-section="hero">
  <div class="wrap">
    <div class="hero-top">
      <div>
        <h1>Remembers what you heard. <span>Forgets when you ask it to.</span></h1>
      </div>
      <div>
        <p class="lede">NOTA One is a titanium AI you wear on a cord. It listens only while you hold the key, runs its model on the device, and has a hardware switch that cuts power to the microphones.</p>
        <div class="cta-row">
          <a class="btn btn-signal" href="#order">Reserve NOTA One<svg viewBox="0 0 20 20" style="transform:rotate(90deg)" aria-hidden="true"><use href="#arw1"/></svg></a>
          <a class="btn btn-ghost" href="#ritual">See how it works</a>
        </div>
      </div>
    </div>

    <div class="studio" data-studio>
      <div class="studio-bar"><span class="mono"><i></i>Live unit, try it</span><span class="mono">Grade 5 titanium</span></div>
      <svg class="leaders" data-leaders aria-hidden="true"></svg>
      <div class="unit-wrap">
        <svg class="cord" viewBox="0 0 180 190" aria-hidden="true">
          <defs><linearGradient id="cordg" x1="0" x2="1"><stop offset="0" stop-color="#151515"/><stop offset=".45" stop-color="#3a3836"/><stop offset="1" stop-color="#121212"/></linearGradient></defs>
          <path d="M52 0 C 56 70, 84 120, 90 186" stroke="url(#cordg)" stroke-width="7" fill="none" stroke-linecap="round"/>
          <path d="M128 0 C 124 70, 96 120, 90 186" stroke="url(#cordg)" stroke-width="7" fill="none" stroke-linecap="round"/>
          <path d="M53 0 C 57 70, 85 120, 90 180" stroke="rgba(255,255,255,.14)" stroke-width="1" fill="none" stroke-dasharray="2 4"/>
          <path d="M127 0 C 123 70, 95 120, 90 180" stroke="rgba(255,255,255,.14)" stroke-width="1" fill="none" stroke-dasharray="2 4"/>
        </svg>
        <div class="unit" data-unit>
          <div class="device" id="dev" data-fin="orange" role="group" aria-label="Interactive NOTA One" data-component="live-device">
            <i class="loop" aria-hidden="true"></i><i class="bail" aria-hidden="true"></i>
            <!-- moulded relief: basin, dock notch, speaker -->
            <svg class="moulding" viewBox="0 0 100 163" aria-hidden="true">
              <defs>
                <filter id="b1" x="-20%" y="-20%" width="140%" height="140%"><feGaussianBlur stdDeviation="1"/></filter>
                <filter id="b3" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="2.6"/></filter>
                <linearGradient id="basinF" x1="0" y1="0" x2=".7" y2="1"><stop offset="0" stop-color="#b2b1af"/><stop offset=".4" stop-color="#c9c8c6"/><stop offset="1" stop-color="#dad9d7"/></linearGradient>
                <path id="basin" d="M101 37H59Q48.500 37 48.500 48V112Q48.500 128 64 130.500Q74 132 82 131L101 126Z"/>
                <clipPath id="basinC"><use href="#basin"/></clipPath>
                <clipPath id="shellC"><rect width="100" height="163" rx="11.500"/></clipPath>
                <pattern id="perf" width="1.700" height="2.944" patternUnits="userSpaceOnUse"><g fill="#fff" opacity=".7"><circle cx=".95" cy=".6" r=".6"/><circle cx="1.800" cy="2.070" r=".6"/><circle cx=".1" cy="2.070" r=".6"/></g><g fill="#242322"><circle cx=".85" cy=".5" r=".56"/><circle cx="1.700" cy="1.970" r=".56"/><circle cx="0" cy="1.970" r=".56"/></g></pattern>
              </defs>
              <g clip-path="url(#shellC)">
                <use href="#basin" fill="#fff" opacity=".8" transform="translate(-.7 .9)" filter="url(#b1)"/>
                <use href="#basin" fill="url(#basinF)" filter="url(#b1)"/>
                <g clip-path="url(#basinC)">
                  <path d="M110 34H56Q45 34 45 48V118" fill="none" stroke="#3c3a38" stroke-opacity=".62" stroke-width="9" filter="url(#b3)"/>
                  <path d="M50 120Q56 134 78 134L106 128" fill="none" stroke="#fff" stroke-opacity=".85" stroke-width="6" filter="url(#b3)"/>
                </g>
                <path d="M102 66L98.500 70V94L102 98Z" fill="#6d6b69" filter="url(#b1)"/>
                <rect x="97.700" y="73" width="4" height="18" rx="1.400" fill="#e9e8e6" stroke="#5c5a58" stroke-width=".5"/>
                <path d="M85 133L93 130Q97.500 129 97.500 133V146Q97.500 158 88 158.500H86Q82 158.500 82 154.500V138Q82 134.300 85 133Z" fill="#fff" opacity=".8" transform="translate(.35 .5)"/>
                <path d="M85 133L93 130Q97.500 129 97.500 133V146Q97.500 158 88 158.500H86Q82 158.500 82 154.500V138Q82 134.300 85 133Z" fill="#b3b2b0"/>
                <path data-spk d="M85 133L93 130Q97.500 129 97.500 133V146Q97.500 158 88 158.500H86Q82 158.500 82 154.500V138Q82 134.300 85 133Z" fill="url(#perf)" stroke="rgba(0,0,0,.35)" stroke-width=".35"/>
              </g>
            </svg>
            <i class="fillet" aria-hidden="true"></i>
            <button class="chan privacy" data-privacy role="switch" aria-checked="true" aria-label="Microphones"><span class="tag" style="left:5.600cqw"></span><span class="capsule"><svg viewBox="0 0 34 15"><use href="#arw2"/></svg></span></button>
            <div class="chan vol" data-vol role="slider" tabindex="0" aria-label="Speaker volume" aria-valuemin="0" aria-valuemax="100" aria-valuenow="40" style="--p:.4"><span class="capsule"><svg viewBox="0 0 34 15"><use href="#arw2"/></svg></span></div>
            <i class="pled" aria-hidden="true"></i>
            <div class="engr" aria-hidden="true"><b>NOTA</b><span lang="ja">ノータ</span></div>
            <div class="dimples" aria-hidden="true"><i style="left:15%;top:25%"></i><i style="left:85%;top:25%"></i><i style="left:45%;top:75%"></i></div>
            <button class="rk up" data-step="-1" aria-label="Previous mode"><svg viewBox="0 0 20 20"><use href="#arw1"/></svg></button>
            <button class="rk dn" data-step="1" aria-label="Next mode"><svg viewBox="0 0 20 20"><use href="#arw1"/></svg></button>
            <div class="mleds" aria-hidden="true">
              <div class="mode"><i class="led on" data-mled="0"></i>L</div><div class="mode"><i class="led" data-mled="1"></i>R</div><div class="mode"><i class="led" data-mled="2"></i>T</div><div class="mode"><i class="led" data-mled="3"></i>Q</div>
            </div>
            <i class="plate" aria-hidden="true"></i>
            <div class="knob crown" data-knob data-crown role="slider" tabindex="0" aria-label="Mode crown" aria-valuemin="0" aria-valuemax="3" aria-valuenow="0" aria-valuetext="Listen"><div class="cap"></div><div class="pt"></div></div>
            <button class="knob key" data-knob data-ask aria-label="Hold to ask"><span class="cap">ASK</span></button>
            <div class="lcd">
              <svg class="glass" viewBox="0 0 66 70" aria-hidden="true" data-l="66,70,37,45,5.5,7"></svg>
              <canvas class="sinus" aria-hidden="true"></canvas>
              <div class="lcd-body" aria-hidden="true">
                <div class="batt"></div><div class="mic" data-micicon>MIC</div>
                <div class="cards"><div class="card on" data-card="0" style="--c:var(--signal)">L</div><div class="card" data-card="1" style="--c:var(--pink)">R</div><div class="card" data-card="2" style="--c:var(--cyan)">T</div><div class="card" data-card="3" style="--c:#8a8886">Q</div></div>
                <div class="pie" data-pie><i style="--c:var(--signal)"></i><i style="--c:#a63a7a"></i><i style="--c:#2f5f80"></i><i style="--c:#b8341f"></i></div>
                <div class="word" data-word>Listen</div><div class="status" data-status>Hold to ask</div>
                <div class="digits"><svg data-digits viewBox="-4 -4 230 82"></svg></div>
                <div class="mtx"><div class="mx" style="--c:#e8792f"></div><div class="mx" style="--c:var(--pink)"></div><div class="mx" style="--c:var(--pink)"></div><div class="mx" style="--c:var(--cyan)"></div></div>
              </div>
            </div>
            <i class="sheen" aria-hidden="true"></i>
          </div>
        </div>
        <div class="floor" aria-hidden="true"></div>
      </div>
      <div class="readout" data-readout aria-live="polite"></div>
      <div class="howto" aria-label="How to use the device">
        <span><kbd>Space</kbd>hold to ask</span>
        <span><kbd>←</kbd><kbd>→</kbd>turn the crown</span>
        <span><kbd>M</kbd>mic switch</span>
      </div>

      <div class="co l" data-side="l" data-t=".privacy" data-fx=".03" data-fy=".5"><b>Mic switch</b><span>Cuts power to all 3 mics</span></div>
      <div class="co l" data-side="l" data-t=".vol" data-fx=".03" data-fy=".5"><b>Volume slide</b><span>12 mm speaker, or silent</span></div>
      <div class="co l" data-side="l" data-t=".dimples" data-fx=".15" data-fy=".25"><b>Microphone array</b><span>3 mics, beamforming</span></div>
      <div class="co l" data-side="l" data-t=".lcd" data-fx=".03" data-fy=".5"><b>Sapphire display</b><span>25 × 27 mm, 0.3 mW</span></div>
      <div class="co r" data-side="r" data-t=".pled" data-fx=".5" data-fy=".5"><b>Privacy light</b><span>Wired to mic power</span></div>
      <div class="co r" data-side="r" data-t="[data-crown]" data-fx=".92" data-fy=".5"><b>Mode crown</b><span>Knurled, 4 detents</span></div>
      <div class="co r" data-side="r" data-t="[data-ask]" data-fx=".92" data-fy=".5"><b>Ask key</b><span>Hold it to talk</span></div>
      <div class="co r" data-side="r" data-t="[data-spk]" data-fx=".6" data-fy=".45"><b>Speaker</b><span>Perforated titanium</span></div>
    </div>
  </div>
</header>

<div class="strip" data-section="stats">
  <div class="wrap"><div class="ch">
    <div class="s"><b>31<small>g</small></b><span>Titanium body</span></div>
    <div class="s"><b>3B</b><span>On-device model</span></div>
    <div class="s"><b>0<small>bytes</small></b><span>Sent by default</span></div>
    <div class="s"><b>18<small>h</small></b><span>Listening battery</span></div>
    <div class="s"><b>38<small>mm</small></b><span>Wide, 62 tall</span></div>
    <div class="s"><b>IP68</b><span>Rain and sweat</span></div>
  </div></div>
</div>

<section id="ritual" data-section="how-it-works">
  <div class="wrap">
    <div class="sec-head">
      <i class="rib" aria-hidden="true"></i>
      <h2>Press, speak, let go. <span>That's the whole interface.</span></h2>
      <p>There's no wake word and no app to open. NOTA only listens while your thumb is on the key.</p>
    </div>
    <div class="ritual">
      <article class="rit">
        <div class="vis"><div class="tile-plate" aria-hidden="true"><div class="knob key" data-knob><span class="cap">ASK</span></div></div></div>
        <h3>Hold the key</h3>
        <p>The LED turns orange and the microphones open. Let go and they close again.</p>
      </article>
      <article class="rit">
        <div class="vis"><div class="field" aria-hidden="true"><div class="wave"><i style="--i:0"></i><i style="--i:1"></i><i style="--i:2"></i><i style="--i:3"></i><i style="--i:4"></i><i style="--i:5"></i><i style="--i:6"></i><i style="--i:7"></i><i style="--i:8"></i><i style="--i:9"></i></div></div></div>
        <h3>Say it plainly</h3>
        <p>Ask about anything said near you in the last 90 days, or ask it to remember something.</p>
      </article>
      <article class="rit">
        <div class="vis"><div class="lbox"><svg viewBox="0 0 250 168" data-l="250,168,112,54,24,24" aria-hidden="true"></svg><b>Nota</b><p>Thursday 3:40 PM. Dr. Okafor moved it this morning.</p></div></div>
        <h3>Read or listen</h3>
        <p>The answer appears on the display and plays quietly from the 12 mm speaker. Pull the volume slide left to silence it.</p>
      </article>
    </div>
  </div>
</section>

<section class="dark" id="anatomy" data-section="anatomy">
  <div class="wrap">
    <div class="sec-head">
      <i class="rib" aria-hidden="true"></i>
      <h2>Four parts. <span>Each made for a thumb.</span></h2>
      <p>These close-ups are the same NOTA you just used. Everything you need is on the device, so there are no menus.</p>
    </div>
    <div class="parts">
      <article class="part">
        <div class="macro" data-macro="[data-crown]" data-zoom="2.7"></div>
        <h3>Mode crown</h3>
        <p>Four detents for Listen, Recall, Translate and Quiet. It's solid titanium, knurled so you can find it without looking.</p>
        <dl><dt>Diameter</dt><dd>9.5 mm</dd><dt>Detents</dt><dd>4, 45° apart</dd><dt>Edge</dt><dd>30 teeth</dd></dl>
      </article>
      <article class="part">
        <div class="macro" data-macro="[data-ask]" data-zoom="2.7"></div>
        <h3>Ask key</h3>
        <p>A dished key in a knurled ring, right under the crown. While you hold it, the microphones are on. When you let go, they're off.</p>
        <dl><dt>Travel</dt><dd>0.9 mm</dd><dt>Force</dt><dd>180 gf</dd><dt>Rating</dt><dd>2M presses</dd></dl>
      </article>
      <article class="part">
        <div class="macro" data-macro=".word" data-zoom="2.1"></div>
        <h3>Segment display</h3>
        <p>An L-shaped reflective LCD under sapphire. It's readable in sunlight, can't burn in, and uses less power than a single LED.</p>
        <dl><dt>Area</dt><dd>25 × 27 mm</dd><dt>Cover</dt><dd>Sapphire</dd><dt>Draw</dt><dd>0.3 mW</dd></dl>
      </article>
      <article class="part">
        <div class="macro" data-macro=".privacy .capsule" data-zoom="2.5"></div>
        <h3>Mic switch</h3>
        <p>The top slide physically disconnects all three microphones. No software can turn them back on.</p>
        <dl><dt>Mics cut</dt><dd>3 of 3</dd><dt>Travel</dt><dd>17 mm</dd><dt>Indicator</dt><dd>Orange = live</dd></dl>
      </article>
    </div>
  </div>
  <div class="wrap" id="privacy" data-section="privacy" style="margin-top:clamp(64px,8vw,110px)">
    <div class="ledger">
      <div class="ledger-top"><span>Today on NOTA, live</span><span>On-device, offline</span></div>
      <div class="cells">
        <div><svg data-big="words" viewBox="-4 -4 230 82"></svg><p><b>Words</b> heard while you held the key</p></div>
        <div><svg data-big="notes" viewBox="-4 -4 230 82"></svg><p><b>Notes</b> kept in encrypted memory</p></div>
        <div><svg data-big="bytes" viewBox="-4 -4 230 82"></svg><p><b>Bytes</b> sent off the device</p></div>
      </div>
    </div>
    <div class="sec-head" style="margin-top:clamp(64px,8vw,112px);margin-bottom:0">
      <i class="rib" aria-hidden="true"></i>
      <h2>The light tells everyone <span>what it's doing.</span></h2>
      <p>The LED on the face is wired to the microphones' power. People around you can see whether NOTA is listening, and it can't listen without that light.</p>
    </div>
    <div class="legend">
      <div class="lg"><div class="dot off"></div><b>Off</b><span>Mic switch open. Microphones have no power.</span></div>
      <div class="lg"><div class="dot" style="--c:#e9e6e1"></div><b>White</b><span>Ready. Nothing is being heard.</span></div>
      <div class="lg"><div class="dot pulse" style="--c:var(--signal)"></div><b>Orange</b><span>Listening while you hold the key.</span></div>
      <div class="lg"><div class="dot" style="--c:var(--pink)"></div><b>Pink</b><span>Saving a note you asked for.</span></div>
      <div class="lg"><div class="dot" style="--c:var(--cyan)"></div><b>Blue</b><span>Translating the person in front of you.</span></div>
    </div>
  </div>
</section>

<section id="modes" data-section="modes">
  <div class="wrap">
    <div class="sec-head">
      <i class="rib" aria-hidden="true"></i>
      <h2>Four modes, <span>one turn apart.</span></h2>
      <p>Each crown position changes what the ask key does. The display shows a different view for each one.</p>
    </div>
    <div class="screens">
      <figure><div class="scr"><svg viewBox="0 0 100 104" data-l="100,104,60,37,9,11" aria-hidden="true" data-gen="dots"></svg><span class="lt">L</span><div class="knob" data-knob="-67.5" aria-hidden="true"><div class="cap"></div><div class="pt"></div></div></div><figcaption><b>Listen</b><span>Ask about anything you heard nearby.</span></figcaption></figure>
      <figure><div class="scr"><svg viewBox="0 0 100 104" data-l="100,104,60,37,9,11" aria-hidden="true" data-gen="grid"></svg><span class="lt">R</span><div class="knob" data-knob="-22.5" aria-hidden="true"><div class="cap"></div><div class="pt"></div></div></div><figcaption><b>Recall</b><span>Scroll back through 90 days by day.</span></figcaption></figure>
      <figure><div class="scr"><svg viewBox="0 0 100 104" data-l="100,104,60,37,9,11" aria-hidden="true"></svg><span class="lt">T</span><div class="knob" data-knob="22.5" aria-hidden="true"><div class="cap"></div><div class="pt"></div></div><div class="v-tr"><span class="ja" lang="ja">会議は三時に始まります。</span><span class="en">The meeting starts at three.</span></div></div><figcaption><b>Translate</b><span>14 languages, offline, as people speak.</span></figcaption></figure>
      <figure><div class="scr"><svg viewBox="0 0 100 104" data-l="100,104,60,37,9,11" aria-hidden="true" data-gen="quiet"></svg><span class="lt">Q</span><div class="knob" data-knob="67.5" aria-hidden="true"><div class="cap"></div><div class="pt"></div></div></div><figcaption><b>Quiet</b><span>The key does nothing until you turn back.</span></figcaption></figure>
    </div>
  </div>
</section>

<section id="build" style="padding-top:0" data-section="build">
  <div class="wrap mat">
    <figure class="drawing" aria-label="Technical drawing of the NOTA One, rear and side views">
      <div class="dw-body">
        <div class="vw"><svg viewBox="0 0 200 326" data-rear role="img" aria-label="Rear view: circuit board, battery, orange ribbon cables and charging coil behind frosted sapphire"></svg>
          <div class="dim h"><span>38.0</span></div><div class="dim v"><span>62.0</span></div>
          <i class="mk" style="left:87%;top:8%">A</i><i class="mk" style="left:82%;top:38%">B</i><i class="mk" style="left:31%;top:87%">C</i><i class="mk" style="left:68%;top:72%">D</i>
        </div>
        <div class="vw"><svg viewBox="0 0 64 326" aria-hidden="true"><defs><linearGradient id="sd"><stop offset="0" stop-color="#8f8e8c"/><stop offset=".14" stop-color="#d6d5d3"/><stop offset=".42" stop-color="#efeeec"/><stop offset=".74" stop-color="#c4c3c1"/><stop offset="1" stop-color="#8b8a88"/></linearGradient><linearGradient id="sm" x2="0" y2="1"><stop offset="0" stop-color="#fff"/><stop offset=".5" stop-color="#8f8e8c"/><stop offset="1" stop-color="#e9e8e6"/></linearGradient><pattern id="sk" width="9" height="5" patternUnits="userSpaceOnUse"><rect width="9" height="5" fill="#a6a5a3"/><rect width="9" height="1.600" fill="#f4f3f1"/><rect y="3.300" width="9" height="1.700" fill="#5d5b59"/></pattern></defs>
            <g stroke="#4f4d4b" stroke-width=".6"><rect x="-9" y="102" width="14" height="50" rx="2" fill="url(#sk)"/><rect x="-9" y="175" width="14" height="50" rx="2" fill="url(#sk)"/></g>
            <rect x="-3" y="12" width="8" height="21" rx="4" fill="#FF5B34"/><rect x="-3" y="44" width="8" height="21" rx="4" fill="#FF5B34"/>
            <path d="M12 0H46Q58 0 58 14V312Q58 326 46 326H12Q0 326 0 312V14Q0 0 12 0Z" fill="url(#sd)"/><path d="M47 1Q58 2 58 14V312Q58 324 47 325Z" fill="#3b3a39"/><path d="M49 3Q55 5 55 14V312Q55 321 49 323Z" fill="#8f8d8b" opacity=".5"/><path d="M47 1V325" stroke="#fff" stroke-opacity=".7"/>
            <path d="M0 130Q13 134 13 146V182Q13 194 0 198Z" fill="#807e7c" opacity=".55"/><rect x="14" y="143" width="16" height="42" rx="8" fill="url(#sm)" stroke="#5d5b59"/><rect x="18.500" y="149" width="7" height="30" rx="3.500" fill="#1b1b1b"/><g fill="#d9d8d6"><circle cx="22" cy="155" r="1.700"/><circle cx="22" cy="164" r="1.700"/><circle cx="22" cy="173" r="1.700"/></g></svg><div class="dim h" style="right:9%"><span>11.0</span></div></div>
      </div>
      <figcaption class="dw-foot">
        <div><i class="mk">A</i><span>Frosted sapphire window</span></div><div><i class="mk">B</i><span>Ribbon to the dock contacts</span></div>
        <div><i class="mk">C</i><span>Main board</span></div><div><i class="mk">D</i><span>Qi2 charging coil</span></div>
      </figcaption>
    </figure>
    <div>
      <h2>Machined titanium <span>and sapphire glass.</span></h2>
      <p class="intro">Each body is cut from Grade 5 titanium over 41 minutes, then bead-blasted to a soft satin. The back is one frosted sapphire window, so you can see the board, the battery and the ribbons that join them.</p>
      <div class="facts">
        <div class="fact"><b>31<small>g</small></b><span>About the weight of six coins. You stop noticing it on the cord.</span></div>
        <div class="fact"><b>11<small>mm</small></b><span>Thin enough to sit under a shirt collar.</span></div>
        <div class="fact"><b>9<small>Mohs</small></b><span>Sapphire hardness over the display.</span></div>
        <div class="fact"><b>41<small>min</small></b><span>Machining time for each body.</span></div>
      </div>
    </div>
  </div>
</section>

<section class="dark" id="specs" data-section="specs">
  <div class="wrap">
    <div class="sec-head">
      <i class="rib" aria-hidden="true"></i>
      <h2>Technical sheet</h2>
      <p>Firmware 2.1. Battery figures measured with the speaker at half volume.</p>
    </div>
    <div class="specs">
      <dl>
        <div class="row"><dt>Model</dt><dd>3B-parameter language model, 4-bit, runs fully offline</dd></div>
        <div class="row"><dt>Compute</dt><dd>Neural engine, 38 TOPS, 8 GB memory</dd></div>
        <div class="row"><dt>Memory</dt><dd>64 GB encrypted storage, 90-day rolling recall</dd></div>
        <div class="row"><dt>Microphones</dt><dd>3-mic beamforming array, 66 dB SNR, hardware disconnect</dd></div>
        <div class="row"><dt>Audio out</dt><dd>12 mm speaker, haptic engine, Bluetooth LE Audio</dd></div>
        <div class="row"><dt>Display</dt><dd>Reflective segment LCD, 25 × 27 mm, L-shaped, sapphire cover</dd></div>
      </dl>
      <dl>
        <div class="row"><dt>Languages</dt><dd>14 for translation, 31 for transcription</dd></div>
        <div class="row"><dt>Battery</dt><dd>410 mAh, 18 h listening, 4 days standby, Qi2 charging</dd></div>
        <div class="row"><dt>Wireless</dt><dd>Bluetooth 5.4, Wi-Fi 6E (off by default), UWB</dd></div>
        <div class="row"><dt>Housing</dt><dd>Grade 5 titanium, IP68 to 1.5 m</dd></div>
        <div class="row"><dt>Dimensions</dt><dd>38 × 62 × 11 mm</dd></div>
        <div class="row"><dt>Weight</dt><dd>31 g without cord</dd></div>
      </dl>
    </div>
  </div>
</section>

<section id="order" data-section="order">
  <div class="wrap order">
    <div>
      <div class="price">$899<small>USD, ships April 2027</small></div>
      <p style="max-width:44ch;color:#3b3a38;font-size:var(--step-1);line-height:1.5">The first edition is limited to 2,000 numbered units. There's no subscription, and every feature works without an account.</p>
      <ul class="box">
        <li>Waxed cotton cord, 72 cm</li>
        <li>Magnetic Qi2 charging dock</li>
        <li>Titanium shirt clip</li>
        <li>3-year warranty, battery service</li>
      </ul>
    </div>
    <div class="picker">
      <div class="ways" role="group" aria-label="Crown finish">
        <button class="way" data-way="orange" aria-pressed="true"><div class="tile-plate" data-fin="orange"><div class="knob" data-knob="-22"><div class="cap"></div><div class="pt"></div></div></div><b>Signal</b><span>Orange plate</span></button>
        <button class="way" data-way="white" aria-pressed="false"><div class="tile-plate" data-fin="white"><div class="knob" data-knob="-22"><div class="cap"></div><div class="pt"></div></div></div><b>Chalk</b><span>White plate</span></button>
        <button class="way" data-way="dark" aria-pressed="false"><div class="tile-plate" data-fin="dark"><div class="knob" data-knob="-22"><div class="cap"></div><div class="pt"></div></div></div><b>Graphite</b><span>Dark plate</span></button>
      </div>
      <div class="cta-row" style="margin-top:28px"><button class="btn btn-signal" data-reserve>Reserve in Signal</button></div>
      <p class="note" data-note aria-live="polite">Picking a finish changes the plate and volume slide on the device above.</p>
    </div>
  </div>
</section>

</main>

<footer data-section="footer">
  <div class="wrap"><i class="perf" aria-hidden="true"></i>
    <div class="row2"><b>NOTA</b><span>Concept product page</span><span>Hardware style after “Device-1” by <a href="https://sketchfab.com/3d-models/device-1-e0f7b1fe588a42f4afc76d944dda99cd">Diamonddogkz</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span></div>
  </div>
</footer>

<script>
(function(){
const dev=document.getElementById('dev');
const $=(s,r=dev)=>r.querySelector(s), $$=(s,r=dev)=>[...r.querySelectorAll(s)];
const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;

/* ---------- material kit: everything below is drawn, nothing is loaded ---------- */
/* L-shaped glass. data-l = width, height, notch x, notch y, outer radius, inner radius */
function lPath(w,h,nx,ny,r,R){return `M${r} 0H${nx-r}Q${nx} 0 ${nx} ${r}V${ny-R}Q${nx} ${ny} ${nx+R} ${ny}H${w-r}Q${w} ${ny} ${w} ${ny+r}V${h-r}Q${w} ${h} ${w-r} ${h}H${r}Q0 ${h} 0 ${h-r}V${r}Q0 0 ${r} 0Z`}
function glass(a,id){const [w,h]=a,p=lPath(...a),u=w/66;
  return `<defs><linearGradient id="${id}" x1="0" y1="0" x2=".5" y2="1"><stop offset="0" stop-color="#3a3938"/><stop offset=".35" stop-color="#1c1c1c"/><stop offset="1" stop-color="#101010"/></linearGradient><clipPath id="${id}c"><path d="${p}"/></clipPath></defs>
  <path d="${p}" fill="none" stroke="#fff" stroke-opacity=".8" stroke-width="${2.6*u}" transform="translate(${.25*u} ${.4*u})"/><path d="${p}" fill="none" stroke="#5f5a56" stroke-width="${2*u}"/><path d="${p}" fill="url(#${id})" stroke="#0a0a0a" stroke-width="${.9*u}"/>
  <g clip-path="url(#${id}c)"><path d="M0 0H${w*.5}L${w*.12} ${h}H0Z" fill="#fff" opacity=".055"/></g>`}
document.querySelectorAll('[data-l]').forEach((s,i)=>{s.insertAdjacentHTML('afterbegin',glass(s.dataset.l.split(',').map(Number),'gl'+i))});

/* Knurled knob. Teeth are re-lit at every angle so the light stays put while the knob turns. */
function teeth(rot,n=30){
  const P=(r,a)=>[50+r*Math.cos(a),50+r*Math.sin(a)],f=p=>p[0].toFixed(1)+','+p[1].toFixed(1),st=2*Math.PI/n,a0=rot*Math.PI/180,L=-2.25;let o='',t='';
  for(let i=0;i<n;i++){const a=a0+i*st,A=P(50,a),B=P(45,a+st/2),C=P(45,a-st/2),I=P(40,a);o+=f(C)+' '+f(A)+' ';
    [[A,B,.85,P(40,a+st/2)],[A,C,-.85,P(40,a-st/2)]].forEach(([p,q,d,z])=>{const k=Math.max(0,Math.min(1,.5+.5*Math.cos(a+d-L))),v=Math.round(92+k*k*163);t+=`<polygon points="${f(p)} ${f(q)} ${f(z)} ${f(I)}" fill="rgb(${v},${v-1},${v-3})"/>`})}
  let h='';for(let k=7;k>0;k--)h+=`<polygon points="${o}" transform="translate(${k*.35} ${k})" fill="${k%2?'#73716f':'#5d5b59'}"/>`;
  return h+t;
}
function drawKnob(k,rot){let s=k.querySelector('.teeth');if(!s){s=document.createElementNS('http://www.w3.org/2000/svg','svg');s.setAttribute('class','teeth');s.setAttribute('viewBox','0 0 100 100');s.setAttribute('aria-hidden','true');k.prepend(s)}s.innerHTML=teeth(rot);k.style.setProperty('--rot',rot+'deg')}
document.querySelectorAll('[data-knob]').forEach(k=>drawKnob(k,+k.dataset.knob||0));

/* Circuit board. Traces walk a grid in 45-degree turns and never cross. Returns path data and pads. */
function board(W,H,g,seed,blocks=[]){
  let s=seed;const R=()=>(s=(s*16807)%2147483647)/2147483647,cw=Math.floor(W/g),ch=Math.floor(H/g),occ=new Uint8Array(cw*ch),D=[[1,0],[1,1],[0,1],[-1,1],[-1,0],[-1,-1],[0,-1],[1,-1]];
  const ok=(x,y)=>x>0&&y>0&&x<cw&&y<ch&&!occ[y*cw+x];
  blocks.forEach(([x,y,w,h])=>{for(let j=Math.floor(y/g);j<=(y+h)/g;j++)for(let i=Math.floor(x/g);i<=(x+w)/g;i++)if(i>=0&&j>=0&&i<cw&&j<ch)occ[j*cw+i]=1});
  /* irregular regions, each with a preferred direction, so traces bundle the way routed buses do */
  const sites=[];for(let i=0;i<Math.max(9,cw*ch/190);i++)sites.push([R()*cw,R()*ch,[0,2,1,2,3,0,2][Math.floor(R()*7)]]);
  const pref=new Uint8Array(cw*ch);for(let y=0;y<ch;y++)for(let x=0;x<cw;x++){let m=1e9,q=0;const jx=x+2.5*Math.sin(y*.7),jy=y+2.5*Math.sin(x*.6);for(const k of sites){const e=(k[0]-jx)**2+(k[1]-jy)**2;if(e<m){m=e;q=k[2]}}pref[y*cw+x]=q}
  let d='',pads=[];
  for(let y=1;y<ch;y++)for(let x=1;x<cw;x++){
    if(!ok(x,y)||R()<.12)continue;
    let X=x,Y=y,dir=pref[y*cw+x],n=0;const max=8+R()*46;let p=`M${X*g} ${Y*g}`;occ[Y*cw+X]=1;
    while(n<max){const want=pref[Y*cw+X],df=((want-dir+12)%8)-4;let go=-1;
      for(const t of [df?dir+Math.sign(df):dir,dir,dir+1,dir-1]){const q=(t+8)%8,[a,b]=D[q];if(ok(X+a,Y+b)&&!(a&&b&&occ[Y*cw+X+a]&&occ[(Y+b)*cw+X])){go=q;break}}
      if(go<0)break;X+=D[go][0];Y+=D[go][1];occ[Y*cw+X]=1;p+=`L${X*g} ${Y*g}`;dir=go;n++}
    if(n>2){d+=p;if(R()<.3)pads.push([x*g,y*g]);if(R()<.5)pads.push([X*g,Y*g])}
  }
  return{d,pads};
}
(function(){const b=board(720,720,9,77),c=b.pads.map(p=>`<circle cx="${p[0]}" cy="${p[1]}" r="3.4"/>`).join('');
  const svg=`<svg xmlns="http://www.w3.org/2000/svg" width="720" height="720"><path d="${b.d}" fill="none" stroke="#5a5856" stroke-width="3.2" stroke-linejoin="round"/><g fill="#1a1a1a" stroke="#6b6967" stroke-width="2">${c}</g></svg>`;
  document.documentElement.style.setProperty('--tx-pcb',`url("data:image/svg+xml,${encodeURIComponent(svg)}")`)})();

/* Rear window: board, battery, ribbons, chip, coil, mesh, then frost on top */
(function(){const el=document.querySelector('[data-rear]');if(!el)return;
  const b=board(166,304,2.9,4242,[[36,16,46,46],[22,92,104,104],[14,208,46,46],[68,212,96,92]]);
  const traces=`<g transform="translate(24 11)"><path d="${b.d}" fill="none" stroke="#a9a7a5" stroke-width="1.15" stroke-linejoin="round"/><g fill="#1a1a1a" stroke="#c6c4c2" stroke-width=".7">${b.pads.map(p=>`<circle cx="${p[0]}" cy="${p[1]}" r="1.25"/>`).join('')}</g></g>`;
  const pins=[...Array(13)].map((_,i)=>{const q=43+i*3.1;return `<path d="M${q} 217v44M${q-5} 0" /><path d="M39 ${q+177.5}h46"/>`}).join('');
  const vanes=[...Array(44)].map((_,i)=>`<path d="M20 0Q30 7 41 4" transform="rotate(${i*360/44})"/>`).join('');
  const arcs=[[-150,-25],[0,80],[105,185]].map(([a,z])=>{const p=(r,t)=>{t*=Math.PI/180;return (r*Math.cos(t)).toFixed(1)+' '+(r*Math.sin(t)).toFixed(1)};return `<path d="M${p(41,a)}A41 41 0 ${z-a>180?1:0} 1 ${p(41,z)}L${p(23,z-6)}A23 23 0 0 0 ${p(23,a+6)}Z"/>`}).join('');
  const bars=[2,1,3,1,1,2,1,3,2,1,1,3,1,2].reduce((o,w,i)=>{if(i%2===0)o.h+=`<rect x="${o.x}" y="-6" width="${w}" height="10"/>`;o.x+=w;return o},{x:-12,h:''}).h;
  const caps=[[16,84],[16,106],[16,212],[16,234]].map(([x,y])=>`<circle cx="${x}" cy="${y}" r="8.2" fill="url(#rOr)" stroke="#8d2204" stroke-width=".7"/>`).join('');
  el.innerHTML=`<defs>
    <linearGradient id="rSh" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#f0efed"/><stop offset=".5" stop-color="#c6c5c3"/><stop offset="1" stop-color="#8f8e8c"/></linearGradient>
    <linearGradient id="rOr" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#FF8A66"/><stop offset=".5" stop-color="#FF5B34"/><stop offset="1" stop-color="#D93911"/></linearGradient>
    <linearGradient id="rMe" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#fff"/><stop offset=".5" stop-color="#a9a8a6"/><stop offset="1" stop-color="#e3e2e0"/></linearGradient>
    <linearGradient id="rFr" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#fff" stop-opacity=".42"/><stop offset=".3" stop-color="#fff" stop-opacity=".1"/><stop offset=".62" stop-color="#fff" stop-opacity=".02"/><stop offset="1" stop-color="#fff" stop-opacity=".22"/></linearGradient>
    <pattern id="rHx" width="5" height="8.660" patternUnits="userSpaceOnUse"><rect width="5" height="8.660" fill="#5d5b59"/><g fill="#141414"><circle cx="2.500" cy="2.160" r="1.850"/><circle cx="0" cy="6.500" r="1.850"/><circle cx="5" cy="6.500" r="1.850"/></g></pattern>
    <pattern id="rTw" width="3" height="3" patternUnits="userSpaceOnUse" patternTransform="rotate(28)"><rect width="3" height="3" fill="#FF6A42"/><rect width="3" height="1.200" fill="#b32d0b"/><rect y="1.800" width="3" height=".5" fill="#ffc0aa"/></pattern>
    <filter id="rNo" x="0" y="0" width="100%" height="100%"><feTurbulence type="fractalNoise" baseFrequency=".45" numOctaves="2" seed="3"/><feColorMatrix values="0 0 0 0 1 0 0 0 0 1 0 0 0 0 1 2.400 0 0 0 -1.050"/></filter>
    <filter id="rDs" x="-20%" y="-20%" width="140%" height="140%"><feDropShadow dx="1" dy="2" stdDeviation="1.600" flood-opacity=".7"/></filter>
    <clipPath id="rCl"><rect x="6" y="6" width="188" height="314" rx="19"/></clipPath></defs>
  <rect width="200" height="326" rx="24" fill="url(#rSh)"/><rect x="4.500" y="4.500" width="191" height="317" rx="20.500" fill="#6f6d6b"/>
  <g clip-path="url(#rCl)"><rect width="200" height="326" fill="#1b1b1a"/>${traces}
    <rect width="27" height="326" fill="url(#rHx)"/><rect x="186" width="14" height="326" fill="url(#rHx)"/>
    <g fill="url(#rOr)" stroke="#8d2204" stroke-width=".7" filter="url(#rDs)"><rect x="6" y="30" width="22" height="40" rx="6"/><rect x="6" y="254" width="22" height="42" rx="6"/></g><g filter="url(#rDs)">${caps}<rect x="9" y="146" width="14" height="26" rx="7" fill="url(#rMe)"/><rect x="7" y="154" width="18" height="10" fill="url(#rTw)"/></g>
    <g filter="url(#rDs)"><rect x="62" y="30" width="42" height="42" rx="2" fill="#4a4948" stroke="#dddbd8" stroke-width="3.400"/><path d="M62 30l42 42M104 30l-42 42" stroke="#dddbd8" stroke-width="3.400"/></g>
    <g filter="url(#rDs)"><rect x="48" y="102" width="100" height="104" rx="9" fill="#1d1d1c" stroke="#8f8d8b" stroke-width="1.400"/></g>
    <g fill="#d6d4d1" font-family="Archivo,Arial,sans-serif" font-weight="700"><text x="56" y="120" font-size="10.500" letter-spacing="1.500">NOTA</text><text x="56" y="140" font-size="6.600" font-weight="500">Model N1-A</text><text x="56" y="150" font-size="6.600" font-weight="500">SN 01-0088</text><path d="M56 158h36v1.300h-36z"/><text x="56" y="172" font-size="6.600" font-weight="500">Li-ion 3.8 V</text><text x="56" y="182" font-size="6.600" font-weight="500">410 mAh</text><text x="56" y="192" font-size="6.600" font-weight="500">1.56 Wh</text></g>
    <g fill="none" stroke="url(#rTw)" stroke-width="15" stroke-linejoin="round" filter="url(#rDs)"><path d="M104 92V124Q104 134 112 142L124 154Q132 162 132 174V232"/><path d="M128 50H152Q164 50 164 62V156Q164 168 176 168H192"/></g>
    <g fill="url(#rOr)" stroke="#8d2204" stroke-width=".6" filter="url(#rDs)"><rect x="93" y="86" width="22" height="7" rx="1.500"/><rect x="122" y="39" width="7" height="22" rx="1.500"/><rect x="187" y="157" width="6" height="22" rx="1.500"/><rect x="46" y="18" width="10" height="16" rx="2"/><rect x="160" y="22" width="17" height="10" rx="2"/><rect x="166" y="204" width="10" height="16" rx="2"/></g>
    <g stroke="#ffb69f" stroke-width="1.500">${pins}</g><g filter="url(#rDs)"><rect x="42" y="219" width="40" height="40" rx="2" fill="url(#rOr)"/><rect x="45.500" y="222.500" width="33" height="33" rx="2" fill="none" stroke="#fff" stroke-opacity=".4" stroke-width=".7"/></g>
    <g fill="#fff" font-family="Archivo,Arial,sans-serif" font-weight="600" font-size="8" text-anchor="middle"><text x="62" y="237">N1-A</text><text x="62" y="249">3B</text></g>
    <g transform="translate(136 268)"><circle r="46" fill="url(#rHx)" stroke="#8f8d8b"/><g fill="url(#rMe)" filter="url(#rDs)">${arcs}</g><g fill="none" stroke="#6d6b69" stroke-width=".6" opacity=".7">${vanes}</g><circle r="17" fill="#4a4948" stroke="#8f8d8b" stroke-width=".8"/><g fill="#f2f0ec">${bars}<text y="11" font-size="5" text-anchor="middle" font-family="Archivo,Arial,sans-serif">Qi2</text></g></g>
    <rect width="200" height="326" fill="#c9c7c4" opacity=".13"/><rect width="200" height="326" filter="url(#rNo)" opacity=".16"/><rect width="200" height="326" fill="url(#rFr)"/>
  </g><rect x="6.500" y="6.500" width="187" height="313" rx="18.500" fill="none" stroke="#fff" stroke-opacity=".5"/><rect x=".7" y=".7" width="198.600" height="324.600" rx="23.400" fill="none" stroke="#fff" stroke-opacity=".7"/>`})();

/* ---------- seven-segment ---------- */
const SEG={0:'abcdef',1:'bc',2:'abged',3:'abgcd',4:'fgbc',5:'afgcd',6:'afgedc',7:'abc',8:'abcdefg',9:'abcdfg','-':'g',' ':''};
const hS=(x,y,l,t)=>`${x},${y+t/2} ${x+t/2},${y} ${x+l-t/2},${y} ${x+l},${y+t/2} ${x+l-t/2},${y+t} ${x+t/2},${y+t}`;
const vS=(x,y,l,t)=>`${x+t/2},${y} ${x+t},${y+t/2} ${x+t},${y+l-t/2} ${x+t/2},${y+l} ${x},${y+l-t/2} ${x},${y+t/2}`;
const T=7,segs={a:hS(5,0,34,T),g:hS(5,33,34,T),d:hS(5,66,34,T),f:vS(0,4,32,T),b:vS(37,4,32,T),e:vS(0,37,32,T),c:vS(37,37,32,T)};
function buildSeg(svg,colon){
  const xs=colon?[0,52,122,174]:[0,58,116,174];let h='';
  xs.forEach((x,i)=>{h+=`<g transform="translate(${x} 0) skewX(-7)">`;for(const k in segs)h+=`<polygon data-d="${i}" data-s="${k}" points="${segs[k]}"/>`;h+='</g>'});
  if(colon)h+=`<circle data-colon cx="110" cy="20" r="4.2"/><circle data-colon cx="106" cy="52" r="4.2"/>`;
  svg.innerHTML=h;
}
function setSeg(svg,str,on='#F2F0EC',off='#333231'){
  str=String(str).padStart(4,' ').slice(-4);
  for(let i=0;i<4;i++){const s=SEG[str[i]]||'';svg.querySelectorAll(`[data-d="${i}"]`).forEach(p=>p.setAttribute('fill',s.includes(p.dataset.s)?on:off))}
}
const dsvg=$('[data-digits]');buildSeg(dsvg,true);
function colon(on){dsvg.querySelectorAll('[data-colon]').forEach(c=>c.setAttribute('fill',on?'#F2F0EC':'#333231'))}

$$('.mx').forEach(m=>{for(let i=0;i<12;i++)m.appendChild(document.createElement('i'))});
const mxs=$$('.mx'),pieQ=$$('[data-pie] i');

/* ---------- state ---------- */
const MODES=['Listen','Recall','Translate','Quiet'];
const S={mode:0,mic:true,state:'idle',t0:0,turn:[0,0,0,0],vol:.4};
const SCRIPTS=[
  [["When did the dentist move my appointment to?","Thursday 3:40 PM. Dr. Okafor's office called at 10:12 this morning and moved it from Tuesday."],
   ["Remember where I parked.","Saved: level P3, bay 118, next to the blue stairwell."]],
  [["What did Maya say about the venue?","She prefers the warehouse on 5th. It holds 140 and is free June 14. She said this yesterday at 4:05 PM."],
   ["Summarize this morning's stand-up.","Three points: launch moves to the 28th, Jon owns QA, and the design review is Friday."]],
  [["Translate what he just said.","「会議は三時に始まります。」 means \"The meeting starts at three.\""]],
  [["","Quiet mode. Nothing is being heard. Turn the crown to Listen to ask again."]]
];

/* ---------- readout ---------- */
const ro=document.querySelector('[data-readout]');
let typeTimer=null;
const esc=s=>s.replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));
function readout(you,nota,typing){
  clearInterval(typeTimer);
  const youRow=you?`<div class="r"><span class="who">You</span><span class="t">${esc(you)}</span></div>`:'';
  ro.innerHTML=youRow+`<div class="r"><span class="who n">Nota</span><span class="t" data-t></span></div>`;
  const t=ro.querySelector('[data-t]');
  if(!typing||reduce){t.textContent=nota;return}
  let i=0;typeTimer=setInterval(()=>{i+=2;t.textContent=nota.slice(0,i);if(i>=nota.length){clearInterval(typeTimer);t.insertAdjacentHTML('beforeend',' <span class="caret"></span>')}},22);
}
function idleReadout(){
  if(!S.mic){readout('','The microphones are disconnected. Slide the switch on top to reconnect them.');return}
  const hints=['Hold ASK and ask about anything you heard nearby.','Hold ASK to search the last 90 days.','Hold ASK while someone speaks to translate them.','Quiet mode. The key is disabled until you turn the crown.'];
  readout('',hints[S.mode]);
}

/* ---------- audio ---------- */
let ac;
function audio(){if(ac){if(ac.state==='suspended')ac.resume();return ac}try{ac=new (window.AudioContext||window.webkitAudioContext)()}catch(e){}return ac}
function tone(f,dur,vol,delay=0,type='sine'){if(!ac||S.vol<.02)return;vol*=S.vol*2.5;const t=ac.currentTime+delay,o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+.008);g.gain.exponentialRampToValueAtTime(.0001,t+dur);o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+dur+.02)}
const sOpen=()=>{tone(880,.18,.08);tone(1318.5,.3,.07,.07)};
const sClose=()=>{tone(1318.5,.14,.06);tone(988,.26,.06,.06)};
const sTick=()=>tone(3400,.02,.05,0,'square');
const sDone=()=>{tone(1567.98,.5,.05);tone(2093,.6,.035,.09)};

/* ---------- display ---------- */
function clock(){const d=new Date();let h=d.getHours()%12||12;return String(h).padStart(2,' ')+String(d.getMinutes()).padStart(2,'0')}
function render(){
  $('[data-word]').textContent=S.mic?MODES[S.mode]:'Mic off';
  $$('[data-card]').forEach(c=>c.classList.toggle('on',+c.dataset.card===S.mode));
  $$('[data-mled]').forEach(l=>l.classList.toggle('on',+l.dataset.mled===S.mode&&S.mic));
  $('[data-micicon]').classList.toggle('on',S.mic&&S.state==='listen');
  dev.classList.toggle('micoff',!S.mic);
  dev.dataset.st=!S.mic?'off':S.state==='listen'?(S.mode===2?'blue':'orange'):(S.saving&&(S.state==='think'||S.state==='answer')?'pink':'white');
  const stu=document.querySelector('[data-studio]');if(stu)stu.classList.toggle('live',S.state==='listen');
  const st={idle:S.mode===3?'Key disabled':'Hold to ask',listen:'Listening',think:'Thinking',answer:'Answer below'}[S.state];
  $('[data-status]').textContent=S.mic?st:'Slide the top switch';
  if(S.state!=='think')pieQ.forEach(q=>q.classList.remove('on'));
}
let booting=true;
function tickDisplay(){
  if(booting)return;
  if(S.state==='listen'){const s=Math.floor((performance.now()-S.t0)/1000);setSeg(dsvg,' 0'+String(Math.min(59,s)).padStart(2,'0'));colon(true)}
  else{setSeg(dsvg,clock());colon(Math.floor(Date.now()/1000)%2===0)}
}
setInterval(tickDisplay,250);

/* ---------- interaction ---------- */
let thinkTimer,pieI=0;
function startAsk(){
  audio();
  if(!S.mic){tone(220,.12,.06);readout('','The microphones are disconnected. Slide the switch on top to reconnect them.');return}
  if(S.state==='think'||S.state==='listen')return;
  if(S.mode===3){tone(330,.1,.05);readout('',SCRIPTS[3][0][1]);return}
  S.state='listen';S.t0=performance.now();sOpen();render();tickDisplay();
  readout('','Listening…');
}
function endAsk(){
  if(S.state!=='listen')return;
  sClose();S.state='think';render();
  const list=SCRIPTS[S.mode],sc=list[S.turn[S.mode]++%list.length];S.saving=/^Remember/.test(sc[0]);render();
  readout(sc[0],'…',false);
  let n=0;clearInterval(thinkTimer);
  thinkTimer=setInterval(()=>{pieQ.forEach((q,i)=>q.classList.toggle('on',i===pieI%4));pieI++;if(++n>7){clearInterval(thinkTimer);S.state='answer';render();sDone();readout(sc[0],sc[1],true);setTimeout(()=>{if(S.state==='answer'){S.state='idle';render()}},5200)}},110);
}
const ask=$('[data-ask]');
ask.addEventListener('pointerdown',e=>{e.preventDefault();try{ask.setPointerCapture(e.pointerId)}catch(_){}ask.classList.add('down');startAsk()});
['pointerup','pointercancel'].forEach(ev=>ask.addEventListener(ev,()=>{ask.classList.remove('down');endAsk()}));
ask.addEventListener('keydown',e=>{if((e.key===' '||e.key==='Enter')){e.preventDefault();e.stopPropagation();if(!e.repeat){ask.classList.add('down');startAsk()}}});
ask.addEventListener('keyup',e=>{if(e.key===' '||e.key==='Enter'){e.preventDefault();e.stopPropagation();ask.classList.remove('down');endAsk()}});

/* crown */
const crown=$('[data-crown]');const ANG=[-67.5,-22.5,22.5,67.5];
let rotNow=ANG[0],rotRaf;
function turnTo(a){cancelAnimationFrame(rotRaf);if(reduce){rotNow=a;drawKnob(crown,a);return}
  const from=rotNow,t0=performance.now();(function f(t){const k=Math.min(1,Math.max(0,(t-t0)/220)),e=1+2.2*Math.pow(k-1,3)+1.2*Math.pow(k-1,2);rotNow=from+(a-from)*e;drawKnob(crown,rotNow);if(k<1)rotRaf=requestAnimationFrame(f)})(t0)}
function setMode(m,silent){
  m=Math.max(0,Math.min(3,m));if(m===S.mode&&!silent)return;S.mode=m;
  turnTo(ANG[m]);crown.setAttribute('aria-valuenow',m);crown.setAttribute('aria-valuetext',MODES[m]);
  if(!silent){audio();sTick()}
  if(S.state==='listen'||S.state==='answer'||S.state==='idle'){S.state='idle';render();idleReadout()}else render();
}
let cx0=null,cm0=0,moved=false;
crown.addEventListener('pointerdown',e=>{audio();try{crown.setPointerCapture(e.pointerId)}catch(_){}cx0={x:e.clientX,y:e.clientY};cm0=S.mode;moved=false});
crown.addEventListener('pointermove',e=>{if(!cx0)return;const d=(e.clientX-cx0.x)-(e.clientY-cx0.y);const m=Math.max(0,Math.min(3,cm0+Math.round(d/40)));if(m!==cm0)moved=true;setMode(m)});
crown.addEventListener('pointerup',()=>{if(cx0&&!moved)setMode((S.mode+1)%4);cx0=null});
crown.addEventListener('keydown',e=>{const d={ArrowUp:1,ArrowRight:1,ArrowDown:-1,ArrowLeft:-1}[e.key];if(d){e.preventDefault();e.stopPropagation();setMode(S.mode+d)}});
crown.addEventListener('wheel',e=>{e.preventDefault();if(Math.abs(e.deltaY)<4)return;setMode(S.mode+(e.deltaY>0?1:-1))},{passive:false});

$$('[data-step]').forEach(b=>b.addEventListener('click',()=>setMode(S.mode+ +b.dataset.step)));

/* volume slide */
const vol=$('[data-vol]');
function setVol(v){S.vol=Math.max(0,Math.min(1,v));vol.style.setProperty('--p',S.vol);vol.setAttribute('aria-valuenow',Math.round(S.vol*100))}
function volAt(e){const r=vol.getBoundingClientRect(),c=r.width*.31;setVol((e.clientX-r.left-c/2)/(r.width-c))}
vol.addEventListener('pointerdown',e=>{audio();try{vol.setPointerCapture(e.pointerId)}catch(_){}volAt(e);vol.classList.add('drag')});
vol.addEventListener('pointermove',e=>{if(vol.classList.contains('drag'))volAt(e)});
['pointerup','pointercancel'].forEach(n=>vol.addEventListener(n,()=>{if(vol.classList.contains('drag')){vol.classList.remove('drag');tone(880,.14,.07)}}));
vol.addEventListener('keydown',e=>{const d={ArrowUp:.1,ArrowRight:.1,ArrowDown:-.1,ArrowLeft:-.1}[e.key];if(d){e.preventDefault();e.stopPropagation();audio();setVol(S.vol+d);tone(880,.1,.07)}});

/* privacy switch */
const sw=$('[data-privacy]');
function toggleMic(){audio();S.mic=!S.mic;sw.setAttribute('aria-checked',String(S.mic));sw.style.setProperty('--p',S.mic?1:0);tone(S.mic?660:330,.08,.06,0,'triangle');if(S.state==='listen')S.state='idle';render();idleReadout()}
sw.addEventListener('click',toggleMic);

/* page keyboard */
let spaceDown=false;
document.addEventListener('keydown',e=>{
  if(e.metaKey||e.ctrlKey||e.altKey)return;
  const inCtl=e.target.closest&&e.target.closest('button,a,[role=slider],input');
  if(e.key===' '&&!inCtl){e.preventDefault();if(!spaceDown){spaceDown=true;ask.classList.add('down');startAsk()}}
  else if((e.key==='ArrowRight'||e.key==='ArrowLeft')&&!inCtl){setMode(S.mode+(e.key==='ArrowRight'?1:-1))}
  else if((e.key==='m'||e.key==='M')&&!e.repeat&&!e.target.closest('input')){toggleMic()}
});
document.addEventListener('keyup',e=>{if(e.key===' '&&spaceDown){spaceDown=false;ask.classList.remove('down');endAsk()}});

/* LCD ambient: sine + level matrices */
const cv=$('.sinus'),cx=cv.getContext('2d');let ph=0,lastLv=0;
function frame(t){
  const w=cv.clientWidth,h=cv.clientHeight,dpr=Math.min(2,devicePixelRatio||1);
  if(w&&cv.width!==Math.round(w*dpr)){cv.width=Math.round(w*dpr);cv.height=Math.round(h*dpr)}
  cx.setTransform(dpr,0,0,dpr,0,0);cx.clearRect(0,0,w,h);
  const live=S.state==='listen',amp=live?.3:.16;
  cx.lineWidth=1;cx.strokeStyle=live?'rgba(255,91,52,.24)':'rgba(255,255,255,.06)';
  for(let k=0;k<2;k++){cx.beginPath();for(let x=0;x<=w;x+=3){const y=h*.5+Math.sin(x/w*Math.PI*(live?6:3)+ph+k*1.7)*h*amp*(k?.55:1)*(live?(.6+.4*Math.sin(t/180+x/40)):1);x?cx.lineTo(x,y):cx.moveTo(x,y)}cx.stroke()}
  ph+=live?.12:.012;
  if(t-lastLv>90){lastLv=t;mxs.forEach((m,mi)=>{const lv=live?1+Math.floor(Math.random()*4):(S.state==='think'?(mi===pieI%4?3:0):0);[...m.children].forEach((d,i)=>d.classList.toggle('on',Math.floor(i/3)>=4-lv))})}
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);

/* boot sequence */
function finishBoot(){booting=false;setMode(0,true);tickDisplay();idleReadout()}
if(reduce)finishBoot();
else{
  setSeg(dsvg,'8888');colon(true);$('[data-word]').textContent='Nota';$('[data-status]').textContent='Waking';
  dev.dataset.st='white';$$('[data-mled]').forEach(l=>l.classList.add('on'));$$('[data-card]').forEach(c=>c.classList.add('on'));
  setTimeout(finishBoot,1100);
}

/* ---------- ledger ---------- */
const big={};
document.querySelectorAll('[data-big]').forEach(s=>{buildSeg(s,false);big[s.dataset.big]=s});
let words=1284;const notes=37;
function ledger(){setSeg(big.words,String(words%10000),'#F2F0EC','#2c2b2a');setSeg(big.notes,String(notes),'#EC2B63','#2c2b2a');setSeg(big.bytes,'0','#FF5B34','#2c2b2a')}
ledger();
setInterval(()=>{if(S.state==='listen'){words+=1+Math.floor(Math.random()*2);ledger()}},260);

/* ---------- macros: clones of the live device ---------- */
const macros=[...document.querySelectorAll('[data-macro]')];
function makeClones(){
  macros.forEach(m=>{if(m._c)m._c.remove();const c=dev.cloneNode(true);c.removeAttribute('id');c.setAttribute('aria-hidden','true');c.setAttribute('inert','');c.querySelectorAll('canvas').forEach(x=>x.remove());m.prepend(c);m._c=c});
  layoutMacros();
}
function layoutMacros(){
  macros.forEach(m=>{const c=m._c;if(!c)return;const z=+m.dataset.zoom,W=m.clientWidth,H=m.clientHeight;
    c.style.transform='none';c.style.width=(W*z)+'px';
    const t=c.querySelector(m.dataset.macro);if(!t)return;
    const cr=c.getBoundingClientRect(),tr=t.getBoundingClientRect();
    c.style.transform=`translate(${W/2-(tr.left-cr.left+tr.width/2)}px,${H/2-(tr.top-cr.top+tr.height/2)}px)`});
}
makeClones();setTimeout(makeClones,reduce?0:1250);
addEventListener('resize',layoutMacros);
if(document.fonts&&document.fonts.ready)document.fonts.ready.then(layoutMacros);

/* ---------- studio: tilt + callout leaders ---------- */
const studio=document.querySelector('[data-studio]'),unit=document.querySelector('[data-unit]'),lsvg=document.querySelector('[data-leaders]');
const cos=[...studio.querySelectorAll('.co')];
studio.addEventListener('pointermove',e=>{if(e.pointerType!=='mouse'||reduce)return;const r=studio.getBoundingClientRect();const px=(e.clientX-r.left)/r.width-.5,py=(e.clientY-r.top)/r.height-.5;
  unit.style.setProperty('--ry',(px*5).toFixed(2)+'deg');unit.style.setProperty('--rx',(-py*4).toFixed(2)+'deg');dev.style.setProperty('--mx',(50+px*90)+'%');dev.style.setProperty('--my',(28+py*70)+'%')});
studio.addEventListener('pointerleave',()=>{unit.style.setProperty('--ry','0deg');unit.style.setProperty('--rx','0deg');dev.style.removeProperty('--mx');dev.style.removeProperty('--my')});
function layoutLeaders(){
  if(!cos.length||getComputedStyle(cos[0]).display==='none'){lsvg.innerHTML='';return}
  const saved=unit.style.transform;unit.style.transition='none';unit.style.transform='none';
  const sr=studio.getBoundingClientRect();lsvg.setAttribute('viewBox',`0 0 ${sr.width} ${sr.height}`);let h='';
  ['l','r'].forEach(side=>{
    const items=cos.filter(c=>c.dataset.side===side).map(c=>{const t=dev.querySelector(c.dataset.t);const r=t.getBoundingClientRect();return{c,x:r.left-sr.left+r.width*+c.dataset.fx,y:r.top-sr.top+r.height*+c.dataset.fy}}).sort((a,b)=>a.y-b.y);
    let minY=80;
    items.forEach(it=>{
      const top=Math.max(minY,it.y-24);it.c.style.top=top+'px';minY=top+it.c.offsetHeight+22;
      const cr=it.c.getBoundingClientRect();const ay=top+(it.c.querySelector('b').offsetTop)+10;
      const ax=side==='l'?cr.right-sr.left+16:cr.left-sr.left-16;
      const ex=side==='l'?Math.min(ax+36,it.x-14):Math.max(ax-36,it.x+14);
      h+=`<path d="M${ax.toFixed(1)} ${ay.toFixed(1)} H${ex.toFixed(1)} L${it.x.toFixed(1)} ${it.y.toFixed(1)}"/><circle cx="${it.x.toFixed(1)}" cy="${it.y.toFixed(1)}" r="7" fill="none" stroke="rgba(242,240,236,.4)"/><circle cx="${it.x.toFixed(1)}" cy="${it.y.toFixed(1)}" r="2.6" fill="#FF5B34"/><circle cx="${ax.toFixed(1)}" cy="${ay.toFixed(1)}" r="1.8" fill="rgba(242,240,236,.6)"/>`;
    });
  });
  lsvg.innerHTML=h;unit.style.transform=saved;requestAnimationFrame(()=>unit.style.transition='');
}
layoutLeaders();addEventListener('resize',layoutLeaders);setTimeout(layoutLeaders,1300);
if(document.fonts&&document.fonts.ready)document.fonts.ready.then(layoutLeaders);

/* ---------- mode tiles ---------- */
document.querySelectorAll('[data-gen]').forEach(g=>{const k=g.dataset.gen;let h='';
  if(k==='quiet')h='<circle cx="50" cy="70" r="23" fill="none" stroke="#4a4948" stroke-width="1.4"/><circle class="q" cx="50" cy="70" r="5"/>';
  else for(let r=0;r<9;r++)for(let c=0;c<9;c++){const x=10+c*10,y=15+r*10;if(r<1||(x>54&&y<45)||(c<3&&r<1))continue;
    h+=k==='dots'?`<circle class="d" cx="${x}" cy="${y}" r="3.3" style="--i:${Math.round(Math.hypot(c-4,r-5)*3)}"/>`:`<rect class="g" x="${x-4}" y="${y-4}" width="8" height="8" rx="2" style="--i:${r*9+c}"/>`}
  g.insertAdjacentHTML('beforeend',h)});

/* ---------- finishes ---------- */
const names={orange:'Signal',white:'Chalk',dark:'Graphite'};
document.querySelectorAll('[data-way]').forEach(b=>b.addEventListener('click',()=>{
  document.querySelectorAll('[data-way]').forEach(x=>x.setAttribute('aria-pressed',x===b?'true':'false'));
  const w=b.dataset.way;
  [dev,...macros.map(m=>m._c)].forEach(k=>{if(k)k.dataset.fin=w});
  document.querySelector('[data-reserve]').textContent='Reserve in '+names[w];
  document.querySelector('[data-note]').textContent='The device above now has the '+names[w]+' finish.';
}));
document.querySelector('[data-reserve]').addEventListener('click',()=>{
  const w=document.querySelector('[data-way][aria-pressed="true"]').dataset.way;
  document.querySelector('[data-note]').textContent='This is a concept page, so reservations aren’t open. Your pick: NOTA One '+names[w]+'.';
});
})();
</script>
</body>
</html>
```
