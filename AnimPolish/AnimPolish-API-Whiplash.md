<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Creating](#creating)
  - [Updating](#updating)
  - [Finding Whiplashes](#finding-whiplashes)
  - [Arc Rider](#arc-rider)
<!-- /contents -->

# Overview

Python functions to delay a transform's animation, such as a Sticky Mod or control, with optional drag and settle, and to draw Arc Rider curves along the path of a vertex, face, or transform over time. Import the modules with `import animPolish2.whiplash as whiplash` and `import animPolish2.arcTracker as arcTracker`.

# Technical Documentation

## Naming

Whiplash attributes are named `whiplash_<n>`, for both Simple and Advanced, with a Name in place of `<n>`. Each has `_delay`, `_translate`, and `_rotate` attributes, plus `_minX` to `_maxZ` if translate limits were added.

The type is saved on the duplicate, in its `whiplashAdvanced` attribute, and the nice name ends in `(Smpl)` or `(Adv)`. The duplicate is named like `tail_ctrl_1_Whip`, in `anipol_whiplash_Grp`, and holds the parameters, like `whiplashSubdue` and `whiplashSubdueDriven`.

The functions that read the channel box take the attribute selected there. In the functions below, `x` is the transform and `a` is its Whiplash attribute.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, hideData=True, advanced=False, overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0, blend=0, name='', limits=False, limit=100, st=None, end=None, range_mode=None)` | Jiggles the selected transforms from `st` to `end` (the playback range by default), as one undo. `overlap` (Drag), `settle`, `bounces`, `strength`, `subdue`, and `driven` only apply to Advanced ones. `limits` is Add Translate Limits On Create, starting `limit` away. Returns the jiggled transforms. |
| `convert_sel(overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0)` | Convert Simple <--> Advanced on the Whiplashes selected in the channel box. New Advanced ones get these parameters. The attribute names stay the same. |

- `strength` sets how far the settle swings, while `settle` and `bounces` only change the timing.
- `subdue` is Subdue Driver Motion, the frames the motion is smoothed over before the spring follows it. `driven` is Subdue Driven Motion, the frames the finished jiggle is smoothed over.
- `blend` is Blend Start/End.
- `range_mode` is the Frame Range mode saved with `st` and `end`: `'Playback Range'`, `'Animation Range'`, or `'Custom'`. It's saved on the duplicate as `rangeMode`, `rangeStart`, and `rangeEnd`.

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, range_mode=None, keep=False, changes=None, inherit=None, style=None, axis='auto', pairs=None, share_attrs=None, simulate=None)` | Re-Bake + Re-Eval. Bakes the selected Whiplashes, and the ones that depend on them, again from the current animation, over `st` to `end` or each one's own range. `keep` is Update Cache From Frame Range, and `changes` is a dict of new parameters like `reeval_sel` takes. `inherit`, `style`, `axis`, `share_attrs`, and `simulate` work like in `reeval_sel`, and `pairs` replaces the selection. Returns the `(transform, attr)` pairs it updated. |
| `reeval_sel(changes=None, style=None, axis='auto', pairs=None, inherit=None, share_attrs=None, simulate=None)` | Re-Eval. Updates the selected Advanced Whiplashes from their bakes with `changes`, a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend`, without baking the animation again. `style` and `axis` switch their Rotation Style and Aim Axis. `inherit` ('parent' or 'root') switches Inherit Chain Motion From on any selected Whiplash, baking just those again, and `share_attrs` and `simulate` set their chains' Shared Chain Attrs On Roots and Always Emulate Hierarchy. `None` keeps each one's own. `pairs` replaces the selection. Ones where nothing changed are skipped, and Whiplashes that depend on them are baked again. Returns the pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Advanced Whiplashes and updates them from their bakes, even when nothing changed. Takes the same keys as `reeval_sel`. |
| `rebake(pairs, st=None, end=None, keep=False, rng=None, **changes)` | Bakes the `(transform, attr)` pairs again, with the Whiplashes that depend on them, without an undo chunk or selection. `rng` is the `(mode, start, end)` Frame Range to save on them. Returns every pair it baked. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `limits_sel(add=True, value=100)` | Add Translate Limits on the selected Whiplashes, starting `value` away, or Remove Translate Limits with `add=False`. They limit how far the transform can move from where it would be, in its parent's space. |
| `add_limits(x, a, value=100)` | Adds the `_minX` to `_maxZ` limit attributes to one Whiplash. `whiplash.LIMIT_DEFAULT` is the default. |
| `rename_sel(name)` | Renames the selected Whiplashes. |
| `delete_sel()` | Deletes the selected Whiplashes. |
| `delete(x, a)` | Deletes one Whiplash and its nodes. |
| `delete_all(x)` | Deletes every Whiplash on a transform. |

## Finding Whiplashes

| Function | Returns |
| --- | --- |
| `all_jiggled()` | Every transform in the scene with a Whiplash. |
| `chain(x)` | The transform's Whiplash attributes, from the first one applied to the last. |
| `nodes(x, a)` | The Whiplash's `(blendMatrix, duplicate)`, or `(None, None)`. |
| `is_advanced(x, a)` | `True` if the Whiplash is Advanced. |
| `base(a)` | The main attribute that a delay, weight, or limit attribute belongs to. |
| `has_limits(x, a)` | `True` if the Whiplash has translate limits. |
| `stored(dup)` | The saved parameters, from the duplicate, as a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend`. |

```python
import maya.cmds as cmds
import animPolish2.whiplash as whiplash

cmds.select('tail_ctrl')
whiplash.run(delay=2, advanced=True, overlap=1, settle=12, bounces=2, subdue=2, blend=2)
```

## Arc Rider

```python
import animPolish2.arcTracker as arcTracker
```

Each arc is a linear Nurbs Curve ending in `_Arc`, with a CV at each sample and knots on the frame numbers, so parameter 12 is where it was on frame 12. Arcs go in `anipol_arcTracker_Grp`, and in the `arcTrackers_Lay` display layer with Create Layer on. Each arc saves its Frame Range on its transform, as `rangeMode`, `rangeStart`, and `rangeEnd`.

| Function | Description |
| --- | --- |
| `run_sel(interval=1.0, st=None, end=None, average=False, color=None, width=2, dots=True, through=False, layer=True, range_mode=None)` | Create Arc Rider. Makes an arc for each selected vertex, edge, face, curve CV, or transform, sampled every `interval` frames from `st` to `end` (the playback range by default). `average` is Average Into One Arc, `color` is an RGB tuple (the first of `arcTracker.COLORS` if left out), `width` is Line Width, `dots` is Frame Dots, `through` is Click Through Arcs, and `layer` is Create Layer. Returns the arcs. |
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
