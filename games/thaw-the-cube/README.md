# Thaw the Cube · game

3D puzzle game · WebGL2 ray-traced ice (refraction, Fresnel, glints) · embedded GLB model in a BVH · Web Audio · no libraries · one HTML file

A ray-traced puzzle against the clock: Pipit, a round tangerine bird, is frozen in a block of glassy ice, and you turn the cube so the sun rays melt every face three times, keeping fully melted faces away from the sun and blocking the frost, across levels that get faster, with three lives and your best score kept.

![Thaw the Cube](preview.jpg)

**Play it:** [instalanding.ai/games/thaw-the-cube](https://instalanding.ai/games/thaw-the-cube) — or open `index.html` from disk. Art, sound and every control are in the file.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The game: one file, every asset inlined, opens from disk (2714 KB). |

## Controls

| Control | What it does |
| --- | --- |
| DRAG · SWIPE | Turn the cube freely |
| ← ↑ → ↓ · WASD | Turn the cube a quarter turn |
| Q · E | Roll it a quarter turn |
| ☀ SUN RAYS | Each ray melts the face it hits: melt all six faces 3 times to free Pipit; a fully melted face lets the sun through and scorches Pipit |
| ❄ FROST | Refreezes the face it hits, from level 2; block it with a face that's still frozen |
| P · M | Pause, and mute |

## Tags

game, puzzle, 3d, ray tracing, webgl, ice, character, dark.

## Built on

- Pipit is an original character, built for this game as a procedural 3D model with painted textures, in place of the third-party character in the source.
- The ice, the sun rays and the glints are ray traced in a WebGL2 fragment shader; the sounds are synthesised with Web Audio.
