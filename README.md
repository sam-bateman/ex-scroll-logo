# E[X] — scroll-to-assemble logo

A "crowd" of ~12,000 scattered points that assemble into the **E[X]** mark as you
scroll, glow with bloom, and connect into a faint web once formed. The whole
group also tilts gently toward your cursor.

Single self-contained HTML file — Three.js is pulled from a CDN, the logo shape
is generated from text at runtime (white letters, orange brackets), so there are
**no external image assets and no build step**.

## Run it

Open `index.html` in any modern browser (double-click, or drag into a tab).
Then **scroll down** — the tall first section scrubs the assembly; the points are
fully formed by the time you reach the bottom of it.

> Needs an internet connection the first time, since Three.js loads from a CDN
> (`unpkg.com`). To make it fully offline, download `three.module.js` +
> `examples/jsm/postprocessing/*` and point the import map at local copies.

## How it works

| Piece | What it does |
|-------|--------------|
| `sampleLogo()` | Renders `E[X]` to an offscreen canvas and samples its bright pixels into centred 3D target points (keeping each pixel's colour). |
| `buildBuffers()` | Gives every point a random scattered start, its logo target, a stagger offset, and a breathing phase. |
| `buildEdges()` | Connects nearby target points (spatial-hash nearest-neighbour) into the faint web. |
| scroll handler | Maps scroll position through the tall section to progress `0..1`. |
| render loop | Eases each point from start→target by progress (with per-point stagger), warms its colour, fades the web in near the end, and tilts toward the cursor. Bloom adds the glow. |

## Tuning

Near the top of the `<script type="module">`:

- `COUNT` — number of points (lower = faster).
- `.scroll-intro { height: 320vh }` (CSS) — how much scrolling the assembly takes.
- `UnrealBloomPass(..., 0.5, 0.7, 0.22)` — bloom strength / radius / threshold.
- `ease`, the `0.12` smoothing, and `Math.pow(prog, 7) * 0.16` (web opacity) shape the motion.

Respects `prefers-reduced-motion` (renders the logo already formed, no idle motion).
