<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Creating](#creating)
  - [Updating](#updating)
  - [Finding Smears](#finding-smears)
  - [Relinking Caches](#relinking-caches)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to smear meshes back towards where they were earlier, with Simple or Advanced Smears. Import the module with `import animPolish2.smear as smear`.

# Technical Documentation

## Naming

Every Smear is `smear_<n>` with a `smear_<n>_delay`, Simple or Advanced, and a Name takes the place of `<n>`. The names never change with the type or parameters. The type is the `smearAdvanced` attribute on the Smear's blendShape, and the nice name ends in `(Adv)` or `(Smpl)`.

The functions that read the channel box take the attribute selected there.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, smooth=3, hideData=True, advanced=False, ease=1, name='', directional=False, stretch=0, blend=0, st=None, end=None, smoothness=1.0, deform='', flood='', range_mode=None)` | Smears the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. `ease`, `directional`, `stretch`, and `smoothness` only apply to Advanced Smears, and `blend` is Blend Start/End. `deform` and `flood` are Evaluated Verts and Flood Verts text, like `'tail_GEO.vtx[0:40]'`. Returns the cache duplicates. |
| `convert_sel(ease=1, directional=False, stretch=0, blend=0, smoothness=1.0)` | Convert Simple <--> Advanced on the Smears selected in the channel box. The attribute names are preserved. |
| `to_advanced(geo, a, ease, directional=False, stretch=0, blend=0, smoothness=1.0)` | Turns one Simple Smear into an Advanced one. |
| `to_simple(geo, a)` | Turns one Advanced Smear into a Simple one. |

## Updating

| Function | Description |
| --- | --- |
| `update_sel(toEnd=False, st=None, end=None, changes=None, points=None, range_mode=None, keep=False)` | Re-Bake + Re-Eval. Bakes the selected Smears again from the current animation, over `st` to `end` or their saved range. `toEnd` moves them to the end of the deformer stack first, `keep` is Update Cache From Frame Range, `changes` is a dict of `retime` parameters for the Advanced ones, and `points` is Update Evaluated Verts On Re-Eval, like `{'deform': '', 'flood': '', 'smooth': 3}`. Returns the `(mesh, attr)` pairs it updated. |
| `update(geo, a, st=None, end=None, toEnd=False, changes=None, points=None, keep=False)` | The same for one Smear. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(changes=None, points=None)` | Re-Eval. Updates the selected Advanced Smears from their caches with `changes`, a dict of `ease`, `directional`, `stretch`, `blend`, and `smoothness`, without baking the animation again. Smears where nothing changed are skipped, and so are Simple Smears unless `points` gives them new vertices. Returns the `(mesh, attr)` pairs it updated. |
| `retime(geo, a, ease=None, directional=None, stretch=None, blend=None, smoothness=None)` | Updates one Advanced Smear from its cache. `None` keeps the saved value. |
| `blend_sel(frames)` | Update Blend Keys on Simple and Advanced Smears, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Smears. |
| `delete_sel()` | Deletes the selected Smears. The cache files stay on disk. |

## Finding Smears

| Function | Returns |
| --- | --- |
| `is_advanced(geo, a)` | `True` if the Smear is an Advanced Smear. |
| `base(a)` | The main Smear attribute that a delay attribute belongs to. |
| `cached_range(geo, a)` | The `(start, end)` a Smear was cached over. |
| `stored(bs)` | An Advanced Smear's saved parameters, from its blendShape, as a dict of `ease`, `directional`, `smoothness`, `stretch`, and `blend`. |

## Relinking Caches

Relink Moved Caches, in the General menu, lives in `smear` too.

| Function | Description |
| --- | --- |
| `moved_count()` | How many Smear, Subdue, Bake-N-Blend, and Repel caches point at files that are gone but can be fixed. Changes nothing. |
| `relink(dups=None, rebuild=True)` | Points those caches at the same files in this scene's Scene Data folder, with a new AlembicNode for each. With `rebuild`, a missing processed Advanced Smear file is made again from its original. Returns `(fixed, missing)`. |

## Example

```python
import maya.cmds as cmds
import animPolish2.smear as smear

cmds.select('tail_GEO')
smear.run(delay=2, advanced=True, ease=1.5, stretch=3, blend=2)
```
