
Inflates or deflates vertices along their normals, such as for restoring lost volume or bulging a muscle. It adds a keyable attribute to the mesh and a paintable map. Multiple can be stacked.

## Basic Use

Select a mesh and press **Grow/Shrink**. To only affect part of it, select those vertices instead. All other vertices get flooded to 0, smoothed according to Smooth Map.

The attribute is named `Grow/Shrink 1`, or `growShrink_<name>` with a Custom Name. It's how far the vertices move along their normals, in scene units. Positive grows, negative shrinks, and it starts at 0.1.

## Options

| Option | Description |
| --- | --- |
| Smooth Map | When running on selected vertices, all others get flooded to 0, and the map gets smoothed this many times. |
| Custom Name | Names new Grow/Shrinks with this instead of a number. IE: `belly` makes `growShrink_belly`. **Rename** gives it to the Grow/Shrinks selected in the channel box. |
| Hide Data | Keeps the Grow/Shrink's blendShape and nodes out of the channel box's inputs. |

## How It Works

A `polyMoveVertex` node pushes the vertices along their normals, and its output is a blendShape target on the mesh. The attribute drives the push. When vertices are selected on creation, only the painted area and a couple of rings around it are deformed, which keeps heavy meshes fast.

## Extra Tips

- Press **Paint Deformer Weights** and pick the Grow/Shrink from the list to paint where it applies.
- Delete a Grow/Shrink with the **Delete Deformer/s** shortcut button, with its attribute selected in the channel box.
- Rename needs the Grow/Shrink's attribute selected in the channel box.
