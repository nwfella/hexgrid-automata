# ⬡ HexGrid Automata — Multi-Faction Cellular Automaton on a Hexagonal Grid

> 🕹️ **[Play it live →](https://nwfella.github.io/hexgrid-automata/)**

A visually striking, multi-color variant of Conway's Game of Life — mapped to a **hexagonal grid** where up to 5 colored factions compete for survival. Play it as a **zen sandbox** with tweakable rules, or try the **puzzle mode** with limited seeds and specific objectives.

## Features

- 🔷 **Hexagonal grid** — pointy-top odd-r offset rendering with ~24px hexagons; neighbor lookups with parity-aware offsets
- 🎨 **5-color factions** — cyan, red, gold, purple, green — each births, survives, and converts independently
- 🧬 **Tweakable rules** — survival range (min/max), birth range (min/max), faction conversion toggle, border wrapping toggle
- 🌿 **Zen Sandbox** — infinite canvas, paint seeds freely, watch emergent behavior unfold
- 🧩 **Puzzle Mode** — 6 challenges with limited seeds, real-time progress tracking, and celebration on solve
- ✨ **Birth flash effects** — new cells glow and pulse on spawn, with shadow-blur animations
- 📱 **Mobile friendly** — pointer events for drag painting on desktop and touch devices
- ⌨️ **Keyboard shortcuts** — Space (play/pause), Enter (step), R (rules panel), 1–5 (color select)
- 🎛️ **Speed control** — slider from 30ms to 270ms per generation

## How to Play

| Action | Desktop | Mobile |
|--------|---------|--------|
| **Place seed** | Click/drag on hex | Tap or drag |
| **Erase** | Right-click drag | — |
| **Play/Pause** | Space or ▶ button | Tap ▶ |
| **Step** | Enter or ⏭ button | Tap ⏭ |
| **Color pick** | 1–5 keys or palette | Tap swatch |
| **Rules** | R or ⚙ button | Tap ⚙ |

**Sandbox mode:** The canvas is yours. Place colored seeds, press play, and watch them grow, compete, and self-organize. Tweak the rules to get different emergent behaviors (try birth 2/4 for wider blooms, or turn off conversion for peaceful coexistence).

**Puzzle mode:** Each puzzle has a specific goal (survive N generations, reach a population target, maintain multi-color balance) and a limited number of starting seeds. Click the puzzle title to cycle to the next one.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Rendering** | Canvas 2D API — hexagon path geometry, shadow-blur glow effects |
| **Grid** | Flat 2D arrays with odd-r offset neighbor computation |
| **Simulation** | Double-buffered cellular automaton with faction-aware birth/conviction |
| **Input** | Pointer Events API (unified mouse + touch) |
| **Deployment** | GitHub Pages — single-file static HTML |

## The Hexagonal Math

The hardest part of a hexagonal grid is getting the coordinate system right. This implementation uses **odd-r offset coordinates** (pointy-top hexagons, odd rows shifted right by half a hex):

```
Even row:  ○──○──○──○──○
Odd row:    ○──○──○──○──○
Even row:  ○──○──○──○──○
```

Each hexagon has **6 neighbors** with parity-dependent offset tables:

```
Even row neighbors: [E, NE, NW, W, SW, SE] = [[+1,0], [0,-1], [-1,-1], [-1,0], [-1,+1], [0,+1]]
Odd row neighbors:  [E, NE, NW, W, SW, SE] = [[+1,0], [+1,-1], [0,-1], [-1,0], [0,+1], [+1,+1]]
```

The `pixelToHex` function uses approximate row/col from screen coordinates, then searches the 3×3 neighborhood of candidates to find the closest hex center — robust enough for drag-painting at any speed.

## Rules System

The automaton generalizes Conway's B3/S23 to support multiple factions on a 6-neighbor grid:

| Parameter | Default | Range | Effect |
|-----------|---------|-------|--------|
| Survive min | 2 | 0–6 | Minimum live neighbors to survive |
| Survive max | 3 | 0–6 | Maximum live neighbors to survive |
| Birth min | 2 | 0–6 | Minimum live neighbors for birth |
| Birth max | 3 | 0–6 | Maximum live neighbors for birth |
| Conversion | On | On/Off | Flipping when surrounded by ≥3 enemies |
| Wrapping | On | On/Off | Toroidal edge wrapping |

**Faction birth:** When a dead cell gets born, it takes the color of the majority faction among its neighbors.

**Faction conversion:** A live cell surrounded by ≥3 opponents of a different color (and more enemies than friends) converts to the enemy color. This creates dynamic territorial wars.

## What This Demonstrates

- **Hexagonal coordinate systems** — offset coordinates, parity-aware neighbor lookup, pixel-to-hex conversion
- **Cellular automata design** — double-buffered simulation loop, configurable rules, multi-faction birth/conviction
- **Canvas 2D rendering** — programmatic hexagon paths, shadow-blur glow effects, real-time animation at 60fps
- **Cross-platform input** — Pointer Events API with drag-painting, tap-to-place, right-click erase
- **Game loop architecture** — fixed-interval generation steps with requestAnimationFrame rendering
- **Puzzle system** — objective tracking with progress bars, seed limits, and completion detection

## About

Built by [@nwfella](https://github.com/nwfella) as a portfolio project. Hexagonal cellular automata are a classic brain-teaser in computational geometry — this implementation makes them playable, colorful, and extensible.

The rules panel lets you explore the full space of 6-neighbor automata. Try turning birth and survival ranges up for explosive growth, or set them narrow for sparse, delicate patterns that demand careful seed placement.

## License

MIT — do what you want with it.
