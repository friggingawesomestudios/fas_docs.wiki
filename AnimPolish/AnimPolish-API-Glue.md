
```python
import animPolish2.glue as glue
```

Glue attributes are named `fr<frame>_<n>_glue`, with a Name in place of the number if there is one. Negative frames use `neg`, IE: `frneg5_1_glue`. A Glue To Mesh made with Include Shrink Wrap also gets `fr<frame>_<n>_glue_shrink`. `glue.PATTERN` matches Glue attributes, `glue.ATTRS` matches them and their Shrink attributes, and `glue.SHRINK` is the `'_shrink'` ending.

The `_sel` functions take `verts` as a string holding a list of vertex names, the way the Flood Verts field stores them, IE: `"['body_GEO.vtx[12]', 'body_GEO.vtx[13]']"`. The lower-level functions take a real list.

| Function | Description |
| --- | --- |
| `glueToMesh_sel(verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False)` | Glue To Mesh. Glues every selected mesh to the last selected one. `shrink` is Include Shrink Wrap. |
| `glueToMesh_proximity(drvn, drvr, verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False)` | Glues one mesh to another with a proximity wrap. |
| `glueToWorld_sel(verts=[], smooth=3, hideData=True, name='')` | Glue To World on the selected meshes. |
| `glueToWorld(drvn, verts=[], smooth=3, hideData=True, name='')` | The same for one mesh. |
| `extractFaces()` | Extract Animated Faces, from the selected faces. |
| `delete_sel()` | Deletes the Glues selected in the channel box. |
| `falloff_sel(falloff)` | Glue Falloff's Update. Sets the falloff on the Glues selected in the channel box. Glue To World Glues are skipped. |
| `rename_sel(name)` | Renames the Glues selected in the channel box, with the frame number preserved. Their Shrink attributes are renamed with them. |
| `proximityWrap(drvn, drvr, falloff=1000)` | Makes a plain proximity wrap from one mesh to another, without the duplicates or the attribute, and returns the deformer. It binds to the driver's Orig shape, so the driver needs one. |

```python
import maya.cmds as cmds
import animPolish2.glue as glue

cmds.select(['shirt_GEO', 'body_GEO'])
glue.glueToMesh_sel(falloff=50)
```
