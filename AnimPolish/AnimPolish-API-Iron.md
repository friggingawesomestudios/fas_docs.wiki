<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Creating](#creating)
  - [Editing](#editing)
  - [Finding](#finding)
  - [Shared Helpers](#shared-helpers)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions for Iron, which smooths out lumps and creases in deformation using a Delta Mush under the hood, and Inflate, which inflates or deflates vertices along their normals. It also covers the shared helpers most tools use. Import the modules with `import animPolish2.iron as iron` and `import animPolish2.inflate as inflate`.

# Technical Documentation

## Naming

Iron attributes are named `iron_<n>_envelope` and `iron_<n>_iterations`, and Inflate attributes `inflate_<n>`, with a Name in place of `<n>`. Functions that take an Iron attribute accept either one. Inflate uses Iron's rename, delete, and lookup functions, and their `pattern` and `label` arguments determine which kind they work on. The defaults cover both.

## Creating

| Function | Description |
| --- | --- |
| `iron.run_sel(hideData=True, smooth=3, its=10, name='')` | Create Iron, on the selected meshes or curves. If components are selected, all other vertices are flooded to 0. |
| `iron.run(geo, verts=None, hideData=True, smooth=3, its=10, name='')` | An Iron on one mesh or curve. `verts` is a list of vertex or CV names to keep, and the rest are flooded to 0. Returns `True` if it was made. Doesn't open its own undo chunk. |
| `inflate.run_sel(value=0.1, hideData=True, smooth=3, name='')` | Create Inflate, on the selected meshes. If components are selected, all other vertices are flooded to 0. |
| `inflate.run(geo, value=0.1, verts=None, hideData=True, smooth=3, name='')` | An Inflate on one mesh. `verts` is a list of vertex names to keep, and the rest are flooded to 0. Returns `True` if it was made. Doesn't open its own undo chunk. |
| `inflate.orig_driven(shape)` | `True` if something animated feeds the bottom of the mesh's stack, such as an Alembic cache. Those get a `textureDeformer` instead of a `morph`. |

`its` is the starting value of the Iron's Iterations attribute (`iron.ITERATIONS`), `value` is the starting value of the Inflate attribute (`inflate.VALUE`), and `smooth` is Smooth Map.

## Editing

| Function | Description |
| --- | --- |
| `iron.rename_iron_sel(name, pattern=iron.IRON_OR_INFLATE, label='Iron or Inflate', color=iron.BAR_COLOR)` | Renames the Irons and Inflates selected in the channel box, with their nodes. Returns the `(mesh, attr)` pairs it renamed. |
| `iron.delete_sel(pattern=iron.IRON_OR_INFLATE, label='Iron/Inflate', color=iron.BAR_COLOR)` | Deletes the Irons and Inflates selected in the channel box. |
| `iron.delete_attr(geo, a)` | Deletes one Iron or Inflate by its attribute, with its nodes and keys. An Iron or Inflate stacked on top of it is reconnected. Doesn't open its own undo chunk. |

`color` is the RGB color of the viewport message. Pass `inflate.PATTERN` as `pattern` to work on Inflates only, or `iron.IRON_ATTR` for Irons only.

## Finding

| Function | Returns |
| --- | --- |
| `iron.iron_attrs(geo, a)` | All the attributes of the Iron that `a` belongs to. Any other attribute is returned on its own. |
| `iron.related(geo, a)` | Everything an Iron or Inflate drives, as `(nodes, polys, deformers, dups)`: the driven nodes, the `blendShape` and `polyMoveVertex` behind a morph Inflate's target, the deformer nodes, and any duplicates. |
| `iron.nice_name(a)` | The channel box name of an Iron or Inflate attribute, like `'Iron 1'`, `'Iron 1 Iterations'`, or `'Inflate 1'`. |

## Shared Helpers

Code that most of the tools use lives in `animPolish2.shared`:

```python
import animPolish2.shared as shared
```

| Function | Description |
| --- | --- |
| `shared.cb_sel(pattern, label, single=False, base=None, quiet=False, keep=None)` | `(mesh, attr)` pairs for the attributes selected in the channel box that match `pattern`, each one swapped for its `main_attr`. With `single`, a selected mesh with only one of that tool counts when no attributes are selected. `base` gives a tool's main attribute, like `smear.base`, `keep(geo, attr)` determines which ones `single` counts, and `quiet` skips the warnings. |
| `shared.main_attr(geo, a)` | The attribute that stands for the whole tool: an Iron's Envelope attribute, a Glue's own attribute instead of its Shrink one, or a Repel's own attribute instead of its Iron one. Any other attribute is returned as it is. |
| `shared.blended(geo, a)` | The blendShapes, duplicates, and history of a Subdue, Smear, Repel, or Glue. |
| `shared.flood(verts, bs, smooth=3)` | Sets a deformer's weights to 1 on the vertices and 0 everywhere else, then smooths them. |
| `shared.key_blend(bs, st, end, frames, plug=None)` | Keys a blendShape's weight to ease in over `frames` at the start and out at the end, with the Auto-Envelope Key Tangent setting's key tangents. 0 frames sets it to 1 with no keys. The values are saved on the blendShape as `blendFrames`, `blendStart`, and `blendEnd`, and `plug` keys another attribute instead of the first weight. |
| `shared.cache_dir(tool, make=True)` | The cache folder for a tool, like `'smear'`, in the scene's folder in the Scene Data Path. `None` if the scene isn't saved. |
| `shared.sweep_caches()` | Deletes Smear, Subdue, Repel, Blubber, and Bake-N-Blend cache files made since Maya was opened that the scene no longer uses and no scene was saved with. Runs on save with Script Jobs on. |
| `shared.custom_name(text)` | Strips a Name down to letters and numbers. |
| `shared.next_num(geo, prefix)` | The next free number for a new attribute. |
| `shared.KeepSel()` | A `with` block that puts the selection and channel box picks back the way they were, without adding an undo step. The Re-Eval, Re-Bake, and Update buttons use it. |
| `shared.cb_picks()` and `shared.pick_cb(picks)` | The highlighted channel box attributes as plugs, like `'body_GEO.iron_1_envelope'`, and a function that highlights them again. |
| `shared.repaint_cb()` | Redraws the channel box. Call it after changing the Nice names of attributes it's showing. |

## Example

```python
import maya.cmds as cmds
import animPolish2.iron as iron

cmds.select('face_GEO.vtx[100:140]')
iron.run_sel(its=5, name='cheeks')
```
