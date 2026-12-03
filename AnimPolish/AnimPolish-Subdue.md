<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Re-Bake + Re-Eval](#re-bake--re-eval)
- [Parameters](#parameters)
- [Frame Range](#frame-range)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Smooths out jittery or poppy motion on a mesh by blurring each vertex's motion over time. It adds a keyable attribute to the mesh, from 0 to 1, to dial it back, and a paintable map.

## Basic Use

1. Select a mesh or Nurbs Curve. To only subdue part of it, load those vertices into **Evaluated Verts**.
2. Choose a Mode, set the Frame Range, and press **Create Subdue**. Subdue steps through the Frame Range once, smooths the motion, and blends the result back onto the mesh.

The attribute is named ‘subdue1’, or ‘subdue_<name>’ with a Name. Key it to turn the Subdue on and off, or lower it to preserve some of the original motion.

Subdue reads the mesh as it is on each frame, with every deformer on it, so create it after the other deformers. The scene has to be saved first.

## Re-Bake + Re-Eval

A Subdue is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Subdues selected in the channel box again from the current animation, with the current Mode and Subdue Motion, such as after the animation changes. Each keeps its own frame range, and its Evaluated Verts unless Update Evaluated Verts On Re-Eval is on. Painted weights, Blend Start/End keys, and the name are preserved. |
| Re-Eval | Updates the Subdues selected in the channel box with the current Mode and Subdue Motion, without baking the animation again. It smooths again from the raw motion file saved by the last bake. |

When the Mode or Subdue Motion doesn't match what a selected Subdue was made with, both buttons ask which to use in the **Re-Evaluate Parameters Conflict** dialog. **Re-Eval From Deformer Parameters** keeps each Subdue's own parameters and fills the UI with them, and **Re-Eval From UI Parameters** uses the UI's.

Both buttons, plus Update Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer, also run with just a mesh selected, when it has only one Subdue. With multiple Subdues on it, select which ones in the channel box.

## Parameters

| Control | Description |
| --- | --- |
| Evaluated Verts | Optional. If filled, only these vertices get subdued, which is much faster on a big mesh, and all other vertices are flooded to 0 on the map. |
| Flood Verts | Optional. If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Mode | What Subdue does to the motion. **Subdue Motion** blurs the motion. **Denoise** only removes one or two frame pops, so the Subdue Motion field is grayed out. **Both** removes the pops first, then blurs. |
| Subdue Motion | How many frames the motion is blurred over. Higher is smoother, but loses more detail. |
| Smooth Map | How many times the map is smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on each Subdue. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. |
| Hide Data | Hides the data nodes of new Subdues in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |
| Select High Frequency Vertices | Selects the vertices of the selected meshes that jitter or pop over the Frame Range, scoring above the Threshold in the field next to it, and loads them into Evaluated Verts. Lower the Threshold to select more. It needs at least 10 frames. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, selected edges and faces load their vertices, and a selected mesh or curve loads all of its vertices or CVs. The arrow button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the Subdue selected in the channel box, and **Clear**.

If you press Create Subdue right after Select High Frequency Vertices, Smooth Map is treated as 0, so only those vertices are smoothed, with no falloff.

The eyedropper on the Subdue toolbar, **Load Parameters From Selection**, fills the Mode, Subdue Motion, Evaluated Verts, Flood Verts, and Smooth Map from the Subdue selected in the channel box.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get subdued, also used by Select High Frequency Vertices. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held, so use Blend Start/End to ease them out. |
| Blend Start/End | Eases the Subdue in and out over this many frames at the start and end of its range. 0 is off. **Update Keys** updates the Blend Start/End keys on the Subdues selected in the channel box. |
| Update Cache From Frame Range | Changes the Subdues selected in the channel box to the Frame Range above. Unlike the other cached tools, the whole range is baked again. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Subdue selected in the channel box. With Script Jobs on, this also happens when the selection changes.

Re-Bake + Re-Eval and Re-Eval use each Subdue's saved frame range. With a range shift-selected on the timeline, Create Subdue, Select High Frequency Vertices, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Subdues with this instead of a number, so ‘tail’ makes ‘subdue_tail’. Letters and numbers only. **Rename** renames the Subdues selected in the channel box, and all associated nodes, to the Name, and **Clear** empties the field. |

The Naming sub-toolbar's eyedropper loads the Name of the Subdue selected in the channel box.

## How It Works

Subdue creates a hidden duplicate of the mesh, named like ‘body_GEO_1_Sbd’, and writes the smoothed motion to an Alembic (.abc) cache on it, in the scene's folder in the Scene Data Path (see [Settings](AnimPolish-Settings-and-Menus)), under `<scene>/subdue`. The motion before smoothing is saved next to it as a raw file, which Re-Eval smooths again. The duplicate is blended onto the mesh with a blendShape named like ‘body_GEO_1_Sbd_Bs’, and the attribute drives its envelope. Since the caches are Alembic, Cached Playback still works with Subdues in the scene.

The Evaluated Verts and Flood Verts are saved on the blendShape as `subdueDeformVerts` and `subdueFloodVerts`, the Mode and Subdue Motion as `subdueDenoise` and `subdueRate`, and the raw file's path as `subdueRawFile`.

Denoise compares each value to the frames around it, and replaces it if it jumps away from them. Subdue Motion is a Gaussian blur about that many frames wide.

## Extra Tips

- Select High Frequency Vertices finds the vertices that jitter or pop, so Create Subdue only smooths those.
- After the animation changes, select the Subdue's attribute in the channel box and press Re-Bake + Re-Eval. Re-Eval applies a new Mode or Subdue Motion without baking again.
- To delete a Subdue, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
