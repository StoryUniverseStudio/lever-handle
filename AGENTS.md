# Lever handle: notes for AI agents

One adjustable lever door handle for Blender, with a keyhole or a thumb turn. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Lever handle.blend` | One adjustable object |
| `Lever handle - *.blend` | The ready-made ones, as plain meshes |
| `source/lever_handle.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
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

- **Ready-made objects:** `Lever with keyhole`, `Lever with thumb turn`.
- **Origin:** on the face of the door, in the middle of the plate. It stands out towards -Y, and the lever points to +X, or -X with Right on.
- **Material slots:** `Metal`, `Keyhole`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **It's one side only.** Use two, back to back.

## Change it

1. Edit `source/lever_handle.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render it from the front and the side, up and pushed down.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
