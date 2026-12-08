<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Subdue Attribute](#subdue-attribute)
  - [Re-Bake + Re-Eval](#re-bake--re-eval)
  - [Parameters](#parameters)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [Subdue Nodes and Caches](#subdue-nodes-and-caches)
<!-- /contents -->

# Overview

Smooths out jitter and pops in a mesh’s motion, such as from a noisy simulation. It adds a keyable attribute to the mesh to key it in/out.

## Basic Use

1. Select a mesh. To only subdue part of it, load those vertices into **Evaluated Verts**.
2. Choose a **Mode**, set the **Frame Range**, and press **Create Subdue**.

## Modes

**Subdue Motion:** Smooths the overall motion over the Subdue Motion frames. Higher is smoother, but loses more detail.

**Denoise:** Reduces high-frequency vertex pops.

**Both:** Reduces high-frequency vertex pops, then smooths the overall motion.

## Extra Tips

- **Select High Frequency Vertices** loads the vertices that jitter or pop into Evaluated Verts, which can drastically shorten eval time. Lower the **Threshold** to catch more.
- Subdue smooths everything under it in the deformer stack, so create it after your other polish to smooth that too.
- Denoise keeps the overall motion as is, so it’s the safer pick when only a few vertices pop.

# Technical Documentation

**API:** [Subdue API](AnimPolish-API-Subdue)

## Subdue Attribute

Subdue works on meshes and Nurbs Curves, and adds a paintable map along with the attribute. The attribute is named ‘subdue1’, or ‘subdue_<name>’ with a Name. Key it to turn the Subdue on and off, or lower it to preserve some of the original motion.

The scene has to be saved first.

## Re-Bake + Re-Eval

A Subdue is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Subdues selected in the channel box again from the current animation, with the current Mode and Subdue Motion value, such as after the animation changes. Each keeps its own frame range, painted weights, and Blend Start/End keys. |
| Re-Eval | Updates the Subdues selected in the channel box with the current Mode and Subdue Motion, without baking the animation again. It smooths again from the raw motion file saved by the last bake. |

When the Mode or Subdue Motion doesn't match a selected Subdue's saved ones, both buttons ask in the **Re-Evaluate Parameters Conflict** dialog: **Re-Eval From Deformer Parameters** or **Re-Eval From UI Parameters**.

Both buttons, plus Update Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer, also run with just a mesh selected, when it has only one Subdue. With multiple Subdues on it, select which ones in the channel box.

## Parameters

| Control | Description |
| --- | --- |
| Evaluated Verts | If filled, only these vertices get subdued, and all other vertices are flooded to 0 on the map. |
| Flood Verts | If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on the Subdue. New Evaluated Verts or Flood Verts replace painted weights. |
| Mode | What Subdue does to the motion. The Subdue Motion field is greyed out in Denoise. |
| Subdue Motion | How many frames the motion gets smoothed over. Higher is smoother, but loses more detail. |
| Smooth Map | How many times the map gets smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Select High Frequency Vertices | Selects the vertices of the selected meshes that jitter or pop over the Frame Range, based on the Threshold, and loads them into Evaluated Verts. It needs at least 10 frames. |
| Threshold | The field next to Select High Frequency Vertices. How jittery a vertex needs to be to get selected. Lower values select more vertices. |

**Load** loads the selected vertices into the field, and a selected mesh or curve loads all of its vertices or CVs. The arrow button next to it opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Right-click a field for **Reset To Default**, **Copy**, **Paste**, and **Clear**.

If you press Create Subdue right after Select High Frequency Vertices, Smooth Map is treated as 0, so only those vertices are smoothed, with no falloff.

The toolbar eyedropper, **Load Parameters From Selection**, fills the Mode, Subdue Motion, Evaluated Verts, Flood Verts, and Smooth Map from the Subdue selected in the channel box.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get subdued, also used by Select High Frequency Vertices. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. Cache Handle Frames in Settings adds frames before and after it. |
| Blend Start/End | Keys the Subdue in and out over this many frames at the start and end of its range. 0 is off. **Update Keys** updates the Blend Start/End keys on the Subdues selected in the channel box. |
| Update Cache From Frame Range | Changes the Subdues selected in the channel box to the Frame Range above. Unlike the other cached tools, the whole range is baked again. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Subdue selected in the channel box.

Re-Bake + Re-Eval and Re-Eval use each Subdue's saved frame range. With a range shift-selected on the time slider, Create Subdue, Select High Frequency Vertices, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Subdues with this instead of a number, so ‘tail’ makes ‘subdue_tail’. Letters and numbers only. **Rename** renames the Subdues selected in the channel box, and all associated nodes, to the Name. |

The Naming sub-toolbar's eyedropper loads the Name of the Subdue selected in the channel box.

## Subdue Nodes and Caches

Subdue creates a hidden duplicate of the mesh, like ‘body_GEO_1_Sbd’, blended onto the mesh with a blend shape like ‘body_GEO_1_Sbd_Bs’ whose envelope the attribute drives. The smoothed motion is written to an Alembic (.abc) cache under `<scene>/subdue` in the Scene Data Path (see [Settings](AnimPolish-Settings-and-Menus)), with the motion before smoothing saved next to it as a raw file for Re-Eval.

The blend shape stores the Evaluated Verts and Flood Verts as `subdueDeformVerts` and `subdueFloodVerts`, the Subdue Motion and Denoise state as `subdueRate` and `subdueDenoise`, and the raw file's path as `subdueRawFile`.

Deleting a Subdue leaves its cache files on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
