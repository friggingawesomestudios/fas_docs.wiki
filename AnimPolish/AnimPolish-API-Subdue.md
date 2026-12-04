<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming and Modes](#naming-and-modes)
  - [Functions](#functions)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to smooth out jitter and pops in a mesh's motion, such as from a noisy simulation or rushed animation. Import the module with `import animPolish2.subdue as subdue`.

# Technical Documentation

## Naming and Modes

Subdue attributes are named `subdue<n>`, or `subdue_<name>` with a Name. The functions that read the channel box take the attribute selected there.

The UI's Mode maps to the arguments like this: Subdue Motion is `rate` with `denoise=False`, Denoise is `rate=0` with `denoise=True`, and Both is `rate` with `denoise=True`.

## Functions

| Function | Description |
| --- | --- |
| `run(rate=4, smooth=3, hideData=True, name='', st=None, end=None, blend=0, denoise=False, deform='', flood='', range_mode=None)` | Subdues the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. `rate` is Subdue Motion, `denoise` reduces high-frequency vertex pops first, and `blend` is Blend Start/End. `deform` and `flood` are Evaluated Verts and Flood Verts text, like `'body_GEO.vtx[0:40] body_GEO.vtx[52]'`. Returns the cache duplicates. |
| `reevaluate_sel(rate=4, denoise=False, st=None, end=None, points=None, range_mode=None)` | Re-Bake + Re-Eval. Bakes the Subdues selected in the channel box again from the current animation. `None` keeps each Subdue's own `rate` or `denoise`, and its saved range without `st` and `end`. `points` is Update Evaluated Verts On Re-Eval, as a dict like `{'deform': '', 'flood': '', 'smooth': 3}`. Returns the `(mesh, attr)` pairs it updated. |
| `reevaluate(geo, a, rate=4, denoise=False, st=None, end=None, points=None)` | The same for one Subdue. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(rate=None, denoise=None, points=None)` | Re-Eval. Smooths the selected Subdues again from the raw motion their last bake saved, without baking the animation again. Subdues where nothing changed are skipped, and ones with no saved raw motion get baked again. Returns the `(mesh, attr)` pairs it updated. |
| `reeval(geo, a, rate=None, denoise=None, points=None)` | The same for one Subdue. Returns `True` when done, `None` when nothing changed, `'bake'` when there's no saved raw motion, and `False` when it was skipped. |
| `stored_settings(bs)` | A Subdue's saved parameters, from its blendShape, as a dict of `rate` (0 for Denoise only) and `denoise`. |
| `raw_path(bs)` | The file with the motion before smoothing, saved on the blendShape as `subdueRawFile`, or `None`. |
| `select_high_freq(threshold=2, st=None, end=None)` | Select High Frequency Vertices on the selected meshes or curves. Lower `threshold` values select more vertices. Returns the vertices. |
| `blend_sel(frames)` | Update Keys, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Subdues to `subdue_<name>`. |
| `delete_sel()` | Deletes the selected Subdues. The cache files stay on disk. |

## Example

```python
import maya.cmds as cmds
import animPolish2.subdue as subdue

cmds.select('cape_GEO')
subdue.run(rate=6, blend=4, name='cape')
```
