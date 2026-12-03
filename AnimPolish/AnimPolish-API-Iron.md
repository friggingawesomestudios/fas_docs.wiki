<!-- contents -->
**Contents**

- [Creating](#creating)
- [Editing](#editing)
- [Finding](#finding)
- [Shared Helpers](#shared-helpers)
<!-- /contents -->

```python
import animPolish2.iron as iron
import animPolish2.inflate as inflate
```

Iron attributes are named `iron_<n>_envelope` and `iron_<n>_iterations`, and Inflate attributes `inflate_<n>`. Functions that take an Iron attribute accept either one. A Name takes the place of `<n>`. Inflate uses Iron's rename, delete, and lookup functions, and the `pattern` and `label` arguments determine which kind a function works on. The defaults cover both.

## Creating

| Function | Description |
| --- | --- |
| `iron.run_sel(hideData=True, smooth=3, its=10, name='')` | Create Iron, on the selected meshes or curves. If vertices, edges, faces, or CVs are selected, all other vertices are flooded to 0. |
| `iron.run(geo, verts=None, hideData=True, smooth=3, its=10, name='')` | An Iron on one mesh or curve. `verts` is a list of vertex or CV names to keep. The rest are flooded to 0. Returns `True` if it was made. Not an undo chunk on its own. |
| `inflate.run_sel(value=0.1, hideData=True, smooth=3, name='')` | Create Inflate, on the selected meshes. If vertices, edges, or faces are selected, all other vertices are flooded to 0. |
| `inflate.run(geo, value=0.1, verts=None, hideData=True, smooth=3, name='')` | An Inflate on one mesh. `verts` is a list of vertex names to keep. The rest are flooded to 0. Returns `True` if it was made. Not an undo chunk on its own. |
| `inflate.orig_driven(shape)` | `True` if something animated feeds the bottom of the mesh's stack, such as an Alembic cache. Those get a `textureDeformer` instead of a `morph`. |

`its` is the starting value of the Iron's Iterations attribute, `value` is the starting value of the Inflate attribute, and `smooth` is Smooth Map.

## Editing

| Function | Description |
| --- | --- |
| `iron.rename_iron_sel(name, pattern=iron.IRON_OR_INFLATE, label='Iron or Inflate', color=iron.BAR_COLOR)` | Renames the Irons and Inflates selected in the channel box, along with their nodes. Returns the `(mesh, attr)` pairs that were renamed. |
| `iron.delete_sel(pattern=iron.IRON_OR_INFLATE, label='Iron/Inflate', color=iron.BAR_COLOR)` | Deletes the Irons and Inflates selected in the channel box. |
| `iron.delete_attr(geo, a)` | Deletes one Iron or Inflate by its attribute, with its nodes, attributes, and their keys. An Iron or Inflate stacked on top of it is reconnected. Not an undo chunk on its own. |

`color` is the RGB color of the viewport message. Pass `inflate.PATTERN` as `pattern` to work on Inflates only, or `iron.IRON_ATTR` for Irons only.

## Finding

| Function | Returns |
| --- | --- |
| `iron.iron_attrs(geo, a)` | All the attributes of the Iron that `a` belongs to. Any other attribute is returned on its own. |
| `iron.related(geo, a)` | Everything an Iron or Inflate drives, as `(nodes, polys, deformers, dups)`: All the driven nodes, the `polyMoveVertex` of a morph Inflate, the deformers (an Iron's deltaMush or curve blendShape, or an Inflate's morph or textureDeformer), and any duplicates (an Inflate's morph target). |
| `iron.nice_name(a)` | The channel box name of an Iron or Inflate attribute, like `'Iron 1'`, `'Iron 1 Iterations'`, or `'Inflate 1'`. |

## Shared Helpers

Code that most of the tools use lives in its own module:

```python
import animPolish2.shared as shared
```

| Function | Returns |
| --- | --- |
| `shared.cb_sel(pattern, label, single=False, base=None, quiet=False, keep=None)` | `(mesh, attr)` pairs for the attributes selected in the channel box that match `pattern`, each one swapped for its `main_attr`. With `single`, a selected mesh with only one of that tool counts when no attributes are selected, and a selected custom attribute that doesn't match stops it. `base` gives a tool's main attribute, like `smear.base`, and `keep(geo, attr)` determines which ones `single` counts, like only Glue To Mesh Glues. `quiet` skips the warnings, and `label` names the tool in them. Every tool uses this to read the channel box. |
| `shared.main_attr(geo, a)` | The attribute that represents the whole Iron, Glue, or Repel: an Iron's Envelope attribute, even if `a` is its Iterations one, a Glue's own attribute, even if `a` is its Shrink one, and a Repel's own attribute, even if `a` is its Iron one. Any other attribute is returned as it is. |
| `shared.blended(geo, a)` | The blendShapes, duplicates, and history of a Subdue, Smear, Repel, or Glue. |
| `shared.flood(verts, bs, smooth=3)` | Sets a deformer's weights to 1 on the vertices and 0 everywhere else, then smooths them. What every tool does with selected vertices. |
| `shared.key_blend(bs, st, end, frames, plug=None)` | Keys a blendShape's weight to ease in over `frames` at the start and out at the end. `plug` keys another attribute instead of the first weight. |
| `shared.cache_dir(tool, make=True)` | The cache folder for a tool, like `'smear'`, in the scene's folder in the Scene Data Path from Settings. `None` if the scene isn't saved. |
| `shared.sweep_caches()` | Deletes Smear, Subdue, Repel, Jiggle, and Bake-n-Blend cache files made since Maya was opened that the scene no longer uses and no scene was saved with. Runs on save with Script Jobs on. |
| `shared.custom_name(text)` | Strips a Name down to letters and numbers. |
| `shared.next_num(geo, prefix)` | The next free number for a new attribute. |
| `shared.repaint_cb()` | Redraws the channel box. Call it after changing the Nice names of attributes it's showing, since it keeps drawing the old ones until something repaints it. |

```python
import maya.cmds as cmds
import animPolish2.iron as iron

cmds.select('face_GEO.vtx[100:140]')
iron.run_sel(its=5, name='cheeks')
```
