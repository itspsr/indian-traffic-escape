# Bugs & Known Limits

## Fixed during development
- Menu camera could clip roadside scenery — orbit radius/height tuned.
- Traffic rotation: model front is -Z; same-direction traffic must not be rotated (oncoming lanes rotate π). Verified in screenshots.
- Poki SDK absent/offline: all calls guarded; game boots standalone (verified headless with SDK request failing).

## Known limits (honest)
- Straight endless highway (no curves/junctions); variety comes from scenery/traffic/weather.
- Arcade AABB collisions — no rigid-body deformation; damage is a meter, not visual deformation.
- Headless SwiftShader FPS (~3 fps software rendering) is not representative; real-device FPS not yet measured.
- Music toggle exists; only engine/SFX audio is implemented (no music loop yet).
- Police roadblock is a single angled car, not a full multi-car block.
- `file://` opening fails due to ES-module CORS — serve over HTTP or via Poki/static host (normal for Poki builds).
- iOS Safari / Android Chrome not yet tested on real hardware.

## Pass 5 (zones/meme/daily) fixes
- Lamp emissive update no longer traverses whole scene every frame (collected lampMats).
- Missions/Settings/How/Achievements/Results now use menu orbit camera + showroom (was chase cam).
- Music setting actually plays procedural dhol/tabla loop now.
- Menu panel fits short screens (logo/buttons shrink under 620px height).
