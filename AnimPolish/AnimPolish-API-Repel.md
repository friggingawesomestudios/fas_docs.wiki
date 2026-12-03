<!-- contents -->
**Contents**

- [Creating](#creating)
- [Updating](#updating)
- [Finding Repels](#finding-repels)
<!-- /contents -->

```python
import animPolish2.repel as repel
```

Repel attributes are named `repel_<n>`, or `repel_<name>` with a Name, and show as `Repel 1 (Others)` in the channel box, with the Mode in brackets. A Repel made with Iron Deformation also gets `repel_<n>_iron`, shown as `Repel 1 (Others): Iron`, which blends the ironed result in. The functions that read the channel box take either one selected there. Each Repel's Mode, parameters, and verts are saved on its blendShape. See [Repel](AnimPolish-Repel) for what each Mode and UI parameter does.

`gap`, `softness`, `ease`, `motion`, `iron_its`, and `substeps` default to `repel.GAP`, `repel.SOFTNESS`, `repel.EASE`, `repel.MOTION`, `repel.IRON_ITERATIONS`, and `repel.SUBSTEPS`, the same as the UI. `motion` is Subdue Motion in frames, and Subdue Jitter runs with it. 0 turns both off. `substeps` is Iterations, the steps each frame is split into, and `blend` is Blend Start/End. `st` and `end` default to the playback range. Field text is written the same as in the UI, like `'body_GEO.vtx[0:40] body_GEO.vtx[52]'`. The scene has to be saved, since the push is cached in the Scene Data Path. Repel works on meshes only, not Nurbs Curves.

## Creating

| Function | Description |
| --- | --- |
| `run_multi(gap=1.0, softness=5, ease=0.0, hideData=True, name='', st=None, end=None, source='', target='', motion=4, blend=0, flood='', iron=True, iron_its=3, range_mode=None, persist=False, persist_dir='in', substeps=1)` | Repel Others. Pushes the selected meshes out of `target`, the Collider Faces text, like `'body_GEO.f[0:400]'`, or a mesh name like `'body_GEO'` for the whole mesh. It can hold faces or meshes from multiple colliders. `target` is required, and its meshes are left out of the selection. `source` is Evaluated Verts and `flood` is Flood Verts. |
| `run_auto(gap=1.0, softness=5, ease=0.0, hideData=True, name='', st=None, end=None, motion=4, blend=0, deform='', flood='', neutral_on=False, neutral_frame=0, iron=True, iron_its=3, range_mode=None, persist=False, persist_dir='in', substeps=1)` | Repel Self (Auto), on each selected mesh. `deform` is Evaluated Verts, `flood` is Flood Verts, and `neutral_on` with `neutral_frame` is Custom Neutral Frame. |
| `run_single(side_a, side_b, gap=1.0, softness=5, ease=0.0, hideData=True, name='', st=None, end=None, motion=4, blend=0, flood='', iron=True, iron_its=3, range_mode=None, persist=False, persist_dir='in', substeps=1)` | Repel Self (Manual). `side_a` and `side_b` are Evaluated Verts A and B text, on the same mesh. Nothing needs to be selected. |

Each one is a single undo, and returns the meshes that got a Repel.

## Updating

| Function | Description |
| --- | --- |
| `reevaluate_sel(gap=None, softness=None, ease=None, st=None, end=None, motion=None, stage='bake', neutral_on=None, neutral_frame=None, points=None, iron=None, iron_its=None, range_mode=None, keep=False, persist=None, persist_dir=None, substeps=None)` | Re-Bake + Re-Eval with the default `stage='bake'`, and Re-Eval with `stage='repel'`, on the Repels selected in the channel box. Parameters left as `None` keep what each Repel has, and so does its frame range without `st` and `end`. `points` is the fields that Update Components On Re-Eval sends. `keep` reuses the frames already baked and only bakes the new ones, the same as **Update Cache From Frame Range**. Returns the `(mesh, attr)` pairs it updated. |
| `reevaluate(geo, a, gap=None, softness=None, ease=None, st=None, end=None, motion=None, stage='bake', neutral_on=None, neutral_frame=None, points=None, iron=None, iron_its=None, keep=False, persist=None, persist_dir=None, substeps=None)` | The same for one Repel. `points` here is what `repel.field_points(points, geos)` returns. Returns `None` when a Re-Eval finds nothing changed. |
| `blend_sel(frames)` | Update Keys, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Repels, along with their nodes. |
| `delete_sel()` | Deletes the selected Repels. The cache files stay on disk. |

**stage.** `'bake'` steps through the rig again. `'repel'` is Re-Eval: it starts from the files the last bake saved, keeps the frame range, skips Repels where nothing changed, and skips to `'subdue'` on its own when Gap, Softness, and the neutral pose didn't change. `'subdue'` only redoes Subdue Jitter, Subdue Motion, Softness, Ease, and Persistent Repel. Each stage also redoes Iron Deformation, and when turning Iron Deformation off is the only change, that's all it does. New `substeps` or new collider meshes always bake again, and so does a missing saved file.

**iron, iron_its, persist, persist_dir.** `iron` is Iron Deformation, `iron_its` its iterations, and `persist` is Persistent Repel. `persist_dir` is its Direction: `'in'` holds pushes into the mesh, against its normals, and `'out'` holds them along the normals.

Each Repel saves the Frame Range it was made or last updated with on its blendShape, as `rangeMode`, `rangeStart`, and `rangeEnd`. `range_mode` is the mode saved with a new `st` and `end`: `'Playback Range'`, `'Animation Range'`, or `'Custom'`.

**points.** A dict of the Mode and its field text, like `{'mode': 'multi', 'deform': '', 'faces': ''}`, or `'sideA'` and `'sideB'` in place of `'deform'` for `'single'`. Only Repels made with that Mode get the new verts. For `'multi'`, `'faces'` is Collider Faces text, and an empty one keeps the saved faces. New Evaluated Verts replace painted weights, and new Collider Faces keep them. Flood Verts aren't updated.

## Finding Repels

| Function | Returns |
| --- | --- |
| `stored(bs)` | A Repel's saved parameters, from its blendShape, as a dict of `mode`, `gap`, `softness`, `ease`, `motion`, `iron`, `ironIterations`, `persist`, `persistDir`, `substeps`, `start`, `end`, the Custom Neutral Frame (`neutralOn`, `neutralFrame`), the saved field text (`source`, `faces`, `flood`, `sideA`, `sideB`), `drivers` (the Repel Others collider shapes, in order, with `None` for one that's gone), and the paths of its saved `files`. |
| `mode_of(geo, a)` | The Repel's Mode: `'multi'`, `'auto'`, or `'single'`. `repel.MODE_LABELS` has their UI names, in the same order as `repel.MODES`. |

`shared.blended(geo, a)` gives a Repel's blendShape, duplicate, and history. See [API: Iron](AnimPolish-API-Iron#shared-helpers).

```python
import maya.cmds as cmds
import animPolish2.repel as repel

# Push the shirt off the body
cmds.select(['shirt_GEO', 'body_GEO'])
repel.run_multi(gap=0.5, softness=3, name='shirt')

# Later, after the animation changes
cmds.select('shirt_GEO')
cmds.channelBox('mainChannelBox', e=True, select=['shirt_GEO.repel_shirt'])
repel.reevaluate_sel()
```
