# Devlog

What's been happening, newest first. "Done" means written and compiling; nothing has been played in-game yet.

## 2026-12-14
- **Two of the four support libraries are rewritten**: the controller and the profile one. Both follow the original's behaviour: button mapping, deadzones, key repeat and the on-screen keyboard; adding players 2 to 4 from the console's user list, guests and player names. Online-only parts answer as if the console were offline for now.
- Both pass their own tests on a PC; they can't be tried in-game until all four libraries exist.
- Missing pieces before the first link: 240 symbols yesterday, 183 now (all render, saves and the audio mixer).
- Found and fixed early: with the store removed, the game would never have known it was the full version.

## 2026-12-13
- **Everything compiles**: 722 of 722 game logic files and 500 of 500 client files.
- **It links** too, except the pieces we still have to write ourselves: the four support libraries (render, saves, profile, controller) and the audio mixer.
- Compression moved to standard zlib, keeping the same save format. Online services build in offline mode until the public worlds stage.
- The menu renderer now drives the graphics chip through the open toolchain.
- Earlier the same day the client was at 476 of 490.
- The store, DLC offers, leaderboards and cloud saves are gone, replaced by lightweight offline stand-ins. The menus no longer show those buttons.
- More of the compatibility layer: system modules, system menu callbacks, language, network status, the clock, atomics and memory stats.
- Compiling for the first time turned up a few bugs in the new content, and they're fixed.

## 2026-12-11
- **All game logic compiles** with the open toolchain: 721 of 721 files.
- A full rebuild takes about 3.5 minutes thanks to precompiled headers (down from roughly 10 seconds per file to 2.5).

## 2026-12-10
- An ABI bridge for the prebuilt middleware (see [TECHNICAL.md](TECHNICAL.md)): it compiles and links; it hasn't been run yet.

## 2026-12-09
- The open toolchain is set up and a first test program is built (booting it in RPCS3 is the next check).
- Elytra gliding has its wind sound, getting louder with speed.
- Inventory and chest sorting with one button. It works through ordinary clicks, so no new network packet was needed.

## 2026-12-08
- New 1.13 mobs: **dolphin**, **sea turtle** and **phantom**, with models, textures, sounds and behaviour.

## 2026-12-05
- Villagers, chests, the Ender Dragon and the remaining mob, armour, sky, painting, particle and HUD textures moved to the modern style.
- Quality of life: a finer right-stick camera, always-sprint, numeric durability, optional coordinates and a smooth camera when you start or stop swimming and sneaking.
- Per-biome water colours and golden torch light.

## 2026-11-26
- The project starts. It has its own title ID, so it installs alongside the original game without touching it or its saves.
- **Block IDs widened** from 256 to 4096 types without changing how existing worlds are saved.
- **1.13 swimming**, **elytra**, the **trident** with Impaling, Riptide, Loyalty and Channeling, **fireworks**, cod, salmon, tropical fish, pufferfish and the **drowned**.
- Block and item textures moved to the modern Java style.
