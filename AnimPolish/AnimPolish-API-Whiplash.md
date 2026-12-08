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

Python functions to delay the animation of transforms, such as a Sticky Mod or a chain of controls, to create jiggle and overlapping action, and to draw Arc Rider curves along the path of a vertex, face, or transform over time. Import the modules with `import animPolish2.whiplash as whiplash` and `import animPolish2.arcTracker as arcTracker`.

# Technical Documentation

## Naming

Whiplash attributes are named `whiplash_<n>`, for both Simple and Advanced, with a Name in place of `<n>`. The main attribute is the envelope, from 0 to 1, and past 1 it delays each control down a chain even more (in ‘Parent’ mode, only past 1). Each has `_delay`, `_translate`, and `_rotate` attributes, plus `_minX` to `_maxZ` if translate limits were added. Ones with All Motion Drives Rotation, and Advanced ones below a chain's root in ‘Root’ mode, only rotate, so they have no `_translate` or `_rotate` attribute.

The duplicate is named like `tail_ctrl_1_Whip`, in `anipol_whiplash_Grp`. It holds the type in `whiplashAdvanced` (the nice name ends in `(Smpl)` or `(Adv)`), the parameters, like `whiplashSubdue` and `whiplashSubdueDriven`, and the chain setup, like `whiplashInherit`, `whiplashRoot`, `whiplashStyle`, `whiplashAxis`, `whiplashShared`, and `whiplashSimulate`.

