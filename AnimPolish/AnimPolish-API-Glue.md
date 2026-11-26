
```python
import animPolish2.glue as glue
```

Glue attributes are named `fr<frame>_<n>_glue`, with a Name in place of the number if there is one. Negative frames use `neg`, IE: `frneg5_1_glue`. A Glue To Mesh made with Include Shrink Wrap Attribute also gets `fr<frame>_<n>_glue_shrink`. `glue.PATTERN` matches Glue attributes, `glue.ATTRS` matches them and their Shrink attributes, and `glue.SHRINK` is the `'_shrink'` ending.

The `_sel` functions take `verts` as a string holding a list of vertex names, the way the Source Flood Verts field stores them, IE: `"['body_GEO.vtx[12]', 'body_GEO.vtx[13]']"`. The lower-level functions take a real list.

| Function | Description |
| --- | --- |
| `glueToMesh_sel(verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False, target='')` | Glue To Mesh. Glues every selected mesh to the last selected one. `shrink` is Include Shrink Wrap Attribute. `target` is Target Faces text, like `'body.f[0:40] body.f[80]'` or a mesh name; when it's set, every selected mesh is glued onto just those faces. |
| `glueToMesh_proximity(drvn, drvr, verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False, faces=None, points=None)` | Glues one mesh to another with a proximity wrap. `faces` limits it to those face numbers on the driver. `points` is the world space pose to freeze, or `None` for the mesh as it is on this frame. |
| `glue_wrap(geo, a)` | The proximityWrap of a Glue To Mesh, or `None` for a Glue To World. |
| `glue_driver(wrap)` | The mesh a Glue To Mesh proximity wrap glues to. |
| `target_faces(wrap)` | The face numbers a Glue To Mesh proximity wrap glues onto, saved in its `glueTargetFaces` attribute, or None for the whole mesh. |
| `selected_target()` | The Target Faces field text for the selection: the faces fully inside the selected vertices, edges, or faces on one mesh, or a mesh name. |
| `reevaluate_sel(target='', current=False)` | Re-Glue on the Glues selected in the channel box. `target` is Target Faces text on the same driver mesh, or empty to keep each Glue's faces. `current` is Re-Glue From Current Frame, which also renames its attribute for the current frame. Glue To World Glues are skipped. |
| `glueToWorld_sel(verts=[], smooth=3, hideData=True, name='')` | Glue To World on the selected meshes. |
| `glueToWorld(drvn, verts=[], smooth=3, hideData=True, name='')` | The same for one mesh. |
| `extractFaces()` | Extract Animated Faces, from the selected faces. |
| `delete_sel()` | Deletes the Glues selected in the channel box. |
| `falloff_sel(falloff)` | Glue Falloff's Update. Sets the falloff on the Glues selected in the channel box. Glue To World Glues are skipped. |
| `rename_sel(name)` | Renames the Glues selected in the channel box, with the frame number preserved. Their Shrink attributes are renamed with them. |
| `proximityWrap(drvn, drvr, falloff=1000, bind=None)` | Makes a plain proximity wrap from one mesh to another, without the duplicates or the attribute, and returns the deformer. It binds to the driver's Orig shape, so the driver needs one, unless `bind` gives another shape to use as the rest pose. |

```python
import maya.cmds as cmds
import animPolish2.glue as glue

cmds.select(['shirt_GEO', 'body_GEO'])
glue.glueToMesh_sel(falloff=50)
```
