
Wraps a mesh to another mesh, or pins it in world space. Each Wrap adds a keyable attribute to the mesh, from 0 to 1, with a paintable map.

## Wrap To Mesh

Select the meshes to wrap, then the mesh to wrap them to last, and press **Wrap To Mesh**, such as for clothes or props that need to follow a body.

Each wrapped mesh gets a hidden duplicate that's driven by a proximity wrap to a duplicate of the target, and blended back onto the original. The attribute is named for the frame it was created on, IE: `Wrap | Fr1001_1`, and drives the proximity wrap's envelope.

| Option | Description |
| --- | --- |
| Flood Verts | **Load** puts the selected vertices in the field. If it's filled, only those vertices get weight on the new Wrap's map, smoothed according to Smooth Map. **Clear** empties it. |
| Smooth Map | How many times the map is smoothed when flooding vertices. |
| Hide Data | Hides the duplicates from the outliner, and the blendShape from the channel box. |
| Wrap Falloff | The falloff of new proximity wraps, in scene units. The default of 1000 reaches the whole mesh. |

## Wrap To World

Select one or more meshes and press **Wrap To World**. Each one gets a duplicate frozen in place on the current frame, blended back onto the original, so the mesh holds still while the rig moves, such as for planting feet on the floor, or a hand on a table.

The attribute is named the same way, IE: `Wrap | Fr1001_1`, and drives the blendShape. Key it on over the frames the mesh should hold, and use Flood Verts to only hold part of it.

## Extract Animated Faces

Select faces on one mesh and press **Extract Animated Faces**. A new mesh of only those faces is created in `anipol_extractFaces_Grp`, named like `body_GEO_1_extractFaces`. It stays connected to the original, so it follows the animation, and makes a simple surface to wrap other meshes to with Wrap To Mesh.

## Extra Tips

- Press **Paint Deformer Weights** and select the Wrap from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu.
- Delete a Wrap with the **Delete Deformer/s** common button, with its attribute selected in the channel box. Its duplicates are deleted with it.
- Wraps are live, so they update with changes to the animation.
