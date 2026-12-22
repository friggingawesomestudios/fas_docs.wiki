<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Glue To Mesh](#glue-to-mesh)
  - [Glue To World](#glue-to-world)
  - [Extract Animated Faces](#extract-animated-faces)
  - [Parameters](#parameters)
  - [Naming](#naming)
  - [Painting and Deleting](#painting-and-deleting)
<!-- /contents -->

# Overview

Glues a mesh to another mesh using a proximity wrap, or locks it in world space. Each Glue adds a keyable attribute to the mesh and a paintable map.

## Basic Use

1. Select the meshes to glue, then the mesh to glue them to last.
2. Press **Glue To Mesh**/**World**.
3. Key the Glue's attribute in the channel box to blend it on and off.

## Modes

**Glue To Mesh:** The meshes follow the surface of the last selected mesh, from where they sit on the current frame. With **Target Faces** loaded, they follow just those faces.

**Glue To World:** Pins the mesh in place, so it holds still while the rig moves.

## Extra Tips

- To glue only part of a mesh, load those vertices into **Source Flood Verts** before gluing, or paint them after.
- **Extract Animated Faces**, in the main AnimPolish Utilities menu, duplicates the selected faces with their animation, for a simple surface to glue to.
- **Re-Glue** rebuilds the Glues selected in the channel box, such as onto new Target Faces. If you enable **Re-Glue From Current Frame**, it re-glues from the current frame’s pose.
- To delete a Glue, select its attribute in the channel box and press the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon).

# Technical Documentation

**API:** [Glue API](AnimPolish-API-Glue)

## Glue To Mesh

Nurbs Curves can be glued too, but what they glue to has to be a mesh. With Target Faces loaded, the target mesh doesn't need to be selected, and is left out if it is. A mesh can't glue onto part of itself.

Each glued mesh gets a hidden duplicate, like ‘shirt_GEO_glueDriven_1’, driven by a proximity wrap to a duplicate of the target, like ‘body_GEO_glueDriver_1’. The proximity wrap is named like ‘body_GEO_glueDriver_1__shirt_GEO_glueDriven_1__1_Glue’, and a blend shape blends the duplicate back onto the original. With Target Faces, the target's duplicate keeps only those faces, and a still copy, like ‘body_GEO_glueBind_1’, holds their rest pose.

The attribute is named for the frame it was created on, like ‘fr1001_1_glue’, shown as ‘Glue | Fr 1001 1’ in the channel box, and drives the blend shape's weight. Each Glue's duplicates go in a group of their own, like ‘shirt_GEO_glue_1_Grp’, inside `anipol_glue_Grp`.

Each Glue To Mesh replaces the deformation under it wherever its map is painted, so one mesh can have multiple Glue To Mesh deformers, each holding its own area. If the top one's map covers the whole mesh, the ones under it have no effect, and get their envelope set to 0 until that map is painted down or that Glue is deleted.

## Glue To World

Works on one or more meshes or Nurbs Curves. Each one gets a duplicate frozen in place on the current frame, blended back onto the original, such as for planting feet on the floor, or a hand on a table. The duplicate still follows the mesh's parent transform.

The attribute is named the same way, like ‘fr1001_1_glue’, but shows as ‘Glue (World) | Fr 1001 1’, and drives the blend shape's envelope. Key it on over the frames the mesh should hold.

## Extract Animated Faces

Select faces on one mesh and choose **Extract Animated Faces** from the [Utilities menu](AnimPolish-Utilities-Menu). It makes a new mesh from those faces, with their animation, named like ‘body_GEO_1_extractFaces’ in `anipol_extractFaces_Grp`.

## Parameters

Target Faces, Shrink Wrap Attribute, Wrap Falloff, Update, and Re-Glue are for Glue To Mesh only.

| Control | Description |
| --- | --- |
| Target Faces | Faces on one mesh to glue onto. If empty, Glue To Mesh glues onto the whole last selected mesh. **Load** loads the faces fully inside the selected components, or all faces of a selected mesh. |
| Source Flood Verts | If filled, all vertices not loaded here get flooded to 0 on the new Glue's map, smoothed by Smooth Map. |
| Smooth Map | If flooding vertices, the map gets smoothed this many times. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Shrink Wrap Attribute | If enabled, Glue To Mesh also adds a keyable Shrink attribute, like ‘fr1001_1_glue_shrink’, that pulls the mesh onto the surface it's glued to. 0 is a normal Glue, and 1 sits right on the surface. |
| Wrap Falloff | The Falloff Scale of the proximity wrap on new Glue To Mesh deformers. The default of 1000 reaches the whole mesh. |
| Update | The button after Wrap Falloff. Updates the Glues selected in the channel box with the current Shrink Wrap Attribute and Wrap Falloff values. Turning Shrink Wrap Attribute off removes the Shrink attribute and its keys. |
| Re-Glue | Rebuilds the Glue To Mesh deformers selected in the channel box onto the Target Faces, which have to be on the mesh each Glue already glues to. If Target Faces is empty, each Glue keeps the faces it has. |
| Re-Glue From Current Frame | If enabled, Re-Glue rebuilds on the current frame instead of the Glue's creation frame, and the frame in the attribute name changes to match, so ‘fr1001_1_glue’ becomes ‘fr1010_1_glue’. |

Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer loads what the Glue selected in the channel box saved for that field. A Glue made without Target Faces loads the whole mesh it glues to. Right-click a field for **Reset To Default**, **Copy**, **Paste**, and **Clear**.

The toolbar eyedropper, **Load Parameters From Selection**, fills Target Faces, Source Flood Verts, Smooth Map, Shrink Wrap Attribute, and Wrap Falloff from the Glue selected in the channel box.

Update, Re-Glue, Rename, and Load From Selected Deformer also run with just a mesh selected, when it has only one Glue. With multiple Glues on it, select which ones in the channel box.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Glues with this instead of a number, so ‘tail’ on frame 12 makes ‘fr12_tail_glue’. Letters and numbers only. **Rename** renames the Glues selected in the channel box to the Name, with the frame number preserved. |

The Naming sub-toolbar's eyedropper loads the Name of the Glue selected in the channel box.

## Painting and Deleting

- Press the Common Button, **Paint Deformer Weights**, and select the Glue from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu.
- Deleting a Glue also deletes its duplicates.
- Glues are live, so they update with changes to the animation.
