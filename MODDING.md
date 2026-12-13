# Modding Legacy Refined

Legacy Refined is built so other people can extend it: add a block, an item, a mob or a whole feature without slowing the game down. This guide explains how that will work. The full kit (build instructions and the code you'll build on) will be published here with version 1.0.

> **Not available yet.** This is the plan, written up early so the mod is designed around it from day one.

## The idea

- **Every addition lives in its own files** and plugs into the game in a few well-known places. You shouldn't have to touch code you don't understand.
- **Every addition follows the same checklist** the mod itself follows, so things stay consistent and nothing gets forgotten.
- **Performance is a rule, not a wish.** The mod targets a steady 30 FPS on a real PS3, and anything you add has to respect that.

## Adding something: the checklist

What you'll touch depends on what you're adding. The game keeps its own structure (inherited from the original console code), and Legacy Refined follows it everywhere.

| You're adding | Where it gets registered | Also needed |
|---|---|---|
| A block | The block list | A texture in the block atlas, its name in every language, a free block ID, and a **SPU version** if it has a special shape (see below) |
| An item | The item list | An icon in the item atlas, its name and description, a free item ID, recipes, and a spot in the creative inventory |
| A mob | The entity list | A model, a renderer, textures, sounds, spawn rules and an entity ID |
| A recipe | The crafting or furnace recipes | The right crafting group so it shows up in the console crafting menu |
| A text | The central text table | It gets generated for all languages at once |

**IDs are shared by everyone.** Every block, item and entity ID is written down in one registry file before it's used, so two extensions never fight over the same number.

### Blocks with special shapes need a SPU version

On PS3, the game builds the terrain mesh on the Cell's SPU cores, not on the main CPU. That's a big part of why it runs well. It also means every block with a non-cube shape (stairs, fences, plants...) needs a small SPU copy of its drawing code. Plain cube blocks don't. The guide will include a template for this.

## Keeping it fast

These are the rules the mod follows. Extensions are expected to follow them too.

1. **Measure before and after.** The mod includes an automatic benchmark mode: start it, let it run, and it saves FPS, frame times and memory to a file. Compare a run with your change against one without it.
2. **The budget per feature:** no drop below 30 FPS in the test scenes, at most **2 %** slower menus and loading, and staying inside the memory budget.
3. **No memory allocations every tick.** Reuse buffers instead of creating new ones in loops that run all the time.
4. **Far away means less often.** Mobs and machines far from players can update less frequently, as long as nothing changes up close.
5. **Heavy work goes to the SPUs** when it can (meshing, culling, noise).
6. **Don't remove mechanics to make room.** If something doesn't fit, make it lighter or optimise something else.

## Saves and multiplayer

- **Worlds must keep loading.** If your change alters how worlds are saved, it has to convert older worlds and back them up first.
- **Multiplayer must keep working.** If you change what's sent over the network, bump the mod's protocol version so different versions don't mix.

## Textures and sounds

The mod comes with tools that drop textures into the game's atlases and turn new texts into every language file. Your extension will use the same tools, so you don't have to edit the game's packed files by hand.

## Coming with 1.0

- How to set up the build tools (all open source, on Windows through WSL).
- How to build the mod and install it on a PS3 or in RPCS3.
- Step-by-step examples: a simple block, an item with a recipe, and a small mob.
- Templates for the SPU version of a block.
- How to share your extension with others.

Questions and ideas are welcome in the **Issues** tab.
