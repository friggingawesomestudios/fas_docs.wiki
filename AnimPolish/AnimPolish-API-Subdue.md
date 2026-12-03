
```python
import animPolish2.subdue as subdue
```

Subdue attributes are named `subdue<n>`, or `subdue_<name>` with a Name. The functions that read the channel box take the attribute selected there.

| Function | Description |
| --- | --- |
| `run(rate=4, smooth=3, hideData=True, name='', st=None, end=None, blend=0, denoise=False, deform='', flood='', range_mode=None)` | Subdues the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. `rate` is Subdue Motion, and 0 skips the blur. `denoise` removes one or two frame pops first. `blend` is Blend Start/End. `deform` and `flood` are Evaluated Verts and Flood Verts text, like `'body_GEO.vtx[0:40] body_GEO.vtx[52]'`: only the Evaluated Verts get subdued, and the weights are flooded to the Flood Verts, or to the Evaluated Verts if it's empty. Returns the cache duplicates. |
| `reevaluate_sel(rate=4, denoise=False, st=None, end=None, points=None, range_mode=None)` | Re-Bake + Re-Eval. Bakes the Subdues selected in the channel box again from the current animation. `rate` or `denoise` set to `None` keep each Subdue's own. `st` and `end` are a new frame range, or their saved one if left out, and `range_mode` is the mode saved with it. `points` is Update Evaluated Verts On Re-Eval, as a dict like `{'deform': '', 'flood': '', 'smooth': 3}`. Painted weights, blend keys, and names are preserved unless the verts change. Returns the `(mesh, attr)` pairs it updated. |
| `reevaluate(geo, a, rate=4, denoise=False, st=None, end=None, points=None)` | The same for one Subdue. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(rate=None, denoise=None, points=None)` | Re-Eval. Smooths the Subdues selected in the channel box again from the raw motion their last bake saved, without baking the animation again. Parameters left as `None` keep each Subdue's own, and Subdues where nothing changed are skipped. Subdues with no saved raw motion get baked again. Returns the `(mesh, attr)` pairs it updated. |
| `reeval(geo, a, rate=None, denoise=None, points=None)` | The same for one Subdue. Returns `True` when done, `None` when nothing changed, `'bake'` when there's no saved raw motion, and `False` when it was skipped. |
| `stored_settings(bs)` | A Subdue's saved parameters, from its blendShape, as a dict of `rate` (0 for Denoise only) and `denoise`. |
| `raw_path(bs)` | The file with the motion before smoothing, saved on the blendShape as `subdueRawFile`, or `None`. Re-Eval smooths from this file. |
| `select_high_freq(threshold=2, st=None, end=None)` | Select High Frequency Vertices on the selected meshes or curves, from `st` to `end` (the playback range by default). Lower `threshold` values select more vertices. Returns the vertices. The UI button also loads them into Evaluated Verts, and the next Create Subdue uses a Smooth Map of 0. |
| `blend_sel(frames)` | Update Keys, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Subdues to `subdue_<name>`. |
| `delete_sel()` | Deletes the selected Subdues. The cache files stay on disk. |

Mode in the UI maps to the arguments like this: Subdue Motion is `rate` with `denoise=False`, Denoise is `rate=0` with `denoise=True`, and Subdue Motion + Denoise is both.

```python
import maya.cmds as cmds
import animPolish2.subdue as subdue

cmds.select('cape_GEO')
subdue.run(rate=6, blend=4, name='cape')
```
