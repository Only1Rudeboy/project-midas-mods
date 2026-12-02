Guards see and shoot in true 3D: height, walls, floors and ceilings count, with a vertical
view limit. Chain-link fences and mesh gates are see- and shoot-through, intact glass blocks
until it is shot out. No wallhack, no aimbot: the original AI, hit chance, reaction times and
gunshot hearing are unchanged. Single player only; off by default, switchable in the watch
menu (Game Options -> Gameplay -> Port Options -> 3D Vision), in the file select Port Options
or with `mod_3dvision=1` in `midas.ini`.

**This release contains no game data.** You need your own GoldenEye 007 (USA) cartridge image.

Install: see the [installation guide](https://github.com/Only1Rudeboy/project-midas-mods/blob/main/INSTALL.md).
More about the mod: [3D Vision README](https://github.com/Only1Rudeboy/project-midas-mods/blob/main/mods/3d-vision/README.md).

Windows build: `ProjectMidas-3DVision-v1.2-windows.zip`
(SHA-256 `1030b6a2ebebb2a5c6454d4185e628e47b4089db90849e0d881296c5ba332ef4`).

## Changes

## v1.2 (2026-12-01)

- Glass: an intact glass pane or door window now blocks a guard's sight and his shot line
  to Bond (in the original game guards see through windows). Once the pane is shattered,
  or a door's window is shot out, guards see and shoot through the opening; the solid
  part of a door still blocks. Only while the mod is on; with it off, the original rules apply.
- Gunshot hearing is unchanged: guards hear unsilenced shots exactly as in the original.
- Debug only: `GE_3DV_GLASSTEST=1` tests a line through every pane and window door
  before and after breaking it (log lines `ge: 3dv-glasstest:`).

## v1.1 (2026-12-01)

- Chain-link fences: guards see through chain-link fences and mesh gates (Dam's
  "Mesh Gate" doors), and rounds pass through them - the guards' and Bond's. Only while
  the mod is on; with it off, mesh gates block sight and shots as in the original.
  Chain-link that is part of the level itself is drawn as translucent level geometry,
  which 3D Vision already treats as see- and shoot-through.
- The 3D Vision switch is now also on the in-mission watch menu
  (Game Options -> Gameplay -> Port Options -> 3D Vision); it is saved to `midas.ini`.
  Switching on applies at the next level start, switching off at once.
- Debug only: `GE_3DV_TEXSTAT=1` logs a per-texture census of the level geometry.

## v1 (2026-12-01)

First release. Based on the unmodified Project Midas 1.0.2b (upstream commit 9062f9f).

- Guards' line of sight is tested in 3D against the level geometry (walls, floors,
  ceilings, solid level objects) and against doors, objects and characters with their
  real height, from the guard's eye height to Bond's head, chest and legs.
- Guards get a vertical view limit (about 60 degrees up, 70 degrees down) on top of the
  original horizontal view cone.
- A guard can only hit Bond when the muzzle has a clear 3D line to Bond's body; rounds
  follow their real 3D path (with pitch) and spark where they hit the level.
- Original AI, accuracy roll, reaction times and difficulty settings are unchanged.
- New setting `mod_3dvision` in `midas.ini` (`[display]`, default 0) and a
  "3D Vision" switch on the Port Options page. Takes effect at the next level start.
  Single player only; multiplayer and demo playback always use the original rules.
- Build fix: the asset C flags accept GCC 14 (Linux builds only, no game change).

Based on [Project Midas 1.0.2b](https://github.com/murkantor/Project-Midas) by murkantor and contributors (MIT).
This is an unofficial mod by Rudeboy, not an official Project Midas release.
