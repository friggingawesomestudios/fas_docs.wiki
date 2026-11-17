
Inflates or deflates vertices along their normals, such as for restoring lost volume or bulging a muscle. It adds a keyable attribute to the mesh and a paintable map. Multiple can be stacked.

## Basic Use

Select a mesh and press **Create Grow/Shrink**. To only affect part of it, select those vertices, edges, or faces instead. All other vertices are flooded to 0, smoothed according to Smooth Map.

The attribute is named `growShrink_1`, shown as `Grow/Shrink 1` in the channel box, or `growShrink_<name>` with a Name. Its value is how far the vertices move along their normals, in scene units. Positive values grow, and negative values shrink. It starts at the Value field, which is 0.1 by default.

## Options

| Option | Description |
| --- | --- |
| Value | The starting value of new Grow/Shrinks. It can be changed afterward on the mesh's Grow/Shrink attribute. |
| Smooth Map | When running on selected vertices, all others are flooded to 0, and the map is smoothed this many times. |
| Hide Data | Hides the Grow/Shrink's deformer and nodes from the channel box's inputs, and its target mesh from the outliner. |

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Grow/Shrinks with this instead of a number. IE: `belly` makes `growShrink_belly`. Letters and numbers only. **Rename** applies it to the Grow/Shrinks selected in the channel box, and **Clear** empties the field. |

## How It Works

On most meshes, it's a `morph` deformer in Surface mode at the top of the stack. Its target is a hidden copy of the mesh's Orig shape, pushed along its normals by a `polyMoveVertex` that the attribute drives. The morph carries that push along with the deformed mesh, so it's light on playback, and deformers under it can still be changed, added, or reordered.

On a mesh driven by an animated cache, such as an Alembic cache, the Orig shape moves every frame, so it uses a `textureDeformer` set to push along the normals instead.

## Extra Tips

- Press **Paint Deformer Weights** and select the Grow/Shrink from the list to paint where it applies.
- Delete a Grow/Shrink with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box.
- Rename runs on the Grow/Shrink attribute selected in the channel box.
- Very large values on thin parts, such as fingers, can push slightly sideways where the mesh folds tightly.
