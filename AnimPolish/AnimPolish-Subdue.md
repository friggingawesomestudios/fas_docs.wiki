
Smooths out jittery or poppy motion on a mesh by blurring each vertex's motion over time. It adds a keyable attribute to the mesh, from 0 to 1, to dial it back, and a paintable map.

## Basic Use

1. Select a mesh and press **Subdue**. To only affect part of it, select those vertices instead.
2. Subdue steps through the Frame Range once, smooths the motion, and blends the result back onto the mesh.

The attribute is named `Subdue1`, or `subdue_<name>` with a Custom Name. Key it to turn the Subdue on and off, or turn it down to keep some of the original motion.

Subdue reads the mesh as it is on each frame, with every deformer that's on it, so it goes on after the other tools.

## Settings

| Setting | Description |
| --- | --- |
| Re-Evaluate Subdue | Rebuilds the Subdues selected in the channel box from the current animation, over their original frame range, with the current Mode and Subdue Motion settings. Painted weights, blend keys, and the name are kept. |
| Mode | **Subdue Motion** blurs the motion. **Denoise** only removes one or two frame pops. **Subdue Motion + Denoise** removes the pops first, then blurs. |
| Subdue Motion | How many frames the motion gets blurred over. Higher is smoother, but loses more detail. |
| Smooth Map | When running on selected vertices, all others get flooded to 0, and the map gets smoothed this many times. |
| Hide Data | Hides the cache duplicate from the outliner, and the blendShape from the channel box. |

## Frame Range, Blend, And Name

| Control | Description |
| --- | --- |
| Frame Range | The frames that get subdued. Outside the range, the first and last frames are held, so use Blend Start/End to ease them out. |
| Blend Start/End | Eases the Subdue in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Keys** gives it to the Subdues selected in the channel box. |
| Custom Name | Names new Subdues with this instead of a number. IE: `tail` makes `subdue_tail`. **Rename** gives it to the Subdues selected in the channel box. |

## High Frequency Vertices

| Control | Description |
| --- | --- |
| Select High Frequency Vertices | Selects the vertices of the selected meshes that jitter or pop over the Frame Range, scoring above the Threshold. Lower the Threshold to catch more. Smooth motion scores about 0.2. Needs at least 10 frames. |

If you press Subdue right after Select High Frequency Vertices, Smooth Map is skipped, so only those vertices get smoothed, with no falloff.

## How It Works

Subdue makes a hidden duplicate of the mesh and writes the smoothed motion into an Alembic (.abc) cache on it, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/subdue`. Since the cache is Alembic, Cached Playback keeps working with Subdues in the scene. The duplicate is blended onto the mesh with a blendShape, and the attribute drives its envelope. The rig is only stepped through once, and the smoothing is done in memory, with numpy when the Maya version has it.

Denoise checks each value against the 5 frames around it, and swaps it for their middle value if it jumps away from them. Subdue Motion is a Gaussian blur about that many frames wide, holding the first and last frames at the ends.

## Extra Tips

- Delete a Subdue with the **Delete Deformer/s** shortcut button, with its attribute selected in the channel box. The cache files stay on disk. If no scene was saved with them yet, they get cleaned up when the scene is saved.
- Re-Evaluate after the animation changes. The Subdue is a cache, so it doesn't follow on its own.
- Red errors about faces on referenced meshes can be ignored.
- Re-Evaluate Subdue, Update Keys, and Rename need the Subdue's attribute selected in the channel box.
