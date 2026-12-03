
```python
import animPolish2.bakeNBlend as bakeNBlend
```

| Function | Description |
| --- | --- |
| `run(geos, st, end, mute_all=False, others=True)` | Bakes the meshes to a geometry cache from `st` to `end`, deletes their deformers (or mutes them, with `mute_all`, which is Mute Deformers Instead Of Deleting), and blends the cache back on with a `bakeNBlend` attribute. `others` is Remove Non-AnimPolish Deformers: with it off, the rig's deformers stay on under the bake. Running it again on a mesh replaces the old bake. One undo. The scene has to be saved. Returns the cache duplicates. |
| `unmute(geos)` | Unmute Deformers (Selected Meshes). Turns the deformers Bake-n-Blend muted on the meshes back on. The bake stays on until you turn down the `bakeNBlend` attribute. |
| `muted_nodes(geo)` | The deformers Bake-n-Blend muted on the mesh. |
| `old_bake(geo)` | The mesh's bake nodes, as `(blendShapes, duplicates, cache nodes)`. |
| `delete_sel()` | Deletes the bakes selected in the channel box, and unmutes the deformers they muted. Deformers the bake deleted don't come back. |
| `polished_meshes()` | Every mesh or curve in the scene with AnimPolish tools, Sticky Mods, or Flutters on it. |
| `polished(geo)` | `True` if the mesh has an AnimPolish attribute. |
| `sticky_meshes()` | Every mesh with a Sticky Mod on it. |
| `selected_meshes()` | The selected meshes, as long names, skipping Bake-n-Blend's own duplicates. |
| `in_grp(geo)` | `True` if the mesh is one of Bake-n-Blend's own duplicates, in `anipol_bakeNBlend_Grp`. |
| `mesh_shape(geo)` | The visible mesh or curve shape of a transform, or `None`. |
| `deformers(shape)` | The deformers on a shape, not counting the ones on its blend targets or wrap drivers. |
| `is_sticky(sm)` | `True` if a softMod belongs to a Sticky Mod. |
| `delete_polish(geo)` | Deletes every AnimPolish tool attribute on the mesh, along with its nodes. Sticky Mods and Flutters are left alone. Not an undo chunk on its own. |
| `cache_dir()` | The scene's `bakeNBlend` folder in the Scene Data Path, or `None` if the scene isn't saved. |

```python
import maya.cmds as cmds
import animPolish2.bakeNBlend as bakeNBlend

st = cmds.playbackOptions(q=True, min=True)
end = cmds.playbackOptions(q=True, max=True)
bakeNBlend.run(bakeNBlend.polished_meshes(), st, end, mute_all=True)
```
