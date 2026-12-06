# 8-Bit Rainforest 🌧️🌳

A rainy rainforest in 8-bit art style, built with [Three.js](https://threejs.org/). No build step — it's a single `index.html` (vanilla JS, no React).

## Features

- **True 8-bit rendering** — the scene renders at 1/4 resolution and is upscaled with nearest-neighbor (`image-rendering: pixelated`)
- **Procedural blocky forest** — stacked-box trees with hanging moss, snapped to 90° rotations
- **Instanced terrain** — 2,100+ grass tiles with randomized heights and shades
- **1,500 rain streaks** rendered as 1px lines with wind slant
- **Falling leaves** — instanced leaf cubes that tumble in quantized 90° steps
- **Lightning storms** — jagged procedural bolts with double-strobe sky flashes
- **Thunder audio** — synthesized with WebAudio (procedural noise bursts + rumble), delayed after each strike based on distance; looping rain ambience
- **First-person walk mode** — WASD + mouse look (pointer lock) with head bob
- **Day/night toggle** — smooth palette crossfade of sky, fog, lights, and rain
- **Drifting fog banks** + storm fog
- **CRT vibes** — scanlines, vignette, and the *Press Start 2P* font

## Controls

| Key | Action |
|---|---|
| `V` | Toggle orbit camera / first-person walk |
| `W A S D` | Move (walk mode) — hold `Shift` to run |
| `← → ↑ ↓` | Look around |
| Mouse | Look (walk mode, click to lock pointer) |
| `N` | Toggle day / night |
| `M` | Mute / unmute audio |

Audio starts on the first key press or click (browser autoplay rules).

## Run it

```bash
# any static server works — do NOT double-click index.html
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Troubleshooting: black screen with only text?

The text overlay is plain HTML; the 3D scene requires the game script to load. If you see a black screen:

1. **You opened `index.html` via `file://`** — Chrome/Edge block ES modules from the filesystem. You **must** serve it over HTTP (see "Run it" above). The page will now show an on-screen error saying so.
2. **No internet / CDN blocked** — Three.js loads from `unpkg.com` with a `cdn.jsdelivr.net` fallback. If both are unreachable, an on-screen error explains it (check the browser console for details).
3. **No WebGL** — very old browsers / disabled hardware acceleration will show a "WEBGL UNAVAILABLE" message.

## Tune it

All the knobs live near the top of the script in `index.html`:

| Constant | What it does |
|---|---|
| `PIXEL` | Size of each chunky pixel (higher = more retro) |
| `C` / `P` | Quantized color palettes (night & day) |
| `RAIN_N` | Number of rain streaks |
| `LEAF_N` | Number of falling leaves |
| `SIZE` | Terrain grid size |
| `nextBolt` timing | Storm frequency |