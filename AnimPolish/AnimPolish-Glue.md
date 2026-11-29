
Glues a mesh to another mesh, or pins it in world space. Each Glue adds a keyable attribute to the mesh, from 0 to 1, with a paintable map.

## Glue To Mesh

Select the meshes to glue, then the mesh to glue them to last, and press **Glue To Mesh**, such as for clothes or props that need to follow a body. Nurbs Curves can be glued too, but the target has to be a mesh.

To glue onto just part of a mesh, load faces on it as **Target Faces**, then select the meshes to glue and press **Glue To Mesh**. The target mesh doesn't need to be selected. Only those faces are glued to, so the meshes follow that part and ignore the rest. With Include Shrink Wrap Attribute, they can snap onto that part too. A mesh can't glue onto part of itself.

Each glued mesh gets a hidden duplicate, named like `shirt_GEO_glueDriven_1`, that's driven by a proximity wrap to a duplicate of the target, named like `body_GEO_glueDriver_1`, and blended back onto the original. The proximity wrap is named like `body_GEO_glueDriver_1__shirt_GEO_glueDriven_1__1_Glue`. The attribute is named for the frame it was created on, IE: `fr1001_1_glue`, shown as `Glue | Fr 1001 1` in the channel box, and drives the weight of the blendShape that blends the duplicate back on, so 0 gives the mesh its own animation back. Each Glue's two duplicates go in a group of their own, named like `shirt_GEO_glue_1_Grp`, inside the hidden `anipol_glue_Grp` group. With Target Faces, the target's duplicate keeps only those faces, and a still copy of them, named like `body_GEO_glueBind_1`, holds its rest pose.

## Glue To World

Select one or more meshes and press **Glue To World**. Each one gets a duplicate frozen in place on the current frame, blended back onto the original, so the mesh holds still while the rig moves, such as for planting feet on the floor, or a hand on a table.

The attribute is named the same way, IE: `fr1001_1_glue`, and drives the blendShape. Key it on over the frames the mesh should hold, and use Source Flood Verts to only hold part of it.

## Extract Animated Faces

Select faces on one mesh and choose **Extract Animated Faces** from the [Utilities menu](AnimPolish-Utilities-Menu) in the AnimPolish menu bar. A new mesh of only those faces is created in `anipol_extractFaces_Grp`, named like `body_GEO_1_extractFaces`. It stays connected to the original, so it follows the animation, and makes a simple surface to glue other meshes to with Glue To Mesh.

## Options

These apply to both Glue To Mesh and Glue To World, except Target Faces, Include Shrink Wrap Attribute, Glue Falloff, and Re-Glue.

| Option | Description |
| --- | --- |
| Target Faces | Glue To Mesh only. **Load** puts the faces fully inside the selected vertices, edges, or faces on one mesh in the field, or a whole mesh if a mesh is selected. If it's filled, every selected mesh is glued onto just those faces. If it's empty, Glue To Mesh glues onto the whole last selected mesh. |
| Source Flood Verts | **Load** puts the selected vertices in the field. If it's filled, only those vertices get weight on the new Glue's map, smoothed according to Smooth Map. |
| Smooth Map | How many times the map is smoothed when flooding vertices. |
| Hide Data | Hides the blendShape from the channel box. |
| Include Shrink Wrap Attribute | Glue To Mesh also adds a keyable Shrink attribute, IE: `fr1001_1_glue_shrink`, shown as `Glue \| Fr 1001 1 Shrink`, that pulls the Glue onto the surface it's glued to. 0 is a normal Glue, and 1 sits right on the surface. Off by default, and the attribute starts at 0. |
| Glue Falloff | The falloff of new proximity wraps, in scene units. The default of 1000 reaches the whole mesh. The button after the field sets it on the Glues selected in the channel box. |
| Re-Glue | Rebuilds the Glue To Mesh Glues selected in the channel box onto the Target Faces, which have to be on the mesh each Glue already glues to. If the field is empty, they keep the faces they have, rebuilt from the current animation. Keys, painted maps, and the Shrink attribute are preserved. If nothing is selected in the channel box, it runs on the selected mesh's only Glue. |
| Re-Glue From Current Frame | The checkbox to the right of Re-Glue. If enabled, Re-Glue rebuilds on the current frame, and the frame in the attribute name changes to match, IE: `fr1001_1_glue` becomes `fr1010_1_glue`. If disabled, each Glue is rebuilt on its own frame. On by default. |

Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer fills the field with what the Glue selected in the channel box was made with. For Target Faces, a Glue made without them loads the whole mesh it glues to.

The eyedropper on the Glue toolbar, Load Settings From Selected Deformer, fills Target Faces, Glue Falloff, Source Flood Verts, Smooth Map, and Include Shrink Wrap Attribute from the Glue selected in the channel box.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Glues with this instead of a number. IE: `tail` on frame 1001 makes `fr1001_tail_glue`. Letters and numbers only. **Rename** applies it to the Glues selected in the channel box, with the frame number preserved, and **Clear** empties the field. |

## Extra Tips

- Press **Paint Deformer Weights** and select the Glue from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu.
- Delete a Glue with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. Its duplicates are deleted with it.
- Glues are live, so they update with changes to the animation.
