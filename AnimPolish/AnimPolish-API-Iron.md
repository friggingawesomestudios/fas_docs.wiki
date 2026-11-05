
```python
import animPolish2.iron as iron
import animPolish2.ironBake as ironBake
import animPolish2.growShrink as growShrink
```

Iron attributes are named `iron_<n>_envelope` and `iron_<n>_iterations` (a Baked Smooth only has the first), and Grow/Shrink attributes `growShrink_<n>`. Functions that take an Iron attribute accept either one, and older `iron_<n>` attributes too. A Custom Name takes the place of `<n>`. Grow/Shrink is built like Iron, so the two share most of their functions, and the `pattern` and `label` arguments pick which kind a function works on. The defaults cover both.

`dfrmverts` and `floodverts` are strings holding a list of vertex names, the way the fields store them, IE: `"['body_GEO.vtx[12]', 'body_GEO.vtx[13]']"`.

## Creating

| Function | Description |
| --- | --- |
| `iron.run_sel(hideData=True, smooth=3, its=1, autoComps=True, name='')` | Iron, in Live Smooth mode, on the selected meshes. Reads the Flood Vertices and Deformed Vertices fields from the UI, so it needs AnimPolish open. |
| `iron.run(geo, dfrmverts='', floodverts='', hideData=True, smooth=3, its=1, autoComps=False, name='')` | A Live Smooth Iron on one mesh. Returns `True` if it was made. Not an undo chunk on its own. |
| `ironBake.run_sel(hideData=True, smooth=3, its=1, autoComps=True, name='', dfrmverts='', floodverts='')` | Iron, in Baked Smooth mode, on the selected meshes over the playback range. Returns the cache duplicates. |
| `growShrink.run_sel(value=0.1, hideData=True, smooth=3, name='')` | Grow/Shrink on the selected meshes. If vertices, edges, or faces are selected, all other vertices get flooded to 0. |
| `growShrink.run(geo, value=0.1, verts=None, hideData=True, smooth=3, name='')` | A Grow/Shrink on one mesh. `verts` is a list of vertex names to keep, the rest get flooded to 0. Returns `True` if it was made. Not an undo chunk on its own. |
| `growShrink.orig_driven(shape)` | `True` if something animated feeds the bottom of the mesh's stack, like an Alembic cache. Those get a `textureDeformer` instead of a `morph`. |

## Editing

| Function | Description |
| --- | --- |
| `ironBake.reevaluate_sel(its=None, live=False)` | Re-Evaluate. Re-bakes the Baked Smooths picked in the channel box, or all of them on the selected meshes, with `its` Passes. With `live`, Live Smooth Irons get their Passes set too. |
| `ironBake.mute_sel()` | Mute Baked Smooth. |
| `iron.set_its(geo, a, its)` | Rebuilds a Live Smooth Iron's chain with `its` nodes, one per Pass. |
| `iron.comps_sel(mode, dfrmverts='', pattern=..., label=...)` | The Adjust Deformed Vertices buttons. `mode` is `'all'`, `'painted'`, or `'field'`. |
| `iron.rename_iron_sel(name, pattern=..., label=...)` | Renames the picked Irons and Grow/Shrinks. |
| `iron.delete_sel(pattern=..., label=...)` | Deletes the picked Irons and Grow/Shrinks. |
| `iron.remove(bs)` | Deletes one Iron or Grow/Shrink by its blendShape, with its nodes, attributes, and their keys. Anything stacked on top of it gets reconnected. |

## Finding

| Function | Returns |
| --- | --- |
| `iron.is_baked(geo, a)` | `True` if the Iron is a Baked Smooth. |
| `iron.iron_attrs(geo, a)` | All the attributes of the Iron that `a` belongs to. |
| `iron.related(geo, a)` | Everything a Live Smooth Iron or Grow/Shrink drives: all the nodes, the poly nodes, the deformers, and any duplicates (including a Grow/Shrink's morph target). |

## Shared Helpers

Code that most of the tools use lives in its own module:

```python
import animPolish2.shared as shared
```

| Function | Returns |
| --- | --- |
| `shared.cb_sel(pattern, label)` | `(mesh, attr)` pairs for the attributes picked in the channel box that match `pattern`. Every tool uses this to read the channel box. |
| `shared.main_attr(geo, a)` | The attribute that stands for the whole Iron: the Envelope one, even if `a` is the Iterations one. Any other attribute comes back as it is. |
| `shared.blended(geo, a)` | The blendShapes, duplicates, bases, and history of a Subdue, Smear, Wrap, or Baked Smooth Iron. |
| `shared.flood(verts, bs, smooth=3)` | Sets a blendShape's weights to 1 on the vertices and 0 everywhere else, then smooths them. What every tool does with selected vertices. |
| `shared.key_blend(bs, st, end, frames)` | Keys a blendShape's envelope to ease in over `frames` at the start and out at the end. |
| `shared.cache_dir(tool, make=True)` | The cache folder for a tool, like `'smear'`, in the scene's folder in the Scene Data Path from Settings. `None` if the scene isn't saved, with a warning. |
| `shared.sweep_caches()` | Deletes Smear, Subdue, and Bake-n-Blend cache files made since Maya was opened that the scene no longer uses and no scene was saved with. Runs on save with Script Jobs on. |
| `shared.custom_name(text)` | Cleans a Custom Name down to letters and numbers. |
| `shared.next_num(geo, prefix)` | The next free number for a new attribute. |

```python
import maya.cmds as cmds
import animPolish2.ironBake as ironBake

cmds.select('face_GEO')
ironBake.run_sel(its=3, name='cheeks', floodverts="['face_GEO.vtx[100:140]']")
```
