<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Smear Attributes](#smear-attributes)
  - [Schmear Utilities Menu](#schmear-utilities-menu)
  - [Re-Bake + Re-Eval](#re-bake--re-eval)
  - [Parameters](#parameters)
  - [Advanced Parameters](#advanced-parameters)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [Smear Nodes and Caches](#smear-nodes-and-caches)
<!-- /contents -->

# Overview

Drag meshes back toward a previous frame. Useful for adding fake motion blur smear frames, or subtle drag. Advanced mode can drag just the vertices facing the previous frame. Note that you can also create smear frames with the Sculpt tool’s Blend Sculpt sub-tool mode, Smeared.

## Basic Use

1. Choose **Simple** or **Advanced**.
2. Select a mesh and press **Create Simple Smear** or **Create Advanced Smear**.
3. On a Simple Smear, key its smear attribute on and off where you want it.

## Modes

**Simple:** Moves the entire mesh back in time. Keyed on and off manually. Quick creation.

**Advanced:** Dynamic smearing per-vertex based on timing and deformation. With **Directionally Aware Smearing** on, only the trailing side of meshes smear toward the previous pose, softly blended into the leading side. Slow creation.

## Extra Tips

- On a Simple Smear, key its delay attribute in the channel box to smear further back on the fastest frames.
- Advanced Smears smear on their own wherever the mesh moves fast, so they don’t need keys.
- For a drag and then an overshoot, put a Blubber on top of a Smear.

# Technical Documentation

**API:** [Schmear API](AnimPolish-API-Schmear)

## Smear Attributes

Schmear works on meshes and Nurbs Curves. The mesh is cached over the Frame Range, and the cache is played back Delay frames late and blended onto the mesh with a paintable map. The scene has to be saved first.

Both types get the attributes ‘smear_1’ and ‘smear_1_delay’, or ‘smear_<name>’ with a Name. Only the nice name in the channel box shows the type, like ‘Smear 1 (Smpl)’ or ‘Smear 1 (Adv)’.

- **Simple:** Key ‘smear_1’ on where you want the Smear, and key the delay attribute to change how far back it smears.
- **Advanced:** The speed of the mesh on each frame is keyed on the Smear's blend shape, so fast motion smears a lot and slow motion barely at all. ‘smear_1’ stays free to key or lower.

## Schmear Utilities Menu

The wrench button on the Schmear toolbar opens this menu. It's also at the top of the toolbar's right-click menu.

| Control | Description |
| --- | --- |
| Convert Simple <--> Advanced | Converts the Smears selected in the channel box between Simple and Advanced. The caches are reused and the attribute names don't change, so keys and scripts still work. Smears converted to Advanced get the current Advanced parameters and Blend Start/End. |

## Re-Bake + Re-Eval

A Smear is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Smears selected in the channel box again from the current animation, such as after the animation or painted weights change. In Advanced mode, Advanced Smears also get the current Advanced parameters. In Simple mode, they keep their own. |
| Re-Eval | Hidden in Simple mode. Updates the Advanced Smears selected in the channel box with the current Advanced parameters, without baking the animation again. Simple Smears are skipped, unless Update Evaluated Verts On Re-Eval gives them new vertices. |

In Advanced mode, when the Advanced parameters don't match a selected Advanced Smear's saved ones, both buttons ask in the **Re-Evaluate Parameters Conflict** dialog: **Re-Eval From Deformer Parameters** or **Re-Eval From UI Parameters**.

Convert, both buttons, Update Blend Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer also run with just a mesh selected, when it has only one Smear. With multiple Smears on it, select which ones in the channel box.

## Parameters

For both types of Smear.

| Control | Description |
| --- | --- |
| Evaluated Verts | If filled, only these vertices get smeared, and all other vertices are flooded to 0 on the map. It also speeds up Advanced Smears. |
| Flood Verts | If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on the Smear. New Evaluated Verts or Flood Verts replace painted weights. |
| Delay | How many frames back the mesh smears towards. Sets the delay attribute of new Smears. |
| Smooth Map | How many times the map gets smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |

**Load** loads the selected vertices into the field, and a selected mesh or curve loads all of its vertices or CVs. The arrow button next to it opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Right-click a field for **Reset To Default**, **Copy**, **Paste**, and **Clear**.

The toolbar eyedropper, **Load Parameters From Selection**, fills the type, Delay, Evaluated Verts, Flood Verts, and Smooth Map from the Smear selected in the channel box, plus the Advanced parameters from an Advanced Smear.

## Advanced Parameters

These only show in Advanced mode, and only apply to Advanced Smears.

| Control | Description |
| --- | --- |
| Ease In/Out | How many frames the Smear takes to ramp up and settle back. 1 is as fast as a Simple Smear. |
| Max Stretch | The max distance any vertex can smear, in scene units. 0 is unlimited. |
| Directionally Aware Smearing | Only the trailing side of the mesh smears, and the leading side stays put, blended into the sides by Directional Shaping Smoothness. Always off on Nurbs Curves. |
| Directional Shaping Smoothness | How gently Directionally Aware Smearing fades from the trailing side to the leading side, from 0 to 1. 0 is a hard cut. |

Max Stretch and Directionally Aware Smearing read each Smear's delay attribute, so press Re-Bake + Re-Eval after changing it. Max Stretch is only exact with a whole-number Delay.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. Cache Handle Frames in Settings adds frames before and after it. |
| Blend Start/End | Keys the Smear in and out over this many frames at the start and end of its range. 0 is off. **Update Blend Keys** updates the Blend Start/End keys on the Smears selected in the channel box. |
| Update Cache From Frame Range | Changes the Smears selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Smear selected in the channel box.

Re-Bake + Re-Eval and Re-Eval use each Smear's saved frame range. With a range shift-selected on the time slider, creating, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Smears with this instead of a number, so ‘tail’ makes ‘smear_tail’. Letters and numbers only. **Rename** renames the Smears selected in the channel box, and all associated nodes, to the Name. |

The Naming sub-toolbar's eyedropper loads the Name of the Smear selected in the channel box.

## Smear Nodes and Caches

Each Smear creates a hidden duplicate of the mesh, like ‘body_GEO_1_Smr’, cached over the Frame Range to an Alembic (.abc) file under `<scene>/smear` in the Scene Data Path (see [Settings](AnimPolish-Settings)). The cache plays at the current time minus the Delay, and the duplicate is blended onto the mesh with a blend shape, like ‘body_GEO_1_Smr_Bs’, that the Smear attribute drives. The Evaluated Verts and Flood Verts are stored on the blend shape as `smearDeformVerts` and `smearFloodVerts`.

Advanced parameters are applied to a processed copy of the cache, which is why Re-Eval is fast. Processed copies the scene doesn't use are removed when it's saved, and **Relink Moved Caches** in the General menu rebuilds one if another version of the scene needs it.

Smears go on top of the deformer stack, so they smear everything under them. If other deformers are added on top of one later, move the Smear back to the top in [Searchlight](AnimPolish-Searchlight), then press Re-Bake + Re-Eval.

Deleting a Smear leaves its cache files on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
