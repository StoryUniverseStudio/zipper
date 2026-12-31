# Zipper

An adjustable coil zipper for Blender, with working sliders, that can follow a curve.

![Close-up of two black zippers with metal sliders](images/preview.jpg)

- **A real coil:** every turn of the teeth, and a gap where it is open
- **Up to two sliders,** with pulls, anywhere along it
- **Opens:** the two sides part between the sliders
- **Follows a curve:** put it round a bag, a jacket or a cushion
- **Any length and width**
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Zipper.blend`, or append the **Zipper** object to your scene. Select it and change the settings in its **Zipper** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Tape** goes with [Nylon webbing](https://github.com/StoryUniverseStudio/nylon-webbing), **Coil** with [Plastic](https://github.com/StoryUniverseStudio/plastic) and **Metal** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It lies along X, with its origin in the middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | Not used when the object is a curve: the zip then follows it from end to end |
| Tape width | Both sides together |
| Coil width, Pitch | The size of the teeth |
| Sliders | 0, 1 or 2 |
| Slider 1, Slider 2 | Where they are, from one end to the other |
| Open | How far the two sides part, between the sliders. With one slider, from it to the end |
| Across | The direction the width lies in, on a curve that doesn't say which way is up |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed places, for materials that show wear |
| Tape, Coil, Metal | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "zipper-200:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Zipper 200 | 205 × 30 × 8 mm | One slider |
| Zipper 500 two sliders | 500 × 30 × 8 mm | As on a school bag |

## Where the design comes from

All the sizes are estimates, from general knowledge of ordinary bag zips.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Nylon webbing](https://github.com/StoryUniverseStudio/nylon-webbing), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** rebuilt with the shared fix for flat faces at Background. This model looks the same as before
- **1.1.0:** an **Open** setting that parts the two sides, off to start with. Each side can also follow its own edge. Everything else is the same
- **1.0.0:** first version
