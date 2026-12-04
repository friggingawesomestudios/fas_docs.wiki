<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming and Arguments](#naming-and-arguments)
  - [Creating](#creating)
  - [Updating](#updating)
    - [stage](#stage)
    - [points](#points)
  - [Finding Repels](#finding-repels)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to push the surface of a mesh away from a collider mesh, like footprints in snow, or a body against a mattress. Import the module with `import animPolish2.repel as repel`.

# Technical Documentation

## Naming and Arguments

Repel attributes are named `repel_<n>`, or `repel_<name>` with a Name, and show as `Repel 1 (Others)` in the channel box, with the Mode in brackets. A Repel made with Iron Deformation also gets `repel_<n>_iron`, shown as `Repel 1 (Others): Iron`. The functions that read the channel box take either one selected there. Each Repel's Mode, parameters, and vertices are saved on its blendShape. See [Repel](AnimPolish-Repel) for what each Mode and UI parameter does.

The arguments match the UI parameters, with the same defaults (`repel.GAP`, `repel.SOFTNESS`, `repel.EASE`, `repel.MOTION`, `repel.IRON_ITERATIONS`, `repel.SUBSTEPS`, and `repel.SMOOTH_MAP`):

- `motion` is Subdue Motion in frames, and Subdue Jitter runs with it. 0 turns both off.
- `substeps` is Iterations, `blend` is Blend Start/End, and `smooth` is Smooth Map.
- `iron` is Iron Deformation and `iron_its` its iterations. `persist` is Persistent Repel, and `persist_dir` its Direction: `'in'` holds pushes against the mesh's normals, and `'out'` along them.
- `st` and `end` default to the playback range, and `range_mode` is the Frame Range mode saved with them: `'Playback Range'`, `'Animation Range'`, or `'Custom'`.
- Field text is written the same as in the UI, like `'body_GEO.vtx[0:40] body_GEO.vtx[52]'`.

The scene has to be saved, since the push is cached in the Scene Data Path. Repel works on meshes only, not Nurbs Curves.

## Creating

Each one is a single undo, and returns the meshes that got a Repel.

| Function | Description |
| --- | --- |
| `run_multi(gap=GAP, softness=SOFTNESS, ease=EASE, hideData=True, name='', st=None, end=None, source='', target='', motion=MOTION, blend=0, flood='', iron=True, iron_its=IRON_ITERATIONS, range_mode=None, persist=False, persist_dir='in', substeps=SUBSTEPS, smooth=SMOOTH_MAP)` | Repel Others. Pushes the selected meshes out of `target`, the Collider Faces text, like `'body_GEO.f[0:400]'`, or a mesh name for the whole mesh. `target` is required and can hold multiple colliders. `source` is Evaluated Verts and `flood` is Flood Verts. |
| `run_auto(gap=GAP, softness=SOFTNESS, ease=EASE, hideData=True, name='', st=None, end=None, motion=MOTION, blend=0, deform='', flood='', neutral_on=False, neutral_frame=0, iron=True, iron_its=IRON_ITERATIONS, range_mode=None, persist=False, persist_dir='in', substeps=SUBSTEPS, smooth=SMOOTH_MAP)` | Repel Self (Auto), on each selected mesh. `deform` is Evaluated Verts, `flood` is Flood Verts, and `neutral_on` with `neutral_frame` is Custom Neutral Frame. |
| `run_single(side_a, side_b, gap=GAP, softness=SOFTNESS, ease=EASE, hideData=True, name='', st=None, end=None, motion=MOTION, blend=0, flood='', iron=True, iron_its=IRON_ITERATIONS, range_mode=None, persist=False, persist_dir='in', substeps=SUBSTEPS, smooth=SMOOTH_MAP)` | Repel Self (Manual). `side_a` and `side_b` are Evaluated Verts A and B text, on the same mesh. Nothing needs to be selected. |

## Updating

| Function | Description |
| --- | --- |
| `reevaluate_sel(gap=None, softness=None, ease=None, st=None, end=None, motion=None, stage='bake', neutral_on=None, neutral_frame=None, points=None, iron=None, iron_its=None, range_mode=None, keep=False, persist=None, persist_dir=None, substeps=None)` | Re-Bake + Re-Eval with the default `stage='bake'`, or Re-Eval with `stage='repel'`, on the Repels selected in the channel box. `None` keeps each Repel's own parameters, and its saved range without `st` and `end`. `keep` is Update Cache From Frame Range. Returns the `(mesh, attr)` pairs it updated. |
| `reevaluate(geo, a, gap=None, softness=None, ease=None, st=None, end=None, motion=None, stage='bake', neutral_on=None, neutral_frame=None, points=None, iron=None, iron_its=None, keep=False, persist=None, persist_dir=None, substeps=None)` | The same for one Repel. `points` here is what `repel.field_points(points, geos)` returns. Returns `None` when a Re-Eval finds nothing changed. |
| `blend_sel(frames)` | Update Keys, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Repels and their nodes. |
| `delete_sel()` | Deletes the selected Repels. The cache files stay on disk. |

### stage

`'bake'` steps through the rig again. `'repel'` starts from the files the last bake saved, and skips Repels where nothing changed. `'subdue'` only redoes Subdue Jitter, Subdue Motion, Softness, Ease, and Persistent Repel. New `substeps`, new collider meshes, or a missing saved file always bake again.

### points

Update Components On Re-Eval, as a dict of the Mode, its field text, and Smooth Map, like `{'mode': 'multi', 'deform': '', 'faces': '', 'smooth': 5}`. `'single'` uses `'sideA'` and `'sideB'` in place of `'deform'`. Only Repels made with that Mode get the new vertices. New Evaluated Verts replace painted weights, new Collider Faces keep them, and an empty `'faces'` keeps the saved faces.

## Finding Repels

| Function | Returns |
| --- | --- |
| `stored(bs)` | A Repel's saved parameters, from its blendShape, as a dict of `mode`, `gap`, `softness`, `ease`, `motion`, `iron`, `ironIterations`, `persist`, `persistDir`, `substeps`, `start`, `end`, `neutralOn`, `neutralFrame`, the saved field text (`source`, `faces`, `flood`, `sideA`, `sideB`), `drivers` (the Repel Others collider shapes, with `None` for one that's gone), and its saved `files`. |
| `mode_of(geo, a)` | The Repel's Mode: `'multi'`, `'auto'`, or `'single'`. `repel.MODE_LABELS` has their UI names, in the same order as `repel.MODES`. |

`shared.blended(geo, a)` gives a Repel's blendShape, duplicate, and history. See [API: Iron](AnimPolish-API-Iron#shared-helpers).

## Example

```python
import maya.cmds as cmds
import animPolish2.repel as repel

# Push the shirt off the body
cmds.select(['shirt_GEO', 'body_GEO'])
repel.run_multi(gap=0.5, softness=3, target='body_GEO', name='shirt')

# Later, after the animation changes
cmds.select('shirt_GEO')
cmds.channelBox('mainChannelBox', e=True, select=['shirt_GEO.repel_shirt'])
repel.reevaluate_sel()
```
