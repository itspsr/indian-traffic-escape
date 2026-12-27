# Graphics Audit — Indian Traffic Escape 2.0 (Pass 2)

Date: 2026-12-27. Renderer: Three.js bundled in `lib/` (WebGL), ACES filmic tone mapping, sRGB output, PCFSoft shadows, PMREM procedural environment, gradient sky-dome shader, fog, canvas-generated PBR-ish textures (asphalt/grass/buildings), clearcoat paint, glass, chrome.

## Before (pass 1 state)
- Vehicles: extruded sculpted bodies, detailed wheels/rims, emissive lights + glow sprites; **no interior, no brake discs, no indicators/reverse/brake-light states**.
- Environment: recycled 60 m segments, guardrails, streetlights, trees, buildings with lit windows, dhaba/petrol/toll gantry, hills, signs; **no flyover/bridge, no neon, no potholes/cracks, limited shop variety**.
- Lighting: sun+hemi, headlight spotlight at night, lamp glow sprites; **no light pools, no neon response**.
- Camera: chase / hood / high; speed FOV + shake; **no cockpit, no cinematic**.
- Weather: rain points + wet road, fog; **no tire spray, droplets, wiper**.
- Post: CSS vignette + speed lines only (no bloom pass bundled).
- Quality: Low/Medium/High (pixel ratio + shadow size). No FPS monitor / dynamic resolution.
- UI: speed circle only; garage is a card list, car static behind panel.
- Audio: engine saw + horn/coin/crash/thunder; no gears/RPM, wind, siren.

## Pass 2 targets (achievable in-browser, original assets only)
Interior + steering + cluster, brake discs/calipers, indicator/brake/reverse light states, suspension pitch/roll, flyover segments, neon billboards + shop awnings/signage variety, pothole/crack decals, cockpit + cinematic cameras, rain spray/droplets/wiper, night light pools + neon intensity, Ultra/High/Medium/Low + auto-suggest, dynamic-resolution FPS monitor, instanced guardrail posts/reflectors, premium speedo with RPM bar + gear, garage showroom turntable, RPM/gear engine audio + wind + siren, subtle grain/chromatic/vignette overlay.

## Honest limits
Procedural low-poly original assets; not GTA V / NFS / Asphalt fidelity. No GLB/Blender assets, no Rapier, no real bloom/SSR/ray tracing. SwiftShader headless FPS is not real-device FPS.

## Pass 3 (2026-12-27)
- Real GLB GT Sport model (CC BY 4.0, see CREDITS.md) via GLTFLoader+DRACO bundled in lib/;
  procedural fallback until loaded. Traffic occasionally uses the GLB car too.
- Kenney/Quaternius direct downloads were blocked (403) / low-poly; not used.
- Added: puddles with fake wet reflections + light streaks, traffic signals (cycling),
  sidewalks/kerbs, distant skyline, volumetric-ish streetlight fog cones,
  dynamic exposure, color-grading overlay, panel gaps/door lines/crease on procedural cars.
- Honest limit: still not GTA/NFS photoreal; straight highway, procedural environment.

## Pass 4 — Rendering upgrade (2026-12-27)
- PBR: canvas roughness/bump maps on asphalt, ground, buildings; clearcoat+flake roughness maps on car paint; envMapIntensity scaled by metalness in shared materials.
- Soft shadows: PCFSoft (Low–High, radius by preset); Ultra = VSMShadowMap, radius 9, blurSamples 18, 4096 map.
- HDRI lighting: 1024×512 canvas equirect sky (sun/moon HDR blob, clouds, skyline silhouette) per time-of-day bucket (day/dawn/sunset/night/rain) → PMREM `scene.environment`; optional HDRI sky background toggle in Settings.
- Planar reflections: bundled three.js Reflector (lib/Reflector.js, MIT, three 0.160) as wet-road mirror, 512×512, custom alpha edge-fade shader; only High/Ultra + rain or night; fake puddle streaks remain as fallback.
- Volumetric fog: FogExp2 + 10 layered alpha fog planes recycling ahead of player + streetlight light cones; opacity by weather/quality (off on Low).
- Particles: pooled Points systems — rain spray, dust (shoulder/drift), exhaust, collision sparks, debris; reduced counts on Low.
- Color grading: Settings presets Cinematic/Warm/Cool/None (canvas filter + overlay gradient), persisted.
- Verified: Playwright headless Chromium (SwiftShader) day / night-rain (planar reflection visible) / sunset-fog, zero page/console errors. Ultra VSM too slow under SwiftShader software rendering to screenshot (timeout) — real-GPU FPS untested; dynamic resolution + presets remain the safety net.
