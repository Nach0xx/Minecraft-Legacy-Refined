# Technical notes

How Legacy Refined is being built, for anyone curious about what goes on under the hood. Nothing here runs in-game yet; the numbers are from compile-time work.

## The hardware we're aiming at

The PS3 has a **Cell** processor: one general-purpose core (the PPU, two hardware threads, in-order) and six usable **SPU** cores, each with only 256 KB of local memory that it fills by explicit DMA. Graphics go through the **RSX** GPU. There's 256 MB of main memory and 256 MB of video memory, and the system keeps part of that for itself.

That shapes every decision:
- The PPU hates unpredictable branches, cold caches and virtual calls in hot loops, so per-tick code has to stay lean.
- The SPUs are fast but small. The game already builds the terrain mesh on them, and the plan is to move more work there (culling, sorting, particles, world-gen noise).
- Memory fragmentation is a classic cause of console crashes, so allocations in hot paths get replaced with reused buffers and pools.

## Building with open tools only

The mod is built with an **open-source toolchain**: ps3toolchain (GCC 13 for the PPU and SPU) plus the PSL1GHT SDK, running under WSL. No official console SDK is used, which means anyone will be able to build it.

The game was written against the official system libraries, so we're writing a **compatibility layer** that maps the system functions the game actually calls onto PSL1GHT. It only covers what the game uses, and it's written from public documentation (PSL1GHT and the RPCS3 emulator).

Progress so far:

| Part | Status |
|---|---|
| Toolchain set up and a test program built for RPCS3 | Done (boot test pending) |
| Game logic (world, blocks, mobs, saving) | **722 / 722** files compile |
| Client (rendering, menus, audio, network) | **500 / 500** files compile |
| Linking | Everything links except the parts still to be written (below) |
| Rewriting the four support libraries (render, saves, profile, controller) | Controller and profile done and tested on PC; saves and render next |
| Own audio mixer, own SPU job system | After that |

Compression now uses standard zlib with the same save format. Online services build in offline mode for now. The menu renderer talks to the graphics chip through the open toolchain, and its shaders are read straight from their original compiled form. Until the SPU job system exists, chunk building runs on the main processor, so it's slower than the original for now. That's expected and temporary.

### Prebuilt middleware

Some of the game's middleware only exists as prebuilt binaries compiled for the console's 32-bit pointer model, while the open toolchain produces 64-bit-pointer code. Instead of rewriting them, we wrote a small **ABI bridge**: a linker step that rebases those objects and generates trampolines in both directions (our code calling theirs, and their callbacks calling ours). The first bridge test compiles and links cleanly; it hasn't been run in the emulator yet.

## Room for more blocks: 8-bit to 12-bit block IDs

The original game stores one byte per block, which caps it at 256 block types, and only around 85 were left. New content needs far more than that, so block IDs were widened to **12 bits (4096 types)**, in a way that costs almost nothing when it isn't used:

- The existing compressed block storage keeps the **low 8 bits** exactly as before (same format, same SPU compression jobs, same memory).
- The **top 4 bits** live in a separate sparse store per chunk. If a chunk has no new blocks, that store allocates nothing beyond a 128-byte index.
- **Saves**: the extra bits are written only for chunks that actually contain new blocks, in an `"Add"` tag (the same idea Java Edition's Anvil format uses). Every other chunk is saved byte-for-byte like the original, so **old worlds keep loading**.
- **Network**: the extra bits ride in space the packets already had (unused bits, or zeros that the packet compression squeezes to nothing). The mod has its own protocol version, so it never mixes with the official game or with other versions of the mod.
- **SPU meshing**: the SPU mesher's lookup tables have 256 entries and can't grow to 4096 inside 256 KB, so new blocks are handed to the PPU to draw instead. Chunks without new blocks pay nothing extra.

## Lighter by default

- **Removed**: the in-game store and DLC offers, PSN leaderboards and cloud save storage. They're replaced by tiny stand-ins that answer "not available", so the rest of the game doesn't notice. That's fewer threads (the store alone polled about 60 times a second), less memory and fewer offline failure points. Voice chat stays.
- **Per-feature budget**: a feature can't break the steady 30 FPS in the test scenes, can't make menus or loading more than **2 %** slower, and has to fit in the memory budget. If it doesn't fit, it gets optimised or made lighter.
- **Measuring first**: a hidden benchmark mode is planned that loads a fixed world, flies a fixed camera path, opens the menus and writes FPS, frame times and memory to a file.

## Faithful content

New mobs and mechanics are reimplemented in C++ in the style of the original console code, with their values (health, damage, timings, drop chances) taken from the official games rather than guessed. Where something can't be matched exactly, the difference is written down.

Some examples of what that looks like:
- **Fish, dolphins and turtles** move toward a smoothed target velocity instead of running full pathfinding, which keeps them cheap on the PPU.
- **Pufferfish** only check for nearby threats every 5 ticks.
- **Phantoms** are capped per world, because the original console has no per-category monster cap.
- **Textures** come from the modern Java Edition style and are converted into the console's texture atlases by our own tools, including mipmaps generated per tile so neighbouring icons never bleed into each other.