The functions that read the channel box take the attribute selected there. In the functions below, `x` is the transform, `a` is its Whiplash attribute, and `dup` is its duplicate.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, hideData=True, advanced=False, overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0, blend=0, name='', limits=False, limit=100, st=None, end=None, range_mode=None, translate=True, rotate=True, inherit='root', style='rotation', axis='auto', share_attrs=False, simulate=True, bake_locked=None)` | Delays the animation of the selected transforms from `st` to `end` (the playback range by default), as one undo. With multiple selected, the first one is the chain's root, and the rest follow in selection order. Returns the transforms. |
| `assign_root_sel(share_attrs=False, simulate=True)` | Re-Assign Chain From Selection. Makes the first selected transform the root of the Whiplashes on the rest of the selection, like when they're created together in one go. The ones set to inherit motion from the root get baked again. Returns the `(transform, attr)` pairs. |
| `convert_sel(overlap=0, settle=0, bounces=2, strength=1, subdue=0, driven=0)` | Convert Simple <--> Advanced on the Whiplashes selected in the channel box. New Advanced ones get these parameters. The attribute names stay the same. |

- `overlap` (Drag), `settle`, `bounces`, `strength`, `subdue` (Subdue Driver Motion), and `driven` (Subdue Driven Motion) only apply to Advanced ones. `blend` is Blend Start/End.
- `translate` and `rotate` are the Translate and Rotate checkboxes, which set the `_translate` and `_rotate` attributes to 1 or 0.
- `inherit` is Inherit Chain Motion From, `'parent'` or `'root'`. `share_attrs` is Shared Chain Attrs On Roots, and `simulate` is Always Emulate Hierarchy.
- `style` is Rotation Style: `'all'` (All Motion Drives Rotation) or `'rotation'` (Only Rotation Drives Rotation). `axis` is Aim Axis, one of `whiplash.AXES` (`'auto'`, `'x+'`, `'x-'`, and so on). `'auto'` only works on chains, so a single transform with `'all'` needs an axis.
- `limits` is Add Translate Limits On Create, starting `limit` away.
- Transforms with a locked Offset Parent Matrix get baked to their own animation curves instead: `bake_locked=True` does that, `False` skips them, and `None` asks.
- `range_mode` is the Frame Range mode saved with `st` and `end`: `'Playback Range'`, `'Animation Range'`, or `'Custom'`. It's saved on the duplicate as `rangeMode`, `rangeStart`, and `rangeEnd`.

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, range_mode=None, keep=False, changes=None, inherit=None, style=None, axis='auto', pairs=None, share_attrs=None, simulate=None)` | Re-Bake + Re-Eval. Bakes the selected Whiplashes, and the ones that depend on them, again from the current animation, over `st` to `end` or each one's own range. `keep` is Update Cache From Frame Range, and the other arguments work like in `reeval_sel`. Returns the `(transform, attr)` pairs it updated. |
| `reeval_sel(changes=None, style=None, axis='auto', pairs=None, inherit=None, share_attrs=None, simulate=None)` | Re-Eval. Updates the selected Whiplashes without baking the animation again. `changes` is a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend` for Advanced ones, and `style` and `axis` switch their Rotation Style and Aim Axis. A new `inherit` bakes just those Whiplashes again, and `share_attrs` and `simulate` set their chains' Shared Chain Attrs On Roots and Always Emulate Hierarchy. `None` keeps each one's own, and `pairs` replaces the selection. Returns the pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Advanced Whiplashes and updates them from their bakes, even when nothing changed. Takes the same keys as `changes` in `reeval_sel`. |
| `rebake(pairs, st=None, end=None, keep=False, rng=None, inherit=None, style=None, axis='auto', aims=None, **changes)` | Bakes the `(transform, attr)` pairs again, with the Whiplashes that depend on them, without an undo chunk or selection. `rng` is the `(mode, start, end)` Frame Range to save on them. Returns every pair it baked. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `limits_sel(add=True, value=100)` | Add Translate Limits on the selected Whiplashes, starting `value` away, or Remove Translate Limits with `add=False`. They limit how far each one can move from its animated position. |
| `add_limits(x, a, value=100)` | Adds the `_minX` to `_maxZ` limit attributes to one Whiplash. `whiplash.LIMIT_DEFAULT` is the default. |
| `rename_sel(name)` | Renames the selected Whiplashes, and all associated nodes. |
| `bake_sel(tangent='spline')` | Bake Selected To Anim Curves. Bakes the selected Whiplashes into the animation curves of their transforms, then deletes them. Whiplashes under a selected one on the same transform get baked in too. `tangent` is `'linear'` or `'spline'`. |
| `delete_sel(ask=True)` | Deletes the selected Whiplashes. With `ask`, a selected root whose chain shares its attributes asks whether to delete the entire chain. |
| `delete(x, a)` | Deletes one Whiplash and its nodes. |
| `delete_all(x)` | Deletes every Whiplash on a transform. |

## Finding Whiplashes

| Function | Returns |
| --- | --- |
| `scene_jiggles()` | Every `(transform, attr)` Whiplash in the scene. |
| `cb_sel(single=False)` | The `(transform, attr)` pairs selected in the channel box. With `single`, a transform with just one Whiplash counts when no attributes are selected. |
| `chain(x)` | The transform's Whiplash attributes, from the first one applied to the last. |
| `nodes(x, a)` | The Whiplash's `(blendMatrix, duplicate)`, or `(None, None)`. |
| `is_advanced(x, a)` | `True` if the Whiplash is Advanced. |
| `base(a)` | The main attribute that a delay, translate, rotate, or limit attribute belongs to. |
| `has_limits(x, a)` | `True` if the Whiplash has translate limits. |
| `stored(dup)` | The saved parameters, as a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, `driven`, and `blend`. |
| `inherit_of(dup)`, `style_of(dup)`, `axis_of(dup)` | Inherit Chain Motion From (0 for Parent, 1 for Root), Rotation Style (0 for All Motion Drives Rotation, 1 for Only Rotation Drives Rotation), and Aim Axis (a place in `whiplash.AXES`). |
| `shared_of(dup)`, `simulate_of(dup)` | Whether it was made with Shared Chain Attrs On Roots and Always Emulate Hierarchy. |
| `root_of(dup)` | The root of its chain, or `None`. |
| `chain_pairs(x, a, jiggles)` | Every Whiplash in the chain `(x, a)` is part of, root first, or `[]` if it's not in one. `jiggles` is `scene_jiggles()`. |
| `shared_chains(pairs)` | `pairs`, plus the whole chain of any that share attributes with their root. |
| `followers(x, a)`, `driver_of(x, a)` | The `(transform, attr)` Whiplashes whose attributes follow this one's, from Shared Chain Attrs On Roots, and the one this one's follow, or `None`. |
| `tree(children=False, hit=None)` | The transforms in Whiplash List order, as `(transform, root, level, kids)`. With `children`, each chain's transforms follow its root. |
| `list_rows(text='', children=False, controls=True)` | The Whiplash List rows, as `(label, transform, root, kids)`. `text` is the Filter, `children` is List Chain Children, and `controls` is Use Control Names. |
| `select_chain_sel()` | Select Chain From Selection. Selects the whole chain the selected transforms are part of, starting with its root, in chain order, and returns it. |

```python
import maya.cmds as cmds
import animPolish2.whiplash as whiplash

cmds.select('tail_01_ctrl', 'tail_02_ctrl', 'tail_03_ctrl')
whiplash.run(delay=0.5, advanced=True, overlap=1, settle=12, bounces=2, subdue=2, blend=2, inherit='root')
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
| `picked_arcs()` | The selected arcs. Selecting a group of arcs counts as selecting all of them. |

```python
import maya.cmds as cmds
import animPolish2.arcTracker as arcTracker

cmds.select('nose_ctrl')
arcTracker.run_sel(interval=0.5, color=(0.2, 0.9, 1.0))
```
