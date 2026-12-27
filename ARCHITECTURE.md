# Architecture

Single-page game: `index.html` (UI + CSS + one ES module) + `lib/three.module.min.js` (Three.js 0.160, MIT, bundled so the Poki zip is self-contained except the Poki SDK script).

## Systems (all in the module, sectioned)
- **Poki adapter** — guarded wrapper; every SDK call in try/catch; game standalone without SDK. Commercial break only from results/menu-return; rewarded reward only when SDK resolves true.
- **Save** — `localStorage` key `ite2_save`: coins, owned/selected vehicle, paint, upgrades, stats, missions, daily, settings.
- **Audio** — WebAudio oscillators/noise: engine (sawtooth + lowpass, pitch by speed), horn, coin, crash, thunder. Ducked during ads.
- **World** — 14 recycled 60 m road segments (ground, textured road, barriers, lamps, trees/buildings/dhabas/petrol pumps/hoardings/signs/toll gantry/hills). Segments wrap around the player; scenery is seeded per segment index.
- **Vehicles** — procedural mesh factory (`buildVehicleMesh`): car/SUV/police/truck/bus/auto/bike from boxes/cylinders + canvas sign textures.
- **Player physics (custom arcade)** — speed/accel/brake curves, speed-sensitive smoothed steering, heading model, handbrake yaw boost + drag, body roll, suspension bob, wet-road grip factor, AABB collision with push-out and damage. Not a rigid-body simulation — chosen for feel, size and performance.
- **Traffic AI** — lane following, gap braking (vehicles + player), same-direction lane changes/overtakes, honking, near-miss detection, spawn/despawn pooling by distance.
- **Police AI** — pursuit steering toward player with capped turn rate, speed matching at close range, busted check, roadblock spawns at 3+ stars, flashing lightbars.
- **Environment** — keyframed sky/sun/fog over a 4-minute auto cycle (or fixed day/sunset/night), rain particles + fog presets, headlight spotlight at night/rain.
- **Camera** — menu orbit, chase (speed-reactive distance/FOV), hood, high chase; impact shake.
- **UI** — DOM screens (loading/menu/garage/missions/settings/how/pause/results), HUD (speedo, minimap canvas, wanted stars, damage, objective, combo, toasts), touch controls.
- **Test hooks** — `window.__ITE_TEST__` exposes state/start/end for automated smoke tests.

## Performance choices
Shared materials cache, one shadow-casting light with tight frustum, pixel-ratio caps per quality tier, segment recycling (no per-frame allocation in hot loops beyond small vectors), traffic density by quality, fog-limited draw distance.
