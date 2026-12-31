# Lever handle: notes for AI agents

One adjustable lever door handle for Blender, with a keyhole or a thumb turn. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Lever handle.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Lever handle.blend", link=False) as (src, dst):
    dst.objects = ["Lever handle"]
handle = dst.objects[0]
bpy.context.scene.collection.objects.link(handle)

modifier = handle.modifiers["Lever handle"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Pushed down"]).value = 0.6
getattr(modifier.properties.inputs, ids["Thumb turn"]).value = True
handle.update_tag()
```

## What to rely on

- **Origin:** on the face of the door, in the middle of the plate. It stands out towards -Y, and the lever points to +X, or -X with Right on.
- **Material slots:** `Metal`, `Keyhole`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It's one side only.** Use two, back to back.

## Change it

The script is `lever-handle/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the front and the side, up and pushed down, at all three detail levels.
