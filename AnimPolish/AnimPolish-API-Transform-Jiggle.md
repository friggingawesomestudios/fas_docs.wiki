<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Creating](#creating)
  - [Updating](#updating)
  - [Finding Transform Jiggles](#finding-transform-jiggles)
  - [Arc Tracker](#arc-tracker)
<!-- /contents -->

# Overview

Python functions to delay a transform's animation, such as a Sticky Mod or control, with optional drag and settle, and to draw Arc Tracker curves along the path of a vertex, face, or transform over time. Import the modules with `import animPolish2.transformJiggle as transformJiggle` and `import animPolish2.arcTracker as arcTracker`.

# Technical Documentation

## Naming

Transform Jiggle attributes are named `transformJiggle_<n>`, for both Simple and Advanced, with a Name in place of `<n>`. Each has `_delay`, `_translate`, and `_rotate` attributes, plus `_minX` to `_maxZ` if translate limits were added.

The type is saved on the duplicate, in its `transformJiggleAdvanced` attribute, and the nice name ends in `(Smpl)` or `(Adv)`. The duplicate is named like `tail_ctrl_1_Tjgl`, in `anipol_transformJiggle_Grp`, and holds the parameters, like `transformJiggleSubdue` and `transformJiggleSubdueDriven`.

The functions that read the channel box take the attribute selected there. In the functions below, `x` is the transform and `a` is its Transform Jiggle attribute.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, hideData=True, advanced=False, overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0, blend=0, name='', limits=False, limit=100, st=None, end=None, range_mode=None)` | Jiggles the selected transforms from `st` to `end` (the playback range by default), as one undo. `overlap` (Drag), `settle`, `bounces`, `strength`, `subdue`, and `driven` only apply to Advanced ones. `limits` is Add Translate Limits On Create, starting `limit` away. Returns the jiggled transforms. |
| `convert_sel(overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0)` | Convert Simple <--> Advanced on the Transform Jiggles selected in the channel box. New Advanced ones get these parameters. The attribute names stay the same. |

- `strength` sets how far the settle swings, while `settle` and `bounces` only change the timing.
- `subdue` is Subdue Driver Motion, the frames the motion is smoothed over before the spring follows it. `driven` is Subdue Driven Motion, the frames the finished jiggle is smoothed over.
- `blend` is Blend Start/End.
- `range_mode` is the Frame Range mode saved with `st` and `end`: `'Playback Range'`, `'Animation Range'`, or `'Custom'`. It's saved on the duplicate as `rangeMode`, `rangeStart`, and `rangeEnd`.

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, range_mode=None, keep=False, changes=None)` | Re-Bake + Re-Eval. Bakes the selected Transform Jiggles, and the ones that depend on them, again from the current animation, over `st` to `end` or each one's own range. `keep` is Update Cache From Frame Range, and `changes` is a dict of new parameters like `reeval_sel` takes. Returns the `(transform, attr)` pairs it updated. |
| `reeval_sel(changes=None)` | Re-Eval. Updates the selected Advanced Transform Jiggles from their bakes with `changes`, a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend`, without baking the animation again. Ones where nothing changed are skipped, and Transform Jiggles that depend on them are baked again. Returns the pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Advanced Transform Jiggles and updates them from their bakes, even when nothing changed. Takes the same keys as `reeval_sel`. |
| `rebake(pairs, st=None, end=None, keep=False, rng=None, **changes)` | Bakes the `(transform, attr)` pairs again, with the Transform Jiggles that depend on them, without an undo chunk or selection. `rng` is the `(mode, start, end)` Frame Range to save on them. Returns every pair it baked. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `limits_sel(add=True, value=100)` | Add Translate Limits on the selected Transform Jiggles, starting `value` away, or Remove Translate Limits with `add=False`. They limit how far the transform can move from where it would be, in its parent's space. |
| `add_limits(x, a, value=100)` | Adds the `_minX` to `_maxZ` limit attributes to one Transform Jiggle. `transformJiggle.LIMIT_DEFAULT` is the default. |
| `rename_sel(name)` | Renames the selected Transform Jiggles. |
| `delete_sel()` | Deletes the selected Transform Jiggles. |
| `delete(x, a)` | Deletes one Transform Jiggle and its nodes. |
| `delete_all(x)` | Deletes every Transform Jiggle on a transform. |

## Finding Transform Jiggles

| Function | Returns |
| --- | --- |
| `all_jiggled()` | Every transform in the scene with a Transform Jiggle. |
| `chain(x)` | The transform's Transform Jiggle attributes, from the first one applied to the last. |
| `nodes(x, a)` | The Transform Jiggle's `(blendMatrix, duplicate)`, or `(None, None)`. |
| `is_advanced(x, a)` | `True` if the Transform Jiggle is Advanced. |
| `base(a)` | The main attribute that a delay, weight, or limit attribute belongs to. |
| `has_limits(x, a)` | `True` if the Transform Jiggle has translate limits. |
| `stored(dup)` | The saved parameters, from the duplicate, as a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend`. |

```python
import maya.cmds as cmds
import animPolish2.transformJiggle as transformJiggle

cmds.select('tail_ctrl')
transformJiggle.run(delay=2, advanced=True, overlap=1, settle=12, bounces=2, subdue=2, blend=2)
```

## Arc Tracker

```python
import animPolish2.arcTracker as arcTracker
```

Each arc is a linear Nurbs Curve ending in `_Arc`, with a CV at each sample and knots on the frame numbers, so parameter 12 is where it was on frame 12. Arcs go in `anipol_arcTracker_Grp`, and in the `arcTrackers_Lay` display layer with Create Layer on. Each arc saves its Frame Range on its transform, as `rangeMode`, `rangeStart`, and `rangeEnd`.

| Function | Description |
| --- | --- |
| `run_sel(interval=1.0, st=None, end=None, average=False, color=None, width=2, dots=True, through=False, layer=True, range_mode=None)` | Create Arc Tracker. Makes an arc for each selected vertex, edge, face, curve CV, or transform, sampled every `interval` frames from `st` to `end` (the playback range by default). `average` is Average Into One Arc, `color` is an RGB tuple (the first of `arcTracker.COLORS` if left out), `width` is Line Width, `dots` is Frame Dots, `through` is Click Through Arcs, and `layer` is Create Layer. Returns the arcs. |
| `update_sel(interval=1.0, st=None, end=None, range_mode=None)` | Re-Eval on the selected arcs, or on every arc if none are selected, from the current animation. Names, colors, and display attributes are preserved, and each arc keeps its own range unless `st` and `end` are given. |
| `range_sel(st, end, range_mode=None)` | Update Cache From Frame Range, on the selected arcs, or on every arc if none are selected. Each arc keeps its own interval, and only the frames it doesn't have yet are read from the animation. |
| `delete_sel()` | Deletes the selected arcs. |
| `select_all()` | Select All Arcs. |
| `select_sources()` | Select Associated Component, for the selected arcs. |
| `toggle_vis()` | Show/Hide Arcs. Shows or hides every arc at once. |
| `set_dots(on)` | Frame Dots, on every arc. The dots are the curve's CVs (`dispCV`), so they only show with CVs on in the viewport's Show menu. |
| `set_width(width)`, `set_through(on)` | Line Width and Click Through Arcs, on every arc. |
| `all_arcs()` | Every arc in the scene. |

```python
import maya.cmds as cmds
import animPolish2.arcTracker as arcTracker

cmds.select('nose_ctrl')
arcTracker.run_sel(interval=0.5, color=(0.2, 0.9, 1.0))
```
