<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Maps](#maps)
  - [Finding Maps](#finding-maps)
  - [Editing Maps](#editing-maps)
  - [Gradient Windows](#gradient-windows)
  - [Recent Maps](#recent-maps)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions behind the Weights menu, for painting, editing, flooding, mirroring, and exporting/importing deformer weights. Import the module with `import animPolish2.paintTools as paintTools`.

# Technical Documentation

## Maps

The weight functions take an object and a map. `obj` is the mesh the map is on, and a map is a dict from `maps(obj)` with:

- `node`: The deformer node.
- `attr`: The weights attribute.
- `tgt`: The blendShape target index, or `None`.
- `paint`: The paint tool item, like `'cluster.cluster1.weights'`.
- `cb`: The channel box position of the attribute that drives it, or `None` if AnimPolish didn't make it.
- `label`: The name used in messages.

## Finding Maps

| Function | Returns |
| --- | --- |
| `maps(obj)` | The object's paintable maps, in deformation order. |
| `target_maps(obj, bs)` | One map per target of a blendShape. |
| `current_map()` | `(obj, map)` for the map the paint tool is on, or `(None, None)`. |
| `painting()` | `True` if a paint tool is active. |
| `drivers(obj)` | `{deformer: (nice name, channel box position)}` for the attributes that drive each deformer. |
| `native_maps(obj, targets=False)` | Every map in Maya's own paint menu, in its order and named the way it names them, like `cluster1-weights`. With `targets`, a blendShape gets one map per target. |

In the UI, `animPolish2.ui.paint_cbMap()` gets `(obj, map)` from the channel box the way the Weights menu does, and `animPolish2.ui.paint_target()` prefers the map being painted.

## Editing Maps

Each of these returns `True` if it worked, and is a single undo. With components selected on `obj`, `paste`, `invert`, `flood`, `smooth`, `gradient`, `mirror`, and `load` only change those vertices. `mode` is one of `paintTools.PASTE_MODES`: `'Replace'`, `'Add'`, `'Subtract'`, `'Multiply'`, or `'Max'`.

| Function | Description |
| --- | --- |
| `paint(obj, m)` | Opens the paint tool on the map, with Tool Settings. |
| `copy(obj, m)` | Copies the map to the clipboard file, `paint_clipboard.json` in the User Data Folder. `clipboardPath()` gives its path. |
| `paste(obj, m, mode='Replace')` | Pastes the clipboard onto the map. |
| `clipboard()` | The copied map, as `{label, weights}`, or `None`. |
| `invert(obj, m)` | Inverts the map. |
| `flood(obj, m, v)` | Sets the map to `v`. |
| `from_verts(obj, m, smooth=0)` | Sets the selected vertices to 1 and the rest to 0, smoothed `smooth` times. |
| `gradient(obj, m, reverse=False)` | Ramps the map along a curve, from 0 at the first CV to 1 at the last, or 1 to 0 with `reverse`. |
| `smooth(obj, m, cnt)` | Smooths the map `cnt` times. |
| `mirror(obj, m, direction)` | Mirrors the map. Directions are in `paintTools.MIRRORS`, like `'+X to -X'`. Returns `'cache'` instead of `True` on a mesh read from a cache. |
| `save(obj, m, path)` | Saves the map to a .json file. |
| `load(obj, m, path, mode='Replace')` | Loads a file onto the map. |
| `invert_selection(obj)` | Inverts the vertex, edge, or face selection. |
| `fix_stack(obj)` | Moves a referenced mesh's old shape down under the deformers stranded below it, so Maya can paint them. The deformer order doesn't change. Returns the deformers it freed. |
| `old_gpu_maps()` | AnimPolish blendShapes that still hold their map in the base weights, which Maya 2024 and older draw wrong with GPU Override. Always empty in 2025+. |
| `move_gpu_maps(bss)` | Moves those blendShapes' maps into their target weights, as one undo, without changing the deformation. Returns the ones it moved. |

## Gradient Windows

`curve` is a ramp as a string of value, position, and interpolation triplets, the way Maya's gradient controls write it, like the presets in `paintTools.HAIR_PRESETS`.

| Function | Description |
| --- | --- |
| `hair_gradient(obj, m, scalp, curve)` | Flood Gradient From Proximity. Each vertex gets a value from how far it is from the `scalp` mesh (the Proximity Mesh), run through `curve`. |
| `make_guide(box)` | Create Projection Control. Makes the `gradientProjection_Guide` square around `box`, a `(min, max)` world bounding box, like from `selection_box()`. |
| `projection_gradient(obj, m, curve, ids=None)` | Flood Gradient From Projection. Each vertex gets a value from its spot between the control's ROOT edge (0) and TIP edge (1), run through `curve`. `ids` limits it to those vertex numbers. |
| `delete_guide()` | Delete Projection Control. |

## Recent Maps

The Recent maps in the Weights menu are saved per mesh on the `anipol_recentPaintMaps` network node, newest first, up to 6 each. They're in `animPolish2.paintRecent`:

```python
import animPolish2.paintRecent as paintRecent
```

| Function | Description |
| --- | --- |
| `remember(obj, m, label=None)` | Puts the map at the top of the mesh's Recent list. `label` is the name the menu shows, or the map's own `label`. |
| `recent(objs)` | `(mesh, entry)` pairs for the meshes, newest first, skipping maps whose deformer is gone. Each entry has the map's `paint`, `tgt`, `node`, and `label`. |
| `clear_scene()` | Clear Recent Maps From Scene. Can't be undone. |

## Example

```python
import animPolish2.paintTools as paintTools

obj = 'body_GEO'
for m in paintTools.maps(obj):
	if m['label'].startswith('Iron'):
		paintTools.flood(obj, m, 0.5)
```
