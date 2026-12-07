<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Saved On The blendShape](#saved-on-the-blendshape)
  - [Creating](#creating)
  - [Updating](#updating)
  - [Finding Blubbers](#finding-blubbers)
  - [Examples](#examples)
<!-- /contents -->

# Overview

Python functions to jiggle meshes on a spring when their motion changes, like a belly or cheeks after a landing. Import the module with `import animPolish2.jiggle as jiggle`.

# Technical Documentation

## Naming

Every Blubber is `jiggle_<n>`, Simple or Advanced, and a Name takes the place of `<n>`. The name never changes with the type or parameters. The attribute drives the envelope of the Blubber's blendShape, named like `belly_GEO_1_Blub_Bs`, and the nice name ends in `(Adv)` or `(Smpl)`.

A Simple Blubber's blendShape has three targets, aliased `jiggleX`, `jiggleY`, and `jiggleZ`, with the spring keyed on their weights. An Advanced Blubber's blendShape has one target, a hidden duplicate named like `belly_GEO_1_Blub` in `anipol_jiggle_Grp`, that plays its cache through an AlembicNode.

In the functions below, `geo` is the mesh or curve, `a` is its Blubber attribute, and `bs` is the Blubber's blendShape.

## Saved On The blendShape

| Attribute | Holds |
| --- | --- |
| `jiggleAdvanced` | On for an Advanced Blubber. |
| `jiggleStrength`, `jiggleSettle`, `jiggleBounces`, `jiggleMaxStretch`, `jiggleSubdue`, `jiggleBlend` | The parameters. Max Stretch is in scene units, and `jiggleSubdue` is Subdue Motion in frames. |
| `jiggleStart`, `jiggleEnd` | The baked range, including Cache Handle Frames. |
| `rangeMode`, `rangeStart`, `rangeEnd` | The Frame Range it was made or last updated with, which the eyedropper loads. |
| `jiggleDeformVerts`, `jiggleFloodVerts` | The Evaluated Verts and Flood Verts. |
| `jiggleDriverVert`, `jiggleRaw`, `jiggleTimes` | Simple only. The driver vertex index, and its baked motion with the sample times. |

## Creating

| Function | Description |
| --- | --- |
| `run(advanced=False, settle=12, bounces=2, strength=1, stretch=0, subdue=0, blend=0, smooth=3, hideData=True, name='', st=None, end=None, deform='', flood='', range_mode=None)` | Jiggles the selected meshes or curves from `st` to `end` (the playback range by default), as one undo. A Simple Blubber needs one vertex or CV selected on each. `strength` sets how far it swings, while `settle` and `bounces` only change the timing. `subdue` is Subdue Motion, `blend` is Blend Start/End, and `deform` and `flood` are Evaluated Verts and Flood Verts text. Returns the jiggled meshes. |
| `convert_sel()` | Convert Simple <--> Advanced on the Blubbers selected in the channel box. A new Simple Blubber follows the vertex selected on its mesh, or the one it used before. |
| `to_advanced(geo, a)` | Turns one Simple Blubber into an Advanced one. |
| `to_simple(geo, a, driver)` | Turns one Advanced Blubber into a Simple one that follows vertex index `driver`. |

`range_mode` on any function is the Frame Range mode to save: `'Playback Range'`, `'Animation Range'`, or `'Custom'`.

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, points=None, range_mode=None, keep=False, changes=None)` | Re-Bake + Re-Eval. Bakes the selected Blubbers again from the current animation, over `st` to `end` or each one's saved range. `points` is Update Evaluated Verts On Re-Eval, like `{'deform': '', 'flood': '', 'smooth': 3}`, `keep` is Update Cache From Frame Range, and `changes` is a dict of new parameters like `reeval_sel` takes. Returns the `(mesh, attr)` pairs it updated. |
| `update(geo, a, st=None, end=None, points=None, keep=False, changes=None)` | The same for one Blubber. `points` here is what `shared.reeval_points(points, geos)` returns. |
| `reeval_sel(changes=None, points=None)` | Re-Eval. Updates the selected Blubbers from their baked motion with `changes`, a dict of `strength`, `settle`, `bounces`, `stretch`, `subdue`, and `blend`, without baking the animation again. Blubbers where nothing changed are skipped. Returns the `(mesh, attr)` pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Blubbers and updates them from their baked motion, even when nothing changed. Takes the same keys as `reeval_sel`. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `apply(geo, a)` | Works out the spring again from one Blubber's baked motion and saved parameters. |
| `rename_sel(name)` | Renames the selected Blubbers and their nodes. |
| `delete_sel()` | Deletes the selected Blubbers. The cache files stay on disk. |
| `delete(geo, a)` | Deletes one Blubber and its nodes. |

## Finding Blubbers

| Function | Returns |
| --- | --- |
| `cb_sel(single=False)` | The `(geo, a)` pairs selected in the channel box. With `single`, a selected mesh with only one Blubber counts when no attributes are selected. |
| `node(geo, a)` | The Blubber's blendShape. |
| `is_advanced(geo, a)` | `True` if the Blubber is an Advanced Blubber. |
| `dups_of(geo, a)` | An Advanced Blubber's cache duplicate, as a list. |
| `stored(bs)` | The saved parameters, as a dict of `settle`, `bounces`, `strength`, `stretch`, `subdue`, and `blend`. |
| `get_range(bs)` | The `(start, end)` the Blubber was baked over. |
| `get_driver(bs)` | A Simple Blubber's driver vertex index, or `None`. |
| `spring_offsets(frames, settle, bounces, step=1.0)` | How far a spring lags behind or swings past the frames, on each frame. `frames` is a list of value lists, `step` frames apart. |
| `sized_offsets(frames, settle, bounces, strength, step=1.0, subdue=0)` | The same, scaled so `strength` alone sets the size of the biggest swing, with the frames smoothed over `subdue` frames first. Blubber and Whiplash use this. |

## Examples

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
