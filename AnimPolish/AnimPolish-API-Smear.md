
```python
import animPolish2.smear as smear
```

Every Smear is `smear_<n>` with a `smear_<n>_delay`, Simple or Advanced. A Custom Name takes the place of `<n>`. The names never change with the type or settings. The type is the `smearAdvanced` attribute on the Smear's blendShape, and the nice name ends in `(Adv)` or `(Smpl)`. An Advanced Smear's speed ease is keyed on its blendShape's weight. The functions that read the channel box take the attribute picked there.

## Creating

| Function | Description |
| --- | --- |
| `run(delay=1, smooth=3, hideData=True, advanced=False, ease=1, name='', directional=False, stretch=0, blend=0, st=None, end=None, smoothness=1.0)` | Smears the selected meshes or vertices from `st` to `end` (the playback range by default), as one undo. `advanced` makes an Advanced Smear, and `ease`, `directional`, `stretch`, and `smoothness` only apply to those. `blend` is Blend Start/End. Returns the cache duplicates. |
| `convert_sel(ease=1, directional=False, stretch=0, blend=0, smoothness=1.0)` | Convert Simple <--> Advanced on the picked Smears. The attribute names stay the same. |
| `to_advanced(geo, a, ease, directional=False, stretch=0, blend=0, smoothness=1.0)` | Turns one Simple Smear into an Advanced one. |
| `to_simple(geo, a)` | Turns one Advanced Smear into a Simple one. |

## Updating

| Function | Description |
| --- | --- |
| `update_sel(toEnd=False)` | Re-Evaluate on the picked Advanced Smears. `toEnd` is Move To Top Of Stack On Re-Evaluate. |
| `update(geo, a, st=None, end=None, toEnd=False)` | The same for one Smear, over its cached range by default. |
| `retime_sel(ease=None, directional=None, stretch=None, blend=None)` | Changes settings on the picked Advanced Smears, reusing their caches, so it's quick. Pass only what should change. The Update Ease and Update Stretch buttons call this. |
| `retime(geo, a, ease=None, directional=None, stretch=None, blend=None)` | The same for one Smear. |
| `blend_sel(frames)` | Update Blend Keys, with Blend Start/End set to `frames`. Works on Simple and Advanced Smears. |
| `toggle_directional_sel()` | Toggle Directional on the picked Advanced Smears, after asking. |
| `rename_sel(name)` | Renames the picked Smears. |
| `delete_sel()` | Deletes the picked Smears. The cache files stay on disk. |

## Finding Smears

| Function | Returns |
| --- | --- |
| `is_advanced(geo, a)` | `True` if the Smear is an Advanced Smear. |
| `base(a)` | The main Smear attribute that a delay attribute belongs to. |
| `cached_range(geo, a)` | The `(start, end)` a Smear was cached over. |
| `stored(bs)` | An Advanced Smear's saved settings, from its blendShape. |

```python
import maya.cmds as cmds
import animPolish2.smear as smear

cmds.select('tail_GEO')
smear.run(delay=2, advanced=True, ease=1.5, stretch=3, blend=2)
```
