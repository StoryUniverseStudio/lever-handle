# Lever handle

One adjustable lever door handle for Blender, with a keyhole or a thumb turn.

![Two steel lever handles, one with a keyhole and one with a thumb turn](images/preview.jpg)

- **Moves:** push it down with one setting
- **Two locks:** a keyhole for outside, or a thumb turn for inside
- **Left or right,** for either side of a door
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Lever handle.blend`, or append the **Lever handle** object to your scene. Select it and change the settings in its **Lever handle** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Metal** goes with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel), and **Keyhole** with [Plastic](https://github.com/StoryUniverseStudio/plastic).

The origin is on the face of the door, where the lever turns. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | The length |
| Thickness | The thickness |
| Stand off | From the door to the lever |
| Plate width | The round plate on the door |
| Pushed down | As when someone opens the door |
| Right | Points the other way |
| Thumb turn | A thumb turn for inside, in place of a keyhole |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Metal, Keyhole | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Lever with keyhole | 154 mm × 64 mm × 78 mm | For outside |
| Lever with thumb turn | 154 mm × 72 mm × 78 mm | For inside, pointing the other way |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It's a common kind of lever for schools and offices. The sizes are estimates, and it isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) and [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
