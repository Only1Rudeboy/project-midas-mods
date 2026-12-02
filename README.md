# Project Midas mods

Unofficial mods for [Project Midas](https://github.com/murkantor/Project-Midas), the PC port of GoldenEye 007 (N64) built from the decompilation. Published by **Rudeboy**.

This repository is **not** the official Project Midas project. It is a public home for Rudeboy's finished mods: each release is a complete Windows build based on a stock Project Midas version, with only that mod added.

**These builds contain no game data.** You need your own legally obtained GoldenEye 007 (USA) cartridge image. No ROM is included and none will be provided.

## Mods

| Mod | Latest | What it does |
| --- | --- | --- |
| [3D Vision](mods/3d-vision/README.md) | [v1.0](https://github.com/Only1Rudeboy/project-midas-mods/releases/tag/v3dvision-1.0) | Guards see and shoot in true 3D. Off by default; switch it on in the menu or the watch. Built on Project Midas 1.0.2b. |

Further mods may be added here as their own releases.

## 3D Vision v1.0

Guards see and shoot in true 3D: height, walls, floors and ceilings count, with a vertical view limit. Chain-link fences and mesh gates are see- and shoot-through. Guards see through glass panes and door windows, as in the original game; the solid part of a door still blocks. No wallhack and no aimbot: the original AI, hit chance, reaction times and gunshot hearing are unchanged. Single player only.

The mod is off by default. You can switch it on and off in the in-mission watch menu (Game Options → Gameplay → Port Options → 3D Vision), on the file select Port Options page, or with `mod_3dvision=1` in `midas.ini`.

- [Installation guide](INSTALL.md)
- [What the mod does](mods/3d-vision/README.md)
- [Download the Windows build](https://github.com/Only1Rudeboy/project-midas-mods/releases/tag/v3dvision-1.0)

## Licence and credits

The Project Midas port code is MIT licensed; the 3D Vision mod is released under the same MIT licence. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The licence does not cover the decompiled game code, GoldenEye 007 itself or its assets. Bundled third-party code (for example SDL2) keeps its own licence; the full texts are in `THIRD_PARTY_NOTICES.txt` inside each release zip.

- [Project Midas](https://github.com/murkantor/Project-Midas) by murkantor and contributors
- [GoldenEye 007 decompilation](https://github.com/n64decomp/007) by KholdFuzion and the n64decomp contributors
- Mods in this repository by Rudeboy

GoldenEye 007 is owned by Rare, Nintendo and the Bond rights holders.
