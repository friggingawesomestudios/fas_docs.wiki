
Inflates or deflates vertices along their normals, such as for restoring lost volume or bulging a muscle. Each Inflate adds a keyable attribute to the mesh, and has a paintable map. Multiple Inflates can be stacked.

## Basic Use

1. Select a mesh. To only affect part of it, select vertices, edges, or faces instead.
2. Set the Value, then press **Create Inflate**.
3. Adjust or key the Inflate attribute in the channel box. Negative values deflate.

With components selected, all other vertices are flooded to 0 on the Inflate's map, and the edge of the map is smoothed according to Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Inflate 1 | How far the vertices move along their normals, in scene units. Positive values inflate, and negative values deflate. It starts at the value of the Value field. |

The long name is `inflate_1`. A Name replaces the number, IE: `Inflate Belly`, with the long name `inflate_belly`.

## Options

| Control | Description |
| --- | --- |
| Create Inflate | Creates an Inflate on the selected meshes, or on the selected components. |
| Value | The starting value of new Inflates. The default is 0.1. It can be changed afterward on the mesh's Inflate attribute. |
| Smooth Map | If components are selected, the edge of the map is smoothed this many times. |
| Hide Data | Hides the Inflate's deformer and nodes from the channel box's inputs. |

The eyedropper on the Inflate toolbar, Load Settings From Selected Deformer, sets Value and Smooth Map from the Inflate selected in the channel box.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Inflates with this instead of a number. IE: `belly` makes `inflate_belly`. Letters and numbers only. **Rename** applies it to the Inflates selected in the channel box, and all associated nodes, and **Clear** empties the field. |

## How It Works

On most meshes, an Inflate is a `morph` deformer in Surface mode at the top of the deformer stack, named like `body_GEO_1_Infl`. Its target is a hidden copy of the mesh's Orig shape, named like `body_GEO_1_Infl_Tgt`, in `anipol_inflate_Grp`. A `polyMoveVertex` pushes the target along its normals, and the Inflate attribute drives it. The morph carries that push along with the deformed mesh, so deformers under it can still be changed, added, or reordered.

On a mesh with something animated at the bottom of its deformer stack, such as an Alembic cache, the Orig shape changes every frame. Those meshes get a `textureDeformer` instead, named like `body_GEO_1_Infl`, with its Direction set to Normal. The Inflate attribute drives its Offset.

Inflates only work on meshes, not Nurbs Curves.

## Extra Tips

- Press **Paint Deformer Weights** and select the Inflate from the list to paint where it applies.
- Delete an Inflate with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box.
- Very large values on thin parts, such as fingers, can push slightly sideways where the mesh folds tightly.
