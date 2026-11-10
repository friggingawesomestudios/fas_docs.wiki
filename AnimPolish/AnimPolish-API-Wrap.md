
```python
import animPolish2.wrap as wrap
```

Wrap attributes are named `fr<frame>_<n>_wrap`. Negative frames use `neg`, IE: `frneg5_1_wrap`. The `_sel` functions take `verts` as a string holding a list of vertex names, the way the Flood Verts field stores them, IE: `"['body_GEO.vtx[12]', 'body_GEO.vtx[13]']"`. The lower-level functions take a real list.

| Function | Description |
| --- | --- |
| `wrapToMesh_sel(verts='', smooth=3, hideData=True, falloff=1000)` | Wrap To Mesh. Wraps every selected mesh to the last selected one. |
| `wrapToMesh_proximity(drvn, drvr, verts=[], smooth=3, hideData=True, falloff=1000)` | Wraps one mesh to another with a proximity wrap. Maya 2020+. |
| `wrapToMesh(drvn, drvr, verts=[], smooth=3, hideData=True)` | The same with Maya's older wrap deformer, used in Maya 2019 and older. |
| `wrapToWorld_sel(verts='', smooth=3, hideData=True)` | Wrap To World on the selected meshes. |
| `wrapToWorld(drvn, verts=[], smooth=3, hideData=True)` | The same for one mesh. |
| `extractFaces()` | Extract Animated Faces, from the selected faces. |
| `delete_sel()` | Deletes the Wraps selected in the channel box. |
| `proximityWrap(drvn, drvr, falloff=1000, wrapAtPose=False, baseVisibleInOutliner=True)` | Makes a plain proximity wrap from one mesh to another, without the duplicates or the attribute, and returns the deformer. |

```python
import maya.cmds as cmds
import animPolish2.wrap as wrap

cmds.select(['shirt_GEO', 'body_GEO'])
wrap.wrapToMesh_sel(falloff=50)
```
