# Fetch Run · game

Arcade driving game · Decoded Rive scene and cars · Canvas 2D · inline MP3 and Web Audio · no libraries · one HTML file

A cheerful top-down arcade drive down a painted forest road: steer a purple car with a dog hanging out of the window, scoop up the tennis balls it spots, chase golden ones and streak multipliers, and dodge the oncoming traffic across rounds that get faster, with three paw-print lives and your best score kept.

![Fetch Run](preview.jpg)

**Play it:** [instalanding.ai/games/fetch-run](https://instalanding.ai/games/fetch-run) — or open `index.html` from disk. Art, sound and every control are in the file.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The game: one file, every asset inlined, opens from disk (3944 KB). |

## Controls

| Control | What it does |
| --- | --- |
| ↑ ↓ · MOUSE · DRAG | Steer across the road |
| → · SPACE · CLICK | Floor it; ← brakes |
| TENNIS BALLS | Grab them: every 5 in a row ups your multiplier, golden balls are worth more, and a round with none missed is a perfect fetch |
| ONCOMING CARS | Dodge them: three bumps and you're out |
| SOUND BUTTON | Mute or unmute, bottom right |

## Tags

game, arcade, driving, dog, top-down, cute, colorful.

## Built on

- The forest road, the cars and the dog are a Rive file decoded and drawn by a small Canvas 2D runtime in the file; no Rive runtime.
- The ambient loop, the crash and the pass-by recordings are inline MP3, each pass-by timed to peak as the car meets yours; the ball chirps and the woof are synthesised with Web Audio.
