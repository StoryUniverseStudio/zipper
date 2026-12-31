# Zipper: notes for AI agents

An adjustable coil zipper for Blender, with working sliders, that can follow a curve. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Zipper.blend", link=False) as (src, dst):
    dst.objects = ["Zipper"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Zipper"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length"]).value = 0.4
getattr(modifier.properties.inputs, ids["Sliders"]).value = 1
piece.update_tag()
```

## What to rely on

- **On a curve:** add the modifier to a curve object and it follows that. A `surface up` vector attribute on the curve says which way is up. Without one, **Across** sets the direction of the width.
- **Material slots:** `Tape`, `Coil`, `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- **Faces:** about 39,000 at Hero, 12,000 at Standard and 160 at Background. That is for 200 mm.
- **Each half knows its side:** a `side` point attribute is -1 or 1. A node after this group can use it to move each half with its own edge of cloth, as [Backpack body](https://github.com/StoryUniverseStudio/backpack-body) does. The sliders have 0.
- Units are metres.

## Known traps

- **Faces go up with the length,** because every turn of the coil is there.

## Change it

The script is `zipper/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Look at the coil and the sliders close up, straight and on a curve.
