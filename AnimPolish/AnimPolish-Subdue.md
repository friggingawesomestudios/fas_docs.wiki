
Smooths out jittery or poppy motion on a mesh by blurring each vertex's motion over time. It adds a keyable attribute to the mesh, from 0 to 1, and a paintable map.

## Basic Use

1. Select a mesh or Nurbs Curve and press **Create Subdue**. To only affect part of it, load those vertices into **Evaluated Verts** first.
2. Subdue steps through the Frame Range once, smooths the motion, and blends the result back onto the mesh.

The attribute is named `subdue1`, or `subdue_<name>` with a Name. Key it to turn the Subdue on and off, or lower it to preserve some of the original motion.

Subdue reads the mesh as it is on each frame, with every deformer on it, so create it after the other deformers.

## Settings

| Setting | Description |
| --- | --- |
| Re-Evaluate | Rebuilds the Subdues selected in the channel box from the current animation, with the current Mode and Subdue Motion settings. Each keeps its own frame range, and its Evaluated Verts unless Update Evaluated Verts On Re-Evaluate is on. Painted weights, blend keys, and the name are preserved. If nothing is selected in the channel box, it runs on the selected mesh's only Subdue. |
| Evaluated Verts | Optional. If filled, only these vertices are subdued, which is much faster on a big mesh, and all other vertices are flooded to 0 on the map. |
| Flood Verts | Optional. If filled, the map is flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts are flooded. |
| Mode | What Subdue does to the motion. **Subdue Motion** blurs the motion. **Denoise** only removes one or two frame pops, so the Subdue Motion field is grayed out. **Both** removes the pops first, then blurs. |
| Subdue Motion | How many frames the motion is blurred over. Higher values are smoother, but lose more detail. |
| Smooth Map | How many times the map is smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Evaluate | If enabled, Re-Evaluate uses the Evaluated Verts and Flood Verts fields instead of the ones saved on each Subdue. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. Off by default. |
| Hide Data | Hides the blendShape from the channel box. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, and selected edges and faces load their vertices. The menu button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the Subdue selected in the channel box, and **Clear**.

## High Frequency Vertices

| Control | Description |
| --- | --- |
| Select High Frequency Vertices | Selects the vertices on the selected meshes that jitter or pop over the Frame Range, scoring above the Threshold, and loads them into Evaluated Verts. Lower the Threshold to select more. Smooth motion scores about 0.2, and it needs at least 10 frames. |

If you press Create Subdue right after Select High Frequency Vertices, Smooth Map is treated as 0, so only those vertices are smoothed, with no falloff.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get subdued, also used by Select High Frequency Vertices. Outside the range, the first and last frames are held, so use Blend Start/End to ease them out. |
| Blend Start/End | Eases the Subdue in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Keys** applies it to the Subdues selected in the channel box. |
| Update Cache From Frame Range | Changes the Subdues selected in the channel box to the Frame Range above. A Subdue only saves its smoothed cache, so the whole range is worked out again. |

The eyedropper next to Frame Range loads the frame range of the Subdue selected in the channel box. Re-Evaluate always uses each Subdue's saved frame range. With a range shift-selected on the timeline, creating and Re-Evaluate ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Subdues with this instead of a number. IE: `tail` makes `subdue_tail`. Letters and numbers only. **Rename** applies it to the Subdues selected in the channel box, and **Clear** empties the field. |

## How It Works

Subdue creates a hidden duplicate of the mesh and writes the smoothed motion to an Alembic (.abc) cache on it, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/subdue`. The scene has to be saved first. The duplicate is blended onto the mesh with a blendShape, and the attribute drives its envelope. Since the cache is Alembic, Cached Playback still works with Subdues in the scene.

The Evaluated Verts and Flood Verts are saved on the blendShape as `subdueDeformVerts` and `subdueFloodVerts`, for Re-Evaluate and Load From Selected Deformer.

Denoise compares each value to the 5 frames around it, and replaces it with their median if it jumps away from them. Subdue Motion is a Gaussian blur about that many frames wide.

## Extra Tips

- Update Keys, Rename, and Load From Selected Deformer run on the Subdue attributes selected in the channel box. Re-Evaluate and Update Cache From Frame Range do too, or run on a selected mesh's only Subdue when nothing is selected in the channel box.
- The eyedropper on the Subdue toolbar loads the Mode, Subdue Motion, Evaluated Verts, Flood Verts, and Smooth Map from the Subdue selected in the channel box. The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End.
- Re-Evaluate after the animation changes. A Subdue is a cache, so it doesn't update with the animation.
- Delete a Subdue with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
- Red errors about faces on referenced meshes can be ignored.
