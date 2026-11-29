# Studio Console Dashboard · product

Web app UI · HTML + CSS + Canvas · no libraries · one HTML file

A soft, light studio console for listening back to masters: a dark waveform deck with a draggable playhead, live peak, loudness and listening-time cards with sparklines, a tactile transport, a big volume knob, three tone knobs over a live spectrum, stereo level meters and a filterable queue.

![Studio Console Dashboard](preview.jpg)

**Use it:** [instalanding.ai/products/studio-dashboard](https://instalanding.ai/products/studio-dashboard) — or open `index.html` from disk. Every control works.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The product: one file, every asset inlined, opens from disk. |

## Controls

| Control | What it does |
| --- | --- |
| PLAY · PAUSE · STOP | Runs the track: the playhead sweeps the waveform, the meters, spectrum and live cards move with it; Space plays and pauses |
| PREVIOUS · NEXT | Steps through the queue with a scrambled title change; a track that ends rolls into the next |
| WAVEFORM | Click or drag to seek; with it focused, the arrow keys jump five seconds |
| VOLUME KNOB | Drag, scroll or use the arrow keys; the meters and live cards follow the level |
| LOW · MID · HIGH | Tone knobs from −12 to +12 dB that reshape the spectrum; the reset key sets all three back to flat |
| QUEUE | Click a track to load it, or the playing one to pause; the filter narrows the queue by title or artist |

## Tags

dashboard, audio, music, neumorphic, light, interactive.

## Built on

- Studio Console is a fictional product.
- This copy ships silent: the original embedded three songs, which are not included. Each track keeps its title, artist credit, length and waveform, measured from the original, and plays on a silent clock.
- Inter Tight, under the SIL Open Font License.
