# Night House: Orb Hunt · game

Exploration game · HTML + CSS 3D transforms · decoded Rive character on WebGL · procedural walk cycle · no libraries · one HTML file

A cosy night-time explore in a cutaway CSS 3D house: walk a rigged cartoon hero through the living room, kitchen, bedroom and garden, with a follow camera that tilts toward your pointer, fireflies, a glowing pool and lamps, and eight floating orbs to find.

![Night House: Orb Hunt](preview.jpg)

**Play it:** [instalanding.ai/games/night-house](https://instalanding.ai/games/night-house) — or open `index.html` from disk. Art, sound and every control are in the file.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The game: one file, every asset inlined, opens from disk (550 KB). |

## Controls

| Control | What it does |
| --- | --- |
| WASD · ← ↑ → ↓ | Walk, relative to the camera |
| CLICK · TAP | Walk to that spot on the floor; a ring marks where you are heading |
| SCROLL · + − | Zoom in and out, also the zoom panel in the corner; 0 resets |
| MOUSE | The camera follows you and tilts toward the pointer |
| 8 ORBS | Find every glowing orb around the house and garden; trees and lamps fade when you walk behind them |

## Tags

game, explore, isometric, css 3d, character, dark, cosy.

## Built on

- The house grows out of Ricardo Oliva Alonso's pure-CSS 3D room (CodePen, MIT).
- The character is a rigged 2D figure decoded from a Rive file and drawn by a small WebGL renderer in the file; no Rive runtime.
- The wall prints and the TV picture are original inline SVG.
