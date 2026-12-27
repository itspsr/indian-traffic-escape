# Development Plan — Indian Traffic Escape 2.0

## Audit note
There was **no existing Indian Traffic Escape repository** in the workspace (checked 2026-12-27). This is a new build created Poki-first per the owner's brief, preserving the brief's feature list where practical in a browser-sized download.

## Scope decisions (documented deviations from the master prompt)
| Prompt item | Decision | Reason |
|---|---|---|
| Rapier.js physics | Custom arcade physics | Rapier WASM adds ~1–2 MB and complexity; arcade model gives the wanted feel at 60 fps on low-end devices |
| GLB/Blender assets | Procedural low-poly meshes + canvas textures | Zero asset download, original art, instant load; Poki favours small initial size |
| TypeScript + build system | Single ES module, no build | Poki zip = static files; nothing to break |
| Career mode | Missions + daily challenge | Same progression loop, shippable scope |
| Analytics dashboard | Not included | Poki provides analytics; no personal data collected |
| Multi-portal builds | Poki adapter only | Owner asked Poki-only; adapter pattern documented for later ports |

## Phases executed
1. Core engine: scene, recycled road segments, lighting/shadows, fog, quality settings.
2. Vehicle system: arcade physics, steering/handbrake, damage, 3 cameras, touch + keyboard.
3. Indian environment: dhabas, petrol pumps, toll gantry, signs, hoardings, trees, hills.
4. Traffic AI + police AI (pursuit, wanted stars, roadblocks).
5. Modes: Endless, Police Escape, Time Trial, Free Drive, Missions/Daily.
6. Weather/day-night: auto cycle, rain, fog, headlights.
7. Garage/progression: 4 vehicles, paint, upgrades, coins, localStorage.
8. UI/UX: loading, menu, garage, missions, settings, pause, results, HUD, minimap.
9. Monetization adapter: Poki SDK guarded; commercial break at natural breaks only; rewarded with confirmed-completion-only rewards.
10. QA: syntax check, headless Chromium (Playwright + SwiftShader) smoke tests, screenshots/cover.

## Next priorities
- Real-device FPS pass (Android mid-range, iOS Safari) and tuning.
- Richer audio (music loop) if Poki QA asks.
- More vehicle variety / truck liveries; curved road sections.
- Poki submission feedback loop (thumbnail A/B, retention tuning).
