<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Attributes](#attributes)
- [Parameters](#parameters)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Inflates or deflates vertices along their normals, such as for restoring lost volume or bulging a muscle. Each Inflate adds a keyable attribute to the mesh and a paintable map. Multiple can be stacked. Works on meshes only.

## Basic Use

1. Select a mesh. To only affect part of it, select vertices, edges, or faces instead.
2. Set the Value, then press **Create Inflate**.
3. Adjust or key the Inflate attribute in the channel box. Negative values deflate.

With components selected, all other vertices get flooded to 0 on the map, smoothed by Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Inflate 1 | How far the vertices move along their normals, in scene units. Positive values inflate, and negative values deflate. It starts at the value of the Value field. |

The long name is `inflate_1`. A Name replaces the number, so ‘belly’ makes ‘Inflate Belly’, with the long name ‘inflate_belly’.

## Parameters

| Control | Description |
| --- | --- |
| Create Inflate | Creates a paintable deformer that inflates or deflates the selected meshes or components along their normals. |
| Value | The starting value of new Inflates. Change it later with the Inflate attribute in the channel box. |
| Smooth Map | With components selected, all other vertices get flooded to 0, and the map gets smoothed this many times. |
| Hide Data | Hides the data nodes of new Inflates in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |

**Load Parameters From Selection** on the Inflate toolbar sets Value, from the Inflate attribute's current value, and Smooth Map from the selected Inflate.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Inflates with this instead of a number, so ‘belly’ makes ‘inflate_belly’. Letters and numbers only. **Rename** renames the Inflates selected in the channel box, and all associated nodes, to the Name. **Clear** clears the field. |

## How It Works

On most meshes, an Inflate is a `morph` deformer in Surface mode at the top of the deformer stack, named like `body_GEO_1_Infl`. Its target is a hidden copy of the mesh's Orig shape, named like `body_GEO_1_Infl_Tgt`, in `anipol_inflate_Grp`. A `polyMoveVertex` pushes the target along its normals, and the Inflate attribute drives it. The morph carries that push along with the deformed mesh, so deformers under it can still be changed, added, or reordered.

On a mesh with something animated at the bottom of its deformer stack, such as an Alembic cache, the Orig shape changes every frame. Those meshes get a `textureDeformer` instead, named like `body_GEO_1_Infl`, with its Direction set to Normal. The Inflate attribute drives its Offset.

## Extra Tips

- Press the Common Button **Paint Deformer Weights** and select the Inflate from the list to paint where it applies.
- To delete an Inflate, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**.
- Rename and Load Parameters From Selection run on the Inflates selected in the channel box, or on a selected mesh's only Inflate when nothing is selected in the channel box.
- Very large values on thin parts, such as fingers, can push slightly sideways where the mesh folds tightly.
