# 8-Bit Rainforest 🌧️🌳

A rainy rainforest in 8-bit art style, built with [Three.js](https://threejs.org/). No build step — it's a single `index.html`.

## Features

- **True 8-bit rendering** — the scene renders at 1/4 resolution and is upscaled with nearest-neighbor (`image-rendering: pixelated`)
- **Procedural blocky forest** — stacked-box trees with hanging moss, snapped to 90° rotations
- **Instanced terrain** — 2,100 grass tiles with randomized heights and shades
- **1,500 rain streaks** rendered as 1px lines with wind slant
- **Lightning storms** — jagged procedural bolts with double-strobe sky flashes
- **Drifting fog banks** + exponential storm fog
- **CRT vibes** — scanlines, vignette, and the *Press Start 2P* font

## Run it

```bash
# any static server works
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Tune it

All the knobs live at the top of the script in `index.html`:

| Constant | What it does |
|---|---|
| `PIXEL` | Size of each chunky pixel (higher = more retro) |
| `C` | Quantized color palette |
| `RAIN_N` | Number of rain streaks |
| `SIZE` | Terrain grid size |
| `nextBolt` timing | Storm frequency |
