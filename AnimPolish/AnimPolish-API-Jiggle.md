<!-- contents -->
**Contents**

- [Saved On The blendShape](#saved-on-the-blendshape)
- [Creating](#creating)
- [Updating](#updating)
- [Finding Jiggles](#finding-jiggles)
<!-- /contents -->

```python
import animPolish2.jiggle as jiggle
```

Every Jiggle is `jiggle_<n>`, Simple or Advanced. A Name takes the place of `<n>`. The name never changes with the type or parameters. The attribute drives the envelope of the Jiggle's blendShape, named like `belly_GEO_1_Jgl_Bs`, and the nice name ends in `(Adv)` or `(Smpl)`. The functions that read the channel box take the attribute selected there. In the functions below, `geo` is the mesh or curve, `a` is its Jiggle attribute, and `bs` is the Jiggle's blendShape.

A Simple Jiggle's blendShape has three targets, aliased `jiggleX`, `jiggleY`, and `jiggleZ`, with the spring keyed on their weights. An Advanced Jiggle's blendShape has one target, a hidden duplicate named like `belly_GEO_1_Jgl` in `anipol_jiggle_Grp`, that plays its cache through an AlembicNode.

## Saved On The blendShape

| Attribute | Holds |
| --- | --- |
| `jiggleAdvanced` | On for an Advanced Jiggle. |
| `jiggleStrength`, `jiggleSettle`, `jiggleBounces`, `jiggleMaxStretch`, `jiggleSubdue`, `jiggleBlend` | The parameters. Max Stretch is in scene units, and `jiggleSubdue` is Subdue Motion in frames. |
| `jiggleStart`, `jiggleEnd` | The baked range, including Cache Handle Frames. |
| `rangeMode`, `rangeStart`, `rangeEnd` | The Frame Range it was made or last updated with, which the eyedropper loads. |
| `jiggleDeformVerts`, `jiggleFloodVerts` | The Evaluated Verts and Flood Verts. |
| `jiggleDriverVert`, `jiggleRaw`, `jiggleTimes` | Simple only. The driver vertex index, and its baked motion with the sample times. Each sample is 12 values: the world position, then the mesh's inverse matrix. |

## Creating

| Function | Description |
| --- | --- |
| `run(advanced=False, settle=12, bounces=2, strength=1, stretch=0, subdue=0, blend=0, smooth=3, hideData=True, name='', st=None, end=None, deform='', flood='', range_mode=None)` | Jiggles the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. A Simple Jiggle needs one vertex or CV selected on each. `strength` sets how far it swings, 1 being the default size, while `settle` and `bounces` only change the timing. `subdue` is Subdue Motion, the frames the motion is blurred over before the spring follows it. `blend` is Blend Start/End, and `deform` and `flood` are Evaluated Verts and Flood Verts text, like `'belly_GEO.vtx[0:40]'`. `range_mode` is the Frame Range mode to save, `'Playback Range'`, `'Animation Range'`, or `'Custom'`. Returns the jiggled meshes. |
| `convert_sel()` | Convert Simple <--> Advanced on the Jiggles selected in the channel box. A new Simple Jiggle follows the vertex selected on its mesh, or the one it used before. |
| `to_advanced(geo, a)` | Turns one Simple Jiggle into an Advanced one. |
| `to_simple(geo, a, driver)` | Turns one Advanced Jiggle into a Simple one that follows vertex index `driver`. |

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, points=None, range_mode=None, keep=False, changes=None)` | Re-Bake + Re-Eval. Bakes the selected Jiggles again from the current animation. `st` and `end` are the new range, or each one's saved range if left out. `points` is Update Evaluated Verts On Re-Eval, as a dict like `{'deform': '', 'flood': '', 'smooth': 3}`. `keep` reuses the frames already baked and only works out new ones, which is Update Cache From Frame Range. `changes` is a dict of new parameters, like `settings_sel` takes, or `None` to keep each one's own. Returns the `(mesh, attr)` pairs it updated. |
| `update(geo, a, st=None, end=None, points=None, keep=False, changes=None)` | The same for one Jiggle. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(changes=None, points=None)` | Re-Eval. Updates the selected Jiggles from their baked motion with `changes`, a dict of `strength`, `settle`, `bounces`, `stretch`, `subdue`, and `blend`, without baking the animation again. Jiggles where nothing changed are skipped. `points` is like `update_sel`'s. Returns the `(mesh, attr)` pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Jiggles and updates them from their baked motion, even when nothing changed. Takes the same keys as `reeval_sel`. Pass only what should change. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `apply(geo, a)` | Works the spring out again from one Jiggle's baked motion and saved parameters, without baking again. |
| `rename_sel(name)` | Renames the selected Jiggles and their nodes. |
| `delete_sel()` | Deletes the selected Jiggles. The cache files stay on disk. |
| `delete(geo, a)` | Deletes one Jiggle and its nodes. |

## Finding Jiggles

| Function | Returns |
| --- | --- |
| `cb_sel(single=False)` | The `(geo, a)` pairs selected in the channel box. With `single`, a selected mesh with only one Jiggle counts when no attributes are selected. |
| `node(geo, a)` | The Jiggle's blendShape. |
| `is_advanced(geo, a)` | `True` if the Jiggle is an Advanced Jiggle. |
| `dups_of(geo, a)` | An Advanced Jiggle's cache duplicate, as a list. |
| `stored(bs)` | The saved parameters, as a dict of `settle`, `bounces`, `strength`, `stretch`, `subdue`, and `blend`. |
| `get_range(bs)` | The `(start, end)` the Jiggle was baked over. |
| `get_driver(bs)` | A Simple Jiggle's driver vertex index, or `None`. |
| `spring_offsets(frames, settle, bounces, step=1.0)` | How far a spring lags behind or swings past the frames, on each frame. `frames` is a list of value lists, `step` frames apart. |
| `sized_offsets(frames, settle, bounces, strength, step=1.0, subdue=0)` | The same, scaled so `strength` alone sets the size of the biggest swing, and with the frames blurred over `subdue` frames first. The Jiggles and Transform Jiggle use this. |

```python
import maya.cmds as cmds
import animPolish2.jiggle as jiggle

# Simple, following one vertex
cmds.select('belly_GEO.vtx[812]')
jiggle.run(settle=10, bounces=2, blend=2)

# Advanced, on part of the mesh
cmds.select('cheeks_GEO')
jiggle.run(advanced=True, settle=16, bounces=3, deform='cheeks_GEO.vtx[0:240]')
```
