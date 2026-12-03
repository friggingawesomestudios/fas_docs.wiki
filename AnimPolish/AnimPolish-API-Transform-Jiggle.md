<!-- contents -->
**Contents**

- [Creating](#creating)
- [Updating](#updating)
- [Finding Transform Jiggles](#finding-transform-jiggles)
- [Arc Tracker](#arc-tracker)
<!-- /contents -->

```python
import animPolish2.transformJiggle as transformJiggle
```

Transform Jiggle attributes are named `transformJiggle_<n>`, for both Simple and Advanced. Each has `_delay`, `_translate`, and `_rotate` attributes, plus `_minX` to `_maxZ` if translate limits were added. A Name takes the place of `<n>`. The type is saved on the duplicate, in its `transformJiggleAdvanced` attribute, and the channel box shows it as `(Smpl)` or `(Adv)` in the nice name. The duplicate is named like `tail_ctrl_1_Tjgl`, in `anipol_transformJiggle_Grp`.

The functions that read the channel box take the attribute selected there. In the functions below, `x` is the transform and `a` is its Transform Jiggle attribute.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, hideData=True, advanced=False, overlap=0, settle=0, bounces=2, strength=1, subdue=0, blend=0, name='', limits=False, limit=100, st=None, end=None, range_mode=None)` | Jiggles the selected transforms from `st` to `end` (the playback range by default), as one undo. `advanced` makes an Advanced Transform Jiggle, and `overlap` (Drag), `settle`, `bounces`, `strength`, and `subdue` (Subdue Motion) only apply to those. `strength` sets how far the settle swings, while `settle` and `bounces` only change the timing. `blend` is Blend Start/End. `limits` is Add Translate Limits On Create, starting `limit` away. Returns the jiggled transforms. |
| `convert_sel(overlap=0, settle=0, bounces=2, strength=1, subdue=0)` | Convert Simple <--> Advanced on the Transform Jiggles selected in the channel box. New Advanced ones get these parameters. The attribute names stay the same, and only the `(Smpl)` or `(Adv)` in the nice name changes. |

Each Transform Jiggle saves the Frame Range it was made or last updated with on its duplicate, as `rangeMode`, `rangeStart`, and `rangeEnd`, before Cache Handle Frames are added. `range_mode` is the mode saved with a new `st` and `end`: `'Playback Range'`, `'Animation Range'`, or `'Custom'`. With no range, it saves `'Playback Range'`, and with a range but no `range_mode`, it saves `'Custom'`.

## Updating

| Function | Description |
| --- | --- |
| `update_sel(st=None, end=None, range_mode=None, keep=False, changes=None)` | Re-Bake + Re-Eval. Bakes the selected Transform Jiggles again from the current animation. `st` and `end` are a new range, or each keeps its own range if left out. `keep` reuses the frames already baked and only bakes the new ones, the same as **Update Cache From Frame Range**. `changes` is a dict of new parameters for the Advanced ones, like `reeval_sel` takes, or `None` to keep each one's own. Transform Jiggles that depend on them are baked again too. Returns the `(transform, attr)` pairs it updated. |
| `reeval_sel(changes=None)` | Re-Eval. Updates the selected Advanced Transform Jiggles from their bakes with `changes`, a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, and `blend`, without baking the animation again. Transform Jiggles where nothing changed are skipped, and so are Simple ones. Transform Jiggles that depend on them are baked again. Returns the pairs it updated. |
| `settings_sel(**changes)` | Sets parameters on the selected Advanced Transform Jiggles and updates them from their bakes, even when nothing changed. Takes the same keys as `reeval_sel`. Pass only what should change. Transform Jiggles that depend on them are baked again too. |
| `rebake(pairs, st=None, end=None, keep=False, rng=None, **changes)` | Bakes the `(transform, attr)` pairs again, along with the Transform Jiggles that depend on them, without an undo chunk or selection. `rng` is the `(mode, start, end)` Frame Range to save on them. Returns every pair it baked. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. |
| `limits_sel(add=True, value=100)` | Add Translate Limits on the selected Transform Jiggles, starting `value` away. `add=False` is Remove Translate Limits. They limit how far the transform can move away from where it would be, in its parent's space. Transform Jiggles that already match are skipped. |
| `add_limits(x, a, value=100)` | Adds the `_minX` to `_maxZ` limit attributes to one Transform Jiggle, starting `value` away. `transformJiggle.LIMIT_DEFAULT` is the default. |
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
| `stored(dup)` | The saved parameters, from the duplicate, as a dict of `overlap`, `settle`, `bounces`, `strength`, `subdue`, and `blend`. |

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

Each arc saves the Frame Range it was made or last updated with on its transform, as `rangeMode`, `rangeStart`, and `rangeEnd`. `range_mode` works the same as it does for Transform Jiggle.

| Function | Description |
| --- | --- |
| `run_sel(interval=1.0, st=None, end=None, average=False, color=None, width=2, dots=True, through=False, layer=True, range_mode=None)` | Create Arc Tracker. Makes an arc for each selected vertex, edge, face, curve CV, or transform, sampled every `interval` frames from `st` to `end` (the playback range by default). `average` is Average Into One Arc, `color` is an RGB tuple (the first of `arcTracker.COLORS` if left out), `width` is Line Width, `dots` is Frame Dots, `through` is Click Through Arcs, and `layer` is Create Layer. Returns the arcs. |
| `update_sel(interval=1.0, st=None, end=None, range_mode=None)` | Re-Eval on the selected arcs, or on every arc if none are selected, from the current animation. Names, colors, and display attributes are preserved. Each arc keeps its own range unless `st` and `end` are given. |
| `range_sel(st, end, range_mode=None)` | Update Cache From Frame Range, on the selected arcs, or on every arc if none are selected. Each arc keeps its own interval, and only the frames it doesn't have yet are read from the animation. |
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
