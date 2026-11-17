
```python
import animPolish2.transformJiggle as transformJiggle
```

A Simple Transform Jiggle is `jiggle_<n>`, and an Advanced one is `adv_jiggle_<n>`. Each has `_delay`, `_translate`, and `_rotate` attributes, plus `_minX` to `_maxZ` if translate limits were added. A Name takes the place of `<n>`. The functions that read the channel box take the attribute selected there. In the functions below, `x` is the transform and `a` is its Transform Jiggle attribute.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, hideData=True, advanced=False, overlap=0, settle=0, bounces=2, blend=0, name='', limits=False, limit=100, st=None, end=None)` | Jiggles the selected transforms from `st` to `end` (the playback range by default), as one undo. `advanced` makes an Advanced Transform Jiggle, and `overlap`, `settle`, and `bounces` only apply to those. `blend` is Blend Start/End. `limits` adds translate limits, starting `limit` away. Returns the jiggled transforms. |
| `convert_sel(overlap=0, settle=0, bounces=2)` | Convert Simple <--> Advanced on the Transform Jiggles selected in the channel box. New Advanced ones get these settings. The attributes are renamed between `jiggle_<n>` and `adv_jiggle_<n>`. |

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None)` | Re-Evaluate on the selected Transform Jiggles. `st` and `end` are the new range, or the baked range if left out. Transform Jiggles that depend on them are re-evaluated too. |
| `settings_sel(**changes)` | Changes settings on the selected Advanced Transform Jiggles, reusing their bakes. Takes `overlap`, `settle`, `bounces`, and `blend`. Pass only what should change. The Re-Eval Overlap, Re-Eval Settle, and Re-Eval Bounces buttons call this. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `limits_sel(add=True, value=100)` | Add Translate Limits on the selected Transform Jiggles, starting `value` away. `add=False` is Remove Translate Limits. |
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
| `is_advanced(a)` | `True` if the attribute belongs to an Advanced Transform Jiggle. |
| `base(a)` | The main attribute that a delay, weight, or limit attribute belongs to. |
| `has_limits(x, a)` | `True` if the Transform Jiggle has translate limits. |
| `stored(dup)` | The saved settings, from the duplicate, as a dict of `overlap`, `settle`, `bounces`, and `blend`. |

```python
import maya.cmds as cmds
import animPolish2.transformJiggle as transformJiggle

cmds.select('tail_ctrl')
transformJiggle.run(delay=2, advanced=True, overlap=1, settle=12, bounces=2, blend=2)
```


## Arc Tracker

```python
import animPolish2.arcTracker as arcTracker
```

Each arc is a linear Nurbs Curve ending in `_Arc`, with a CV at each sample and knots on the frame numbers, so parameter 12 is where it was on frame 12. Arcs go in `anipol_arcTracker_Grp`, and in the `arcTrackers_Lay` display layer with Create Layer on.

| Function | Description |
| --- | --- |
| `run_sel(interval=1.0, st=None, end=None, average=False, color=None, width=2, dots=True, through=False, layer=True)` | Create Arc Tracker. Makes an arc for each selected vertex, edge, face, curve CV, or transform, sampled every `interval` frames from `st` to `end` (the playback range by default). `average` is Average Into One Arc, `color` is an RGB tuple (the first of `arcTracker.COLORS` if left out), `width` is Line Width, `dots` is Frame Dots, `through` is Click Through Arcs, and `layer` is Create Layer. Returns the arcs. |
| `update_sel(interval=1.0, st=None, end=None)` | Re-Evaluate on the selected arcs, or on every arc if none are selected, from the current animation. Names, colors, and display settings are preserved. Each arc keeps its own range unless `st` and `end` are given. |
| `delete_sel()` | Deletes the selected arcs. |
| `select_all()` | Select All Arcs. |
| `select_sources()` | Select Associated Component, for the selected arcs. |
| `toggle_vis()` | Show/Hide Arcs. Shows or hides every arc at once. |
| `set_dots(on)`, `set_width(width)`, `set_through(on)` | Frame Dots, Line Width, and Click Through Arcs, on every arc. |
| `all_arcs()` | Every arc in the scene. |

```python
import maya.cmds as cmds
import animPolish2.arcTracker as arcTracker

cmds.select('nose_ctrl')
arcTracker.run_sel(interval=0.5, color=(0.2, 0.9, 1.0))
```
