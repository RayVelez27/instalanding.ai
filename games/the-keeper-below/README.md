# The Keeper Below · game

Exploration game · Canvas 2D raycaster with per-pixel lantern and torch light · pixel-art sprites · procedural Web Audio · no libraries · one HTML file

A quiet pixel-art descent in a raycast 3D dungeon: walk a caped wanderer with a swinging lantern down through torchlit stone halls, gather the embers glowing in the dark, and reach the old skull that keeps the bottom, whose words change with how many embers you carried, with a minimap of where you've been and your time kept.

![The Keeper Below](preview.jpg)

**Play it:** [instalanding.ai/games/the-keeper-below](https://instalanding.ai/games/the-keeper-below) — or open `index.html` from disk. Art, sound and every control are in the file.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The game: one file, every asset inlined, opens from disk (86 KB). |

## Controls

| Control | What it does |
| --- | --- |
| W ↑ · S ↓ | Walk forward, and step back |
| A D · ← → | Turn; click the game for mouse look |
| Q · E | Strafe left and right |
| SHIFT | Run |
| M | Show or hide the map of the halls you've seen |
| EMBERS | Walk into them to pick them up: 11 in all, and the keeper notices how many you bring |
| SPACE · ENTER · CLICK | Read on through the keeper's words; on touch, use the pad and drag to turn |

## Tags

game, exploration, dungeon, pixel art, raycaster, 3d, story, dark, moody.

## Built on

- The wanderer, the skull, its hands and the floating platform are pixel art inlined in the file; walls, floors, embers and braziers are generated in code.
- The drone, footsteps and chimes are synthesised with Web Audio.
