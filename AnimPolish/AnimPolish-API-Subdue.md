
```python
import animPolish2.subdue as subdue
```

Subdue attributes are named `subdue<n>`, or `subdue_<name>` with a Custom Name. The functions that read the channel box take the attribute selected there.

| Function | Description |
| --- | --- |
| `run(rate=4, smooth=3, hideData=True, name='', st=None, end=None, blend=0, denoise=False)` | Subdues the selected meshes or vertices from `st` to `end` (the playback range by default), as one undo. `rate` is Subdue Motion, and 0 skips the blur. `denoise` removes one or two frame pops first. `blend` is Blend Start/End. Returns the cache duplicates. |
| `reevaluate_sel(rate=4, denoise=False)` | Re-Evaluate Subdue on the Subdues selected in the channel box, over their original frame range. |
| `reevaluate(geo, a, rate=4, denoise=False)` | The same for one Subdue. |
| `select_high_freq(threshold=0.5, st=None, end=None)` | Select High Frequency Vertices on the selected meshes. Returns the vertices. The next `run` skips Smooth Map when it's called from the UI. |
| `blend_sel(frames)` | Update Keys, with Blend Start/End set to `frames`. |
| `rename_sel(name)` | Renames the selected Subdues to `subdue_<name>`. |
| `delete_sel()` | Deletes the selected Subdues. The cache files stay on disk. |

Mode in the UI maps to the arguments like this: Subdue Motion is `rate` with `denoise=False`, Denoise is `rate=0` with `denoise=True`, and Subdue Motion + Denoise is both.

```python
import maya.cmds as cmds
import animPolish2.subdue as subdue

cmds.select('cape_GEO')
subdue.run(rate=6, blend=4, name='cape')
```
