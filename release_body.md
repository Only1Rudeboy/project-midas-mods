# 3D Vision mod v1.0 for Project Midas 1.0.2b

Guards see and shoot in true 3D: height, walls, floors and ceilings count, with a vertical
view limit. Chain-link fences and mesh gates are see- and shoot-through. Guards see through
glass panes and door windows, as in the original game; the solid part of a door still
blocks. No wallhack, no aimbot: the original AI, hit chance, reaction times and
gunshot hearing are unchanged. Single player only; off by default, switchable in the watch
menu (Game Options -> Gameplay -> Port Options -> 3D Vision), in the file select Port Options
or with `mod_3dvision=1` in `midas.ini`.

**This release contains no game data.** You need your own GoldenEye 007 (USA) cartridge image.

Install: see the [installation guide](https://github.com/Only1Rudeboy/project-midas-mods/blob/main/INSTALL.md).
More about the mod: [3D Vision README](https://github.com/Only1Rudeboy/project-midas-mods/blob/main/mods/3d-vision/README.md).

Windows build: `ProjectMidas-3DVision-v1.0-windows.zip`
(SHA-256 `1ea63c4acbcf3b3972ed0781ab19d6d306e3a7d4ad509176704312f901a743e9`).

## What's in this release

- Guards' line of sight is tested in 3D against the level geometry (walls, floors,
  ceilings, solid level objects) and against doors, objects and characters with their
  real height, from the guard's eye height to Bond's head, chest and legs.
- Guards get a vertical view limit (about 60 degrees up, 70 degrees down) on top of the
  original horizontal view cone.
- A guard can only hit Bond when the muzzle has a clear 3D line to Bond's body; rounds
  follow their real 3D path (with pitch) and spark where they hit the level.
- Chain-link fences and mesh gates (including Dam's "Mesh Gate" doors) are see- and
  shoot-through, for the guards and for Bond, only while the mod is on.
- Guards see through glass panes and door windows, as in the original game. The solid
  part of a door still blocks. Gunshot hearing is unchanged.
- Original AI, accuracy roll, reaction times and difficulty settings are unchanged.
- New setting `mod_3dvision` in `midas.ini` (`[display]`, default 0) and a
  "3D Vision" switch on the Port Options page and in the in-mission watch menu.
  Switching on takes effect at the next level start; switching off takes effect at once.
  Single player only; multiplayer and demo playback always use the original rules.

Based on [Project Midas 1.0.2b](https://github.com/murkantor/Project-Midas) by murkantor and contributors (MIT).
This is an unofficial mod by Rudeboy, not an official Project Midas release.
