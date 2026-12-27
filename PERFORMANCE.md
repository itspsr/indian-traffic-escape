# Performance

## Download size (measured 2026-12-27)
- `index.html` ≈ 64 KB (UI + game code, uncompressed)
- `lib/three.module.min.js` ≈ 655 KB (Three.js 0.160 minified)
- Poki zip ≈ 190 KB compressed (assets/ screenshots not included in the game zip)
- Well under the 20 MB target; no external assets besides Poki SDK.

## Runtime strategy
- Quality tiers: Low (pixelRatio 1, shadows off, 16 traffic), Medium (1.6, 1024 shadow map, 22), High (2, 2048, 28).
- 14 recycled road segments; fog culls distant scenery; shared materials; single directional shadow light.
- dt clamped to 50 ms to avoid physics tunnelling on hitches.

## Measured
- Headless Chromium + SwiftShader (software GL): boots, menu, driving, police mode, results and garage all pass; ~3 fps is a software-renderer artefact, **not** a device figure.
- Real-device 60/30 fps targets are **not yet verified** — needs Android mid-range + desktop GPU pass before claiming.

## Visual upgrade (2026-12-27)
ACES tone mapping, sRGB output, PMREM environment reflections, gradient sky dome + sun glow + stars, sculpted extruded vehicle bodies with clearcoat paint/glass/chrome, canvas asphalt/building/ground textures, guardrails, lamp glow, wet-road rain mode, speed FOV/vignette. Fake additive glow sprites instead of UnrealBloomPass (keeps zip small). Poki zip 190 KB. SwiftShader screenshots only — real-device 60 FPS not yet measured.
