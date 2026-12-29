# 🇮🇳 Indian Traffic Escape 2.0

A free 3D browser driving game set on India's highways. Dodge trucks, buses, autos and bikes, thread past dhabas and toll plazas, earn coins with near misses, upgrade your ride in the garage — and when the wanted stars rise, outrun the police.

**▶ Play now (free, in browser):** https://itspsr.github.io/indian-traffic-escape/

**Play locally:** open `index.html` from any static host (or `python3 -m http.server` locally). No build step, no install.

![Cover](assets/cover-1920x1080.png)

## Game modes
- **Endless Highway** — near misses earn coins and build combo; how far can you go?
- **Police Escape** — wanted stars rise with speeding, crashes and near misses; police chase and set roadblocks. Drive clean to lose them.
- **Time Trial** — hit glowing checkpoints to add time.
- **Free Drive** — no pressure, just the highway.
- **Missions + Daily Challenge** — career goals with coin rewards.

## Features
- Three.js WebGL 3D, procedural low-poly world (original assets, no copyrighted models): highways, dhabas, petrol pumps, toll gantries, hoardings, road signs, trees, hills, clouds.
- Traffic AI: cars, trucks ("Horn OK Please"), buses, auto-rickshaws, bikes — lane following, braking, overtaking, honking. Left-hand traffic: oncoming lanes on the right.
- Police AI: pursuit steering, flashing lightbars, wanted-star system, roadblocks, busted/escaped outcomes.
- Garage: 4 vehicles, 10 paint colours, engine/brake/handling upgrades (5 levels each), coins earned through gameplay.
- Day/night cycle (auto or fixed), sunset, rain (wet-road grip + thunder), fog, headlights, street lamps.
- 3 cameras (chase / hood / high), speedometer, minimap, damage meter, combo counter.
- Desktop (WASD/arrows, Space handbrake, C camera, H horn, P pause) and mobile touch controls with landscape prompt.
- WebAudio engine/horn/crash/coin sounds — zero audio assets.
- Progress saved in `localStorage`. Graphics quality Low/Medium/High.

## Poki
Built Poki-first: `poki-sdk.js` loaded and wrapped in a guarded adapter (`gameLoadingFinished`, `gameplayStart/Stop`, `commercialBreak` only at natural breaks, `rewardedBreak` with reward granted only on SDK-confirmed completion). The game runs fully standalone when the SDK is absent. Upload `indian-traffic-escape-poki.zip` (index.html at root) to the Poki developer portal. Exclusivity/acceptance is subject to Poki's terms and explicit owner approval — see `POKI_SUBMISSION.md`.

## Tech
HTML5 + Three.js 0.160 (bundled locally in `lib/`, MIT) + custom arcade vehicle physics (no physics engine — see `ARCHITECTURE.md` for the honest rationale). Total initial download ≈ 720 KB.

## Development
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
Docs: `DEVELOPMENT_PLAN.md`, `ARCHITECTURE.md`, `BUGS.md`, `PERFORMANCE.md`, `POKI_SUBMISSION.md`.

## License
MIT — see `LICENSE`. Three.js is MIT-licensed by its authors. All in-game art is procedurally generated original work. AI-assisted development under the developer's direction.
