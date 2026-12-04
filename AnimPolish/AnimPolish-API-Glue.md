<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming](#naming)
  - [Functions](#functions)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to glue meshes to other meshes using proximity wraps, or lock them in world space. Import the module with `import animPolish2.glue as glue`.

# Technical Documentation

## Naming

Glue attributes are named `fr<frame>_<n>_glue`, with a Name in place of the number if there is one. Negative frames use `neg`, like `frneg5_1_glue`. A Glue To Mesh made with Shrink Wrap Attribute also gets `fr<frame>_<n>_glue_shrink`.

`glue.PATTERN` matches Glue attributes, `glue.ATTRS` matches them and their Shrink attributes, and `glue.SHRINK` is the `'_shrink'` ending.

## Functions

The `_sel` functions take `verts` as a string holding a list of vertex names, the way the Flood Verts field stores them, like `"['body_GEO.vtx[12]', 'body_GEO.vtx[13]']"`. The lower-level functions take a real list.

| Function | Description |
| --- | --- |
| `glueToMesh_sel(verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False, target='')` | Glue To Mesh. Glues every selected mesh to the last selected one. `shrink` is Shrink Wrap Attribute, and `target` is Target Faces text, like `'body.f[0:40] body.f[80]'` or a mesh name. |
| `glueToMesh_proximity(drvn, drvr, verts=[], smooth=3, hideData=True, falloff=1000, name='', shrink=False, faces=None, points=None)` | Glues one mesh to another with a proximity wrap. `faces` limits it to those face numbers on the driver, and `points` is the world space pose to freeze, or `None` for the mesh on the current frame. |
| `glue_wrap(geo, a)` | The proximity wrap of a Glue To Mesh, or `None` for a Glue To World. |
| `glue_driver(wrap)` | The mesh a Glue To Mesh proximity wrap glues to. |
| `target_faces(wrap)` | The face numbers a Glue To Mesh glues onto, saved in its `glueTargetFaces` attribute, or `None` for the whole mesh. |
| `selected_target()` | The Target Faces text for the selection: the faces fully inside the selected components on one mesh, or a mesh name. |
| `reevaluate_sel(target='', current=False)` | Re-Glue. Rebuilds the Glue To Mesh Glues selected in the channel box onto `target` (Target Faces text on the same driver), or onto their own faces if it's empty. `current` is Re-Glue From Current Frame, which also changes the frame in the attribute name. |
| `reevaluate(geo, a, wrap, drvr, faces)` | The same for one Glue, on the current frame. `faces` is a list of face numbers, or `None` for the whole driver. |
| `glueToWorld_sel(verts=[], smooth=3, hideData=True, name='')` | Glue To World on the selected meshes. |
| `glueToWorld(drvn, verts=[], smooth=3, hideData=True, name='')` | The same for one mesh. |
| `extractFaces()` | Extract Animated Faces, from the selected faces. |
| `delete_sel()` | Deletes the Glues selected in the channel box. |
| `update_sel(falloff, shrink)` | Update. Sets the Wrap Falloff on the Glue To Mesh Glues selected in the channel box, and adds or removes their Shrink attribute to match `shrink`. Returns how many it updated. |
| `rename_sel(name)` | Renames the Glues selected in the channel box and their Shrink attributes, preserving the frame number. |
| `proximityWrap(drvn, drvr, falloff=1000, bind=None)` | Makes a plain proximity wrap from one mesh to another, without the duplicates or the attribute, and returns the deformer node. The driver needs an Orig shape, unless `bind` gives another shape to use as the rest pose. |

## Example

```python
import maya.cmds as cmds
import animPolish2.glue as glue

cmds.select(['shirt_GEO', 'body_GEO'])
glue.glueToMesh_sel(falloff=50)
```
