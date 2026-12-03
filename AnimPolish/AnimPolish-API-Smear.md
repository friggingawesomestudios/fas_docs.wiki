<!-- contents -->
**Contents**

- [Creating](#creating)
- [Updating](#updating)
- [Finding Smears](#finding-smears)
<!-- /contents -->

```python
import animPolish2.smear as smear
```

Every Smear is `smear_<n>` with a `smear_<n>_delay`, Simple or Advanced. A Name takes the place of `<n>`. The names never change with the type or parameters. The type is the `smearAdvanced` attribute on the Smear's blendShape, and the nice name ends in `(Adv)` or `(Smpl)`. An Advanced Smear's speed ease is keyed on its blendShape's weight. The functions that read the channel box take the attribute selected there.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, smooth=3, hideData=True, advanced=False, ease=1, name='', directional=False, stretch=0, blend=0, st=None, end=None, smoothness=1.0, deform='', flood='', range_mode=None)` | Smears the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. `advanced` makes an Advanced Smear, and `ease`, `directional`, `stretch`, and `smoothness` only apply to those. `blend` is Blend Start/End. `deform` and `flood` are Evaluated Verts and Flood Verts text, like `'tail_GEO.vtx[0:40]'`: the weights are flooded to the Flood Verts, or to the Evaluated Verts if it's empty, and are 0 past the Evaluated Verts. Returns the cache duplicates. |
| `convert_sel(ease=1, directional=False, stretch=0, blend=0, smoothness=1.0)` | Convert Simple <--> Advanced on the Smears selected in the channel box. The attribute names are preserved. |
| `to_advanced(geo, a, ease, directional=False, stretch=0, blend=0, smoothness=1.0)` | Turns one Simple Smear into an Advanced one. |
| `to_simple(geo, a)` | Turns one Advanced Smear into a Simple one. |

## Updating

| Function | Description |
| --- | --- |
| `update_sel(toEnd=False, st=None, end=None, changes=None, points=None, range_mode=None, keep=False)` | Re-Bake + Re-Eval. Bakes the selected Smears, Simple or Advanced, again from the current animation. `toEnd` moves them to the end of the deformer stack first. `st` and `end` are the new range, or the saved range if left out, and `range_mode` is the mode saved with it. `keep` reuses the frames already cached and only caches the new ones, the same as **Update Cache From Frame Range**. `changes` is a dict of `retime` parameters for the Advanced ones. `points` is Update Evaluated Verts On Re-Eval, as a dict like `{'deform': '', 'flood': '', 'smooth': 3}`. Returns the `(mesh, attr)` pairs it updated. |
| `update(geo, a, st=None, end=None, toEnd=False, changes=None, points=None, keep=False)` | The same for one Smear. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(changes=None, points=None)` | Re-Eval. Updates the selected Advanced Smears from their caches with `changes`, a dict of `ease`, `directional`, `stretch`, `blend`, and `smoothness`, without baking the animation again. Pass only what should change. Smears where nothing changed are skipped, and so are Simple Smears unless `points` gives them new verts. `points` is like `update_sel`'s. Returns the `(mesh, attr)` pairs it updated. |
| `retime(geo, a, ease=None, directional=None, stretch=None, blend=None, smoothness=None)` | Updates one Advanced Smear from its cache. Parameters left as `None` keep their saved values. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. Runs on Simple and Advanced Smears. |
| `rename_sel(name)` | Renames the selected Smears. |
| `delete_sel()` | Deletes the selected Smears. The cache files stay on disk. |

## Finding Smears

| Function | Returns |
| --- | --- |
| `is_advanced(geo, a)` | `True` if the Smear is an Advanced Smear. |
| `base(a)` | The main Smear attribute that a delay attribute belongs to. |
| `cached_range(geo, a)` | The `(start, end)` a Smear was cached over. |
| `stored(bs)` | An Advanced Smear's saved parameters, from its blendShape, as a dict of `ease`, `directional`, `smoothness`, `stretch`, and `blend`. |

```python
import maya.cmds as cmds
import animPolish2.smear as smear

cmds.select('tail_GEO')
smear.run(delay=2, advanced=True, ease=1.5, stretch=3, blend=2)
```
