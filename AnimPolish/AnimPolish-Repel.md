<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Repel Attribute](#repel-attribute)
  - [Mode Details](#mode-details)
  - [Re-Bake + Re-Eval](#re-bake--re-eval)
  - [Fields](#fields)
  - [Parameters](#parameters)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [Repel Nodes and Caches](#repel-nodes-and-caches)
  - [Painting and Deleting](#painting-and-deleting)
<!-- /contents -->

# Overview

Push the surface of a mesh away from a collider mesh, like footprints in snow, or a body against a mattress.

## Basic Use

1. Choose a **Mode**.
2. Fill the fields marked **Required**, and select the meshes the Mode needs.
3. Set the **Frame Range** and press **Create Repel**.

## Modes

**Repel Others:** Pushes the selected meshes out of the Collider Faces, such as snow under a shoe. Load a whole mesh to push out of all of it.

**Repel Self (Auto):** Finds the parts of each selected mesh that come together but sit apart in the neutral pose, and keeps them apart. Useful for creating armpit clearance for clean shirt simulations. Load Evaluated Verts to only check part of it.

**Repel Self (Manual):** Keeps Evaluated Verts A and B of one mesh apart, such as for a cheek reacting to a punch.

## Extra Tips

- Use Repel Self on the body first, then Repel Others on the clothes.
- Repel Self (Auto) leaves alone parts that sit close together in the neutral pose, such as fingers and lips. Use Manual for those.
- If parts already touch in the bind pose, such as arms resting on the body, turn on **Custom Neutral Frame** and set it to a frame where they’re apart, like a T-pose.
- Where one part sinks deep into another, such as a hand through a thigh, anything caught between them can't be pushed clear.

# Technical Documentation

**API:** [Repel API](AnimPolish-API-Repel)

## Repel Attribute

The push is baked to a cache and blended onto the mesh with a keyable attribute and a paintable map. The attribute is named ‘repel_1’, or ‘repel_<name>’ with a Name, and shows as ‘Repel 1 (Others)’ in the channel box, with the Mode in brackets. 0 is off, 1 is the full push, and higher values push further.

Repel works on meshes only, not Nurbs Curves. The scene has to be saved first.

## Mode Details

The Mode buttons are labeled Others, Self (Auto), and Self (Manual). Each Mode only shows the fields and parameters it uses, and keeps its own field text while the UI is open.

- **Repel Others:** Load the Collider Faces, then select the meshes to push. The collider meshes don't need to be selected, and are left out if they are.
- **Repel Self (Auto):** Select the meshes. Loading Evaluated Verts also makes it faster on a big mesh.
- **Repel Self (Manual):** Both sides have to be on the same mesh, and nothing needs to be selected.

## Re-Bake + Re-Eval

A Repel is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Repels selected in the channel box again from the current animation, with the current parameters, such as after the animation changes. Each one keeps its Mode, fields, painted weights, and frame range. |
| Re-Eval | Updates the Repels selected in the channel box with the current parameters, without baking the animation again. Changing Iterations or the collider meshes bakes again. |

When the UI parameters don't match a selected Repel's saved ones, both buttons ask in the **Re-Evaluate Parameters Conflict** dialog: **Re-Eval From Deformer Parameters** or **Re-Eval From UI Parameters**.

Both buttons, plus Update Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer, also run with just a mesh selected, when it has only one Repel. With multiple Repels on it, select which ones in the channel box.

## Fields

| Field | Description |
| --- | --- |
| Evaluated Verts | Repel Others and Repel Self (Auto). If filled, only these vertices get pushed. In Auto, only these vertices get checked too. |
| Evaluated Verts A / B | Repel Self (Manual). The 2 sets of vertices that will avoid each other. Only these vertices get pushed, and a vertex can't be on both sides. |
| Flood Verts | If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, Repel Others and Repel Self (Auto) flood the Evaluated Verts, and Repel Self (Manual) leaves the map at 1. |
| Collider Faces | Repel Others. The selected meshes get pushed out of these faces, which can be on multiple meshes. Load a whole mesh to push out of all of it. |

**Load** loads the selected components into the field, and a selected mesh loads all of its components. Collider Faces load as faces, and the other fields as vertices. Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Right-click a field for **Reset To Default**, **Copy**, **Paste**, and **Clear**.

## Parameters

| Control | Description |
| --- | --- |
| Custom Neutral Frame | Repel Self (Auto) only. If enabled, it uses the mesh on this frame as the neutral pose at which the colliders and repelled components should not be touching, such as a T-pose. If disabled, it uses the bind pose, or the creation frame on caches. **Set** sets it to the current frame. |
| Update Components On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Collider Faces fields instead of the ones saved on the Repel. New Evaluated Verts replace painted weights, flooded again with the current Smooth Map. New Collider Faces can be on another mesh, and painted weights stay. Flood Verts always stay as saved. |
| Smooth Map | How many times the map gets smoothed after flooding the Flood Verts, or the Evaluated Verts. Saved on the blend shape as `floodSmooth`. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Gap | How far apart to keep colliders and repelled components, in scene units. Raising the attribute past 1 is usually easier than changing the Gap. |
| Softness | How many rings of nearby vertices the push spreads across, so it doesn't leave a hard dent. |
| Ease | How many frames the push takes to ease back out after contact. It never starts before contact. Grayed out with Persistent Repel on. |
| Iterations (Longer Eval) | Only change when necessary, since it adds 100% eval time for each +1. It splits each frame into this many steps, up to 16, when working out the push. Raise it when a fast moving collider skips past vertices between frames. |
| Persistent Repel | Pushed vertices never return to where they started, like footprints in snow. The dents follow deformation, and end where the Repel's frame range ends. |
| Direction | Which way Persistent Repel holds the push, along each vertex's normal. ‘In’ is into the mesh, usually right for Repel Self, and ‘Out’ is out of it, usually right for clothes over a body. |
| Subdue Motion (Longer Eval) | Reduces high-frequency vertex pops, then smooths the overall motion over this many frames. Vertices the smoothing pulls back inside get pushed out again. |
| Iron Deformation (Longer Eval) | Smooths out bumps in the deformation using a delta mush under the hood, with this many iterations. It only smooths what the Repel moved. It’s live, so blend it in/out with the Repel's Iron attribute in the channel box, like ‘repel_1_iron’. |

The toolbar eyedropper, **Load Parameters From Selection**, fills the Mode, its fields, Smooth Map, and every parameter above from the Repel selected in the channel box.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get repelled. Outside the range, the mesh plays without the Repel. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Cache Handle Frames in Settings adds frames before and after it. |
| Blend Start/End | Keys the Repel in and out over this many frames at the start and end of its range. 0 is off. **Update Keys** updates the Blend Start/End keys on the Repels selected in the channel box. |
| Update Cache From Frame Range | Changes the Repels selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Repel selected in the channel box.

Re-Bake + Re-Eval and Re-Eval use each Repel's saved frame range. With a range shift-selected on the time slider, Create Repel, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Repels with this instead of a number, so ‘shirt’ makes ‘repel_shirt’. Letters and numbers only. **Rename** renames the Repels selected in the channel box, and all associated nodes, to the Name. |

The Naming sub-toolbar's eyedropper loads the Name of the Repel selected in the channel box.

## Repel Nodes and Caches

Each Repel creates a hidden duplicate of the mesh, like ‘body_GEO_1_Rpl’, in `anipol_repel_Grp`, blended onto the mesh with a blend shape like ‘body_GEO_1_Rpl_Bs’ that the attribute drives. The push is written to Alembic (.abc) caches under `<scene>/repel` in the Scene Data Path (see [Settings](AnimPolish-Settings-and-Menus)). The bake also saves the mesh's poses, the collider's poses, and the raw push, so Re-Eval can skip stepping through the rig.

With Iron Deformation on, the smoothed push gets its own cache, like ‘body_GEO_1_Rpl_iron.abc’, played by a blend shape on the duplicate, like ‘body_GEO_1_Rpl_iron_Bs’, which the Iron attribute drives.

Press Esc during a bake to cancel it.

## Painting and Deleting

- Press the Common Button, **Paint Deformer Weights**, and select the Repel from the list to paint where it pushes.
- Deleting a Repel leaves its cache files on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
