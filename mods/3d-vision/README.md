# 3D Vision mod for Project Midas (v1.2)

**3D Vision** is a small gameplay mod for [Project Midas](https://github.com/murkantor/Project-Midas),
the PC port of GoldenEye 007 (N64) built from the decompilation. It is built on the
unmodified Project Midas **1.0.2b** release and changes one thing only:

**Guards see and shoot in true 3D.**

In the original game a guard's sight line and shot line are checked on the flat floor
map (a 2D walk over the walkable floor tiles). Height barely matters: a guard on a lower
floor often cannot see you on a balcony right above him, and walls are only "walls" where
the floor map ends. With 3D Vision:

- **Sight in 3D.** A guard looks from his eye height to your head, chest and legs. The line
  is tested against the level's real 3D geometry (walls, floors, ceilings, crates, railings)
  and against doors, objects and other characters with their real height. Height
  differences count: guards can spot you on a walkway above them or below them, and you
  can hide behind low cover or below a ledge.
- **Vertical view limit.** On top of the original 220-degree horizontal view, a guard looks
  about 60 degrees up and 70 degrees down. If you are straight above him, he does not see you.
- **Shots in 3D.** A guard can only hit you if his muzzle has a clear 3D line to some part of
  your body. His rounds fly along their real 3D path, pitch included, and spark where they
  really hit a wall, floor or ceiling.
- **Chain-link fences.** Guards see through chain-link fences and mesh gates, and rounds
  pass through them, both the guards' and yours (only while the mod is on).
- **Glass.** An intact window blocks a guard's sight and shots; once you (or he) shoot it
  out, he can see and shoot through the opening. Door windows work the same way, the solid
  part of the door still blocks. Gunshot hearing is unchanged from the original.
- **Fair.** No wallhack and no aimbot. Guards do not get better accuracy, faster reactions or
  new behaviour. The original AI, the original hit chance per difficulty and the original
  reaction rules are untouched; only the "can he see / can the bullet get there" question is
  answered in 3D.

Everything else is the original Project Midas 1.0.2b: no HQ models, no new weapons,
no other AI changes, no new assets.

- Single player only (multiplayer and demo playback always use the original rules).
- The mod is **off by default** and can be switched on and off in the in-mission watch menu
  (Game Options → Gameplay → Port Options → 3D Vision), in the file select Port Options or in
  `midas.ini`. With it off, the game runs the original code.
- Translucent level geometry that is part of the level itself (not a breakable pane) does
  not block sight.

See the [installation guide](../../INSTALL.md) to install and switch it on.
The Windows build is on the [v1.2 release page](https://github.com/Only1Rudeboy/project-midas-mods/releases/tag/v3dvision-1.2).

## Changes

### v1.2 (2026-12-01)

- Glass: an intact glass pane or door window now blocks a guard's sight and his shot line
  to Bond (in the original game guards see through windows). Once the pane is shattered,
  or a door's window is shot out, guards see and shoot through the opening; the solid
  part of a door still blocks. Only while the mod is on; with it off, the original rules apply.
- Gunshot hearing is unchanged: guards hear unsilenced shots exactly as in the original.

### v1.1 (2026-12-01)

- Chain-link fences: guards see through chain-link fences and mesh gates (Dam's
  "Mesh Gate" doors), and rounds pass through them — the guards' and Bond's. Only while
  the mod is on; with it off, mesh gates block sight and shots as in the original.
  Chain-link that is part of the level itself is drawn as translucent level geometry,
  which 3D Vision already treats as see- and shoot-through.
- The 3D Vision switch is now also on the in-mission watch menu
  (Game Options → Gameplay → Port Options → 3D Vision); it is saved to `midas.ini`.
  Switching on applies at the next level start, switching off at once.

### v1 (2026-12-01)

First release. Based on the unmodified Project Midas 1.0.2b (upstream commit 9062f9f).

- Guards' line of sight is tested in 3D against the level geometry and against doors,
  objects and characters with their real height.
- Guards get a vertical view limit (about 60 degrees up, 70 degrees down).
- A guard can only hit Bond when the muzzle has a clear 3D line to Bond's body; rounds
  follow their real 3D path and spark where they hit the level.
- Original AI, accuracy roll, reaction times and difficulty settings are unchanged.
- New setting `mod_3dvision` in `midas.ini` (`[display]`, default 0) and a
  "3D Vision" switch on the Port Options page.

## Credits

- [Project Midas](https://github.com/murkantor/Project-Midas) by murkantor and contributors (MIT, see [LICENSE](../../LICENSE)).
- [GoldenEye 007 decompilation](https://github.com/n64decomp/007) by KholdFuzion and the n64decomp contributors.
- 3D Vision mod by Rudeboy.

GoldenEye 007 is owned by Rare, Nintendo and the Bond rights holders. This mod contains
no game data. You need your own legally obtained GoldenEye 007 (USA) cartridge image.
