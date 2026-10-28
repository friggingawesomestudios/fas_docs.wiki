
Inflates or deflates vertices along their normals, such as for restoring lost volume or bulging a muscle. It adds a keyable attribute to the mesh and a paintable map. Multiple can be stacked.

## Basic Use

Select a mesh and press **Grow/Shrink**. To only affect part of it, select those vertices instead. All other vertices get flooded to 0, smoothed according to Smooth Map.

The attribute is named `Grow/Shrink 1`, or `growShrink_<name>` with a Custom Name. It's how far the vertices move along their normals, in scene units. Positive grows, negative shrinks, and it starts at 0.1.

## Options

| Option | Description |
| --- | --- |
| Smooth Map | When running on selected vertices, all others get flooded to 0, and the map gets smoothed this many times. |
| Custom Name | Names new Grow/Shrinks with this instead of a number. IE: `belly` makes `growShrink_belly`. **Rename** gives it to the Grow/Shrinks selected in the channel box. |
| Hide Data | Keeps the Grow/Shrink's deformer and nodes out of the channel box's inputs, and its target mesh out of the outliner. |

## How It Works

On most meshes it's a `morph` deformer in Surface mode at the top of the stack. Its target is a hidden copy of the mesh's Orig shape, pushed along its normals by a `polyMoveVertex` that the attribute drives. The morph carries that push along with the deformed mesh, so it's light on playback, and deformers under it can still be changed, added, or reordered.

On a mesh fed by an animated cache, like an Alembic, the Orig shape moves every frame, so it uses a `textureDeformer` set to push along the normals instead.

## Extra Tips

- Press **Paint Deformer Weights** and pick the Grow/Shrink from the list to paint where it applies.
- Delete a Grow/Shrink with the **Delete Deformer/s** shortcut button, with its attribute selected in the channel box.
- Rename needs the Grow/Shrink's attribute selected in the channel box.
- Very large values on thin parts, like fingers, can push slightly sideways where the mesh folds tightly.
