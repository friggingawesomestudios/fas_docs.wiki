<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Glue To Mesh](#glue-to-mesh)
- [Glue To World](#glue-to-world)
- [Extract Animated Faces](#extract-animated-faces)
- [Parameters](#parameters)
- [Naming](#naming)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Glues a mesh to another mesh, or pins it in world space. Each Glue adds a keyable attribute to the mesh, from 0 to 1, and a paintable map.

## Basic Use

1. Select the meshes to glue, then the mesh to glue them to last.
2. Press **Glue To Mesh**.
3. Key the Glue's attribute in the channel box to blend it on and off.

## Glue To Mesh

The meshes follow the surface of the last selected mesh, from where they sit on the current frame, such as for clothes or props that need to follow a body. Nurbs Curves can be glued too, but what they glue to has to be a mesh.

To glue onto just part of a mesh, load faces on it as **Target Faces**, then select the meshes to glue and press **Glue To Mesh**. The target mesh doesn't need to be selected, and is left out if it is. The meshes follow just those faces and ignore the rest. With Shrink Wrap Attribute, they can snap onto that part too. A mesh can't glue onto part of itself.

Each glued mesh gets a hidden duplicate, named like ‘shirt_GEO_glueDriven_1’, that's driven by a proximity wrap to a duplicate of the target, named like ‘body_GEO_glueDriver_1’, and blended back onto the original. The proximity wrap is named like ‘body_GEO_glueDriver_1__shirt_GEO_glueDriven_1__1_Glue’. The attribute is named for the frame it was created on, like ‘fr1001_1_glue’, shown as ‘Glue | Fr 1001 1’ in the channel box. It drives the weight of the blendShape that blends the duplicate back on, so 0 gives the mesh its own animation back. Each Glue's duplicates go in a group of their own, named like ‘shirt_GEO_glue_1_Grp’, inside `anipol_glue_Grp`. With Target Faces, the target's duplicate keeps only those faces, and a still copy of them, named like ‘body_GEO_glueBind_1’, holds its rest pose.

## Glue To World

Select one or more meshes or Nurbs Curves and press **Glue To World**. Each one gets a duplicate frozen in place on the current frame, blended back onto the original, so the mesh holds still while the rig moves, such as for planting feet on the floor, or a hand on a table. The duplicate still follows the mesh's parent transform.

The attribute is named the same way, like ‘fr1001_1_glue’, but shows as ‘Glue (World) | Fr 1001 1’, and drives the blendShape's envelope. Key it on over the frames the mesh should hold, and use Source Flood Verts to only hold part of it.

## Extract Animated Faces

Select faces on one mesh and choose **Extract Animated Faces** from the [Utilities menu](AnimPolish-Utilities-Menu). It duplicates the selected faces with their animation, as a new mesh named like ‘body_GEO_1_extractFaces’ in `anipol_extractFaces_Grp`, for a simple surface to glue other meshes to with Glue To Mesh.

## Parameters

These apply to both Glue To Mesh and Glue To World, except Target Faces, Shrink Wrap Attribute, Wrap Falloff, Update, and Re-Glue, which are for Glue To Mesh only.

| Control | Description |
| --- | --- |
| Target Faces | Faces on one mesh to glue onto. If empty, Glue To Mesh glues onto the whole last selected mesh. **Load** puts the faces fully inside the selected vertices, edges, or faces in the field, and a selected mesh loads all of its faces. |
| Source Flood Verts | If filled, all vertices not loaded here are flooded to 0 on the new Glue's map, smoothed by Smooth Map. **Load** puts the selected vertices in the field, and a selected mesh or curve loads all of its vertices or CVs. |
| Smooth Map | If flooding vertices, the map is smoothed this many times. |
| Hide Data | Hides the data nodes of new Glues in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |
| Shrink Wrap Attribute | If enabled, Glue To Mesh also adds a keyable Shrink attribute, like ‘fr1001_1_glue_shrink’, shown as ‘Glue \| Fr 1001 1 Shrink’, that pulls the mesh onto the surface it's glued to. 0 is a normal Glue, and 1 sits right on the surface. The attribute starts at 0. |
| Wrap Falloff | The Falloff Scale of the proximity wrap on new Glue To Mesh Glues. The default of 1000 reaches the whole mesh. |
| Update | The button after Wrap Falloff. Updates the Glue To Mesh Glues selected in the channel box with the current Shrink Wrap Attribute and Wrap Falloff. Turning Shrink Wrap Attribute off removes the Shrink attribute and its keys. |
| Re-Glue | Rebuilds the Glue To Mesh Glues selected in the channel box onto the Target Faces, which have to be on the mesh each Glue already glues to. If the field is empty, they keep the faces they have. Keys, painted maps, and the Shrink attribute are preserved. |
| Re-Glue From Current Frame | If enabled, Re-Glue rebuilds on the current frame instead of each Glue's own frame, and the frame in the attribute name changes to match, so ‘fr1001_1_glue’ becomes ‘fr1010_1_glue’. |

Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer fills the field with what the Glue selected in the channel box was made with. For Target Faces, a Glue made without them loads the whole mesh it glues to.

The eyedropper on the Glue toolbar, **Load Parameters From Selection**, fills Target Faces, Source Flood Verts, Smooth Map, Shrink Wrap Attribute, and Wrap Falloff from the Glue selected in the channel box.

Update, Re-Glue, Rename, and Load From Selected Deformer also run with just a mesh selected, when it has only one Glue (only one Glue To Mesh for Update and Re-Glue). With multiple Glues on it, select which ones in the channel box.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Glues with this instead of a number, so ‘tail’ on frame 12 makes ‘fr12_tail_glue’. Letters and numbers only. **Rename** renames the Glues selected in the channel box to the Name, with the frame number preserved, and **Clear** empties the field. |

The Naming sub-toolbar's eyedropper loads the Name of the Glue selected in the channel box. A Glue with an automatic number loads an empty Name.

## Extra Tips

- To glue only part of a mesh, load those vertices into Source Flood Verts before gluing.
- Press the Common Button **Paint Deformer Weights** and select the Glue from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu.
- To delete a Glue, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Its duplicates are deleted with it.
- Glues are live, so they update with changes to the animation.
