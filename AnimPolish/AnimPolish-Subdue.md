
Smooths out jittery or poppy motion on a mesh by blurring each vertex's motion over time. It adds a keyable attribute to the mesh, from 0 to 1, and a paintable map.

## Basic Use

1. Select a mesh and press **Create Subdue**. To only affect part of it, select those vertices instead.
2. Subdue steps through the Frame Range once, smooths the motion, and blends the result back onto the mesh.

The attribute is named `subdue1`, or `subdue_<name>` with a Name. Key it to turn the Subdue on and off, or lower it to preserve some of the original motion.

Subdue reads the mesh as it is on each frame, with every deformer on it, so create it after the other deformers.

## Settings

| Setting | Description |
| --- | --- |
| Re-Evaluate | Rebuilds the Subdues selected in the channel box from the current animation, over their original frame range, with the current Mode and Subdue Motion settings. Painted weights, blend keys, and the name are preserved. |
| Mode | **Subdue Motion** blurs the motion. **Denoise** only removes one or two frame pops. **Subdue Motion + Denoise** removes the pops first, then blurs. |
| Subdue Motion | How many frames the motion is blurred over. Higher values are smoother, but lose more detail. |
| Smooth Map | When running on selected vertices, all others are flooded to 0, and the map is smoothed this many times. |
| Hide Data | Hides the cache duplicate from the outliner, and the blendShape from the channel box. |

## High Frequency Vertices

| Control | Description |
| --- | --- |
| Select High Frequency Vertices | Selects the vertices on the selected meshes that jitter or pop over the Frame Range, scoring above the Threshold. Lower the Threshold to select more. Smooth motion scores about 0.2. Needs at least 10 frames. |

If you press Create Subdue right after Select High Frequency Vertices, Smooth Map is skipped, so only those vertices are smoothed, with no falloff.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get subdued. Outside the range, the first and last frames are held, so use Blend Start/End to ease them out. |
| Blend Start/End | Eases the Subdue in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Keys** applies it to the Subdues selected in the channel box. |

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Subdues with this instead of a number. IE: `tail` makes `subdue_tail`. Letters and numbers only. **Rename** applies it to the Subdues selected in the channel box, and **Clear** empties the field. |

## How It Works

Subdue creates a hidden duplicate of the mesh and writes the smoothed motion to an Alembic (.abc) cache on it, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/subdue`. The duplicate is blended onto the mesh with a blendShape, and the attribute drives its envelope. Since the cache is Alembic, Cached Playback still works with Subdues in the scene.

Denoise compares each value to the 5 frames around it, and replaces it with their median if it jumps away from them. Subdue Motion is a Gaussian blur about that many frames wide.

## Extra Tips

- Re-Evaluate, Update Keys, and Rename run on the Subdue attributes selected in the channel box.
- Re-Evaluate after the animation changes. A Subdue is a cache, so it doesn't update with the animation.
- Delete a Subdue with the **Delete Deformer/s** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
- Red errors about faces on referenced meshes can be ignored.
