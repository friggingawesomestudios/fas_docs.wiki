<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Modes](#modes)
- [Re-Bake + Re-Eval](#re-bake--re-eval)
- [Fields](#fields)
- [Parameters](#parameters)
- [Frame Range](#frame-range)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Keeps meshes, or parts of one mesh, from passing through each other, such as a shirt pushed off the body, or an arm kept out of the torso. The push is baked to a cache and blended onto the mesh with a keyable attribute, which can go past 1 to push further, and a paintable map.

## Basic Use

1. Choose a Mode.
2. Fill the fields marked **Required**, and select the meshes the Mode needs. See Modes below.
3. Set the Frame Range and press **Create Repel**. Repel steps through the frame range, works out the push on each frame, and caches it.
4. After the animation changes, select the Repel's attribute in the channel box and press **Re-Bake + Re-Eval**.

The attribute is named ‘repel_1’, or ‘repel_<name>’ with a Name, and shows as ‘Repel 1 (Others)’ in the channel box, with the Mode in brackets. 0 is off, 1 is the full push, and higher values push further, so changing the Gap is rarely needed.

Repel works on meshes only, not Nurbs Curves. The scene has to be saved first.

## Modes

| Mode | Description |
| --- | --- |
| Repel Others | Pushes the selected meshes out of the Collider Faces, such as clothes off the body. Load the Collider Faces, then select the meshes to push, like the body in Collider Faces, with the shirt and pants selected. The collider only comes from Collider Faces, so its mesh doesn't need to be selected, and is left out if it is. |
| Repel Self (Auto) | Finds the parts of each selected mesh that come together in the animation but sit apart in the neutral pose, and keeps them apart. Load Evaluated Verts to only check part of it, which is much faster on a big mesh. |
| Repel Self (Manual) | Keeps Evaluated Verts A and B on one mesh apart, such as an arm and the side of the torso under it. Both sides have to be on the same mesh, and nothing needs to be selected. |

The Mode buttons are labeled Others, Self (Auto), and Self (Manual). Each Mode only shows the fields and parameters it uses, and keeps its own field text while the UI is open.

## Re-Bake + Re-Eval

A Repel is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Repels selected in the channel box again from the current animation, with the current parameters, such as after the animation changes. Each one keeps its Mode, fields, painted weights, keys, and frame range. |
| Re-Eval | Updates the Repels selected in the channel box with the current parameters, without baking the animation again. It starts from the poses and push the last bake saved, and only redoes the steps the changed parameters need. New Iterations or new collider meshes bake again. |

When the UI parameters don't match the ones a selected Repel was made with, both buttons ask which to use in the **Re-Evaluate Parameters Conflict** dialog. **Re-Eval From Deformer Parameters** keeps each Repel's own parameters and fills the UI with them, and **Re-Eval From UI Parameters** uses the UI's.

Both buttons, plus Update Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer, also run with just a mesh selected, when it has only one Repel. With multiple Repels on it, select which ones in the channel box.

## Fields

| Field | Description |
| --- | --- |
| Evaluated Verts | Recommended, for Repel Others and Repel Self (Auto). If filled, only these vertices get pushed. In Auto, they're also the only ones checked, which is much faster on a big mesh. |
| Evaluated Verts A / B | Required, for Repel Self (Manual). The vertices on each side, which are the only ones that get pushed. A vertex can't be on both sides. |
| Flood Verts | Optional. If filled, the weights are flooded to 1 on these vertices and fade out over Softness. If empty, the Evaluated Verts get flooded in Repel Others and Repel Self (Auto). |
| Collider Faces | Required, for Repel Others. The selected meshes get pushed out of these faces, which can be on multiple meshes. Load a whole mesh to push out of all of it. |

Empty fields that the current Mode needs show **Required** in red, and ones worth filling show **Recommended** in yellow.

**Load** fills a field from the selection. Collider Faces load the faces fully inside the selected vertices, edges, or faces, or all faces of a selected mesh. The other fields load vertices, with edges and faces turned into their vertices. Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer fills the field with what the Repel selected in the channel box saved for it.

## Parameters

| Control | Description |
| --- | --- |
| Hide Data | Hides the data nodes of new Repels in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |
| Custom Neutral Frame | Repel Self (Auto) only, and hidden in the other Modes. If enabled, the pose on this frame decides which parts get kept apart, so choose a frame where they're apart, such as a T-pose. If disabled, rigs use the bind pose, and caches, such as Alembic meshes, use the frame the Repel was created on. **Set** puts the current frame in the field. |
| Update Components On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts fields, plus Collider Faces in Repel Others, instead of the ones saved on each Repel made with the current Mode. New Evaluated Verts flood the weights again with the current Softness, which replaces painted weights. New Collider Faces can be on another mesh, and painted weights are preserved. Flood Verts always stay as saved. |
| Gap | How far apart to keep them, in scene units. |
| Softness | How many rings of nearby vertices the push spreads across, so it doesn't leave a dent. |
| Ease | How many frames the push takes to ease back out after contact, so it doesn't pop back. It never starts before contact. Grayed out with Persistent Repel on, since held pushes never ease out. |
| Iterations (Longer Eval) | Splits each frame into this many steps when working out the push, up to 16. Raise it when a fast moving collider skips past vertices between frames, so 4 checks every quarter frame. Only whole frames are cached. |
| Persistent Repel | Pushed vertices never return to where they started, like footprints in snow or a dent in a cushion. Each vertex holds the furthest it's been pushed, and the dents follow deformation. The dents end where the Repel's frame range ends. |
| Direction | Which way Persistent Repel holds the push, along each vertex's normal. ‘In’ holds pushes into the mesh, usually right for Repel Self, and ‘Out’ holds pushes out of it, usually right for clothes over a body. Grayed out with Persistent Repel off. |
| Subdue Motion (Longer Eval) | Smooths out spiky or folded vertices and one or two frame pops in the push, then blurs it over this many frames, so it moves smoothly between frames. Points the blur pulls back in get pushed out again. |
| Iron Deformation (Longer Eval) | Smooths out bumps in the push with a baked Delta Mush, using this many iterations. It only smooths what the Repel moved, and keeps the push where smoothing would bring points back inside. The Repel's Iron attribute, like ‘repel_1_iron’, shown as ‘Repel 1 (Others): Iron’, blends it from 0 to 1. |

The eyedropper on the Repel toolbar, **Load Parameters From Selection**, fills the Mode, its fields, Custom Neutral Frame, and every parameter above from the Repel selected in the channel box.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get repelled. Outside the range, the mesh plays without the Repel. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. |
| Blend Start/End | Eases the Repel in and out over this many frames at the start and end of its range. 0 is off. **Update Keys** updates the Blend Start/End keys on the Repels selected in the channel box. |
| Update Cache From Frame Range | Changes the Repels selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Repel selected in the channel box. With Script Jobs on, this also happens when the selection changes.

Re-Bake + Re-Eval and Re-Eval use each Repel's saved frame range. With a range shift-selected on the timeline, Create Repel, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Repels with this instead of a number, so ‘shirt’ makes ‘repel_shirt’. Letters and numbers only. **Rename** renames the Repels selected in the channel box, and all associated nodes, to the Name, and **Clear** empties the field. |

The Naming sub-toolbar's eyedropper loads the Name of the Repel selected in the channel box.

## How It Works

Each Repel creates a hidden duplicate of the mesh, named like ‘body_GEO_1_Rpl’, in `anipol_repel_Grp`, and writes the push to Alembic (.abc) caches in the scene's folder in the Scene Data Path (see [Settings](AnimPolish-Settings-and-Menus)), under `<scene>/repel`. The duplicate is blended onto the mesh with a blendShape named like ‘body_GEO_1_Rpl_Bs’, and the attribute drives its weight. The bake also saves the mesh's poses, the collision mesh's poses, and the push before Subdue Motion, so Re-Eval can skip stepping through the rig. Since the caches are Alembic, Cached Playback still works with Repels in the scene.

With Iron Deformation on, the smoothed push is saved as its own cache, named like ‘body_GEO_1_Rpl_iron.abc’, and played by a blendShape on the duplicate, named like ‘body_GEO_1_Rpl_iron_Bs’, which the Iron attribute drives.

The progress bar shows each step: Baking steps through the rig, Repelling works out the push, Subduing runs Subdue Motion, Persistent Repel, Softness, and Ease, and Ironing runs Iron Deformation, when it's on. With only Persistent Repel on, the Subduing step is labeled Persisting. Press Esc to cancel.

## Extra Tips

- Use Repel Self on the body first, then Repel Others on the clothes, so the clothes get pushed off the corrected body.
- Repel Self (Auto) leaves alone parts that sit close together in the neutral pose, such as fingers, lips, and eyelids, so they can still touch. Use Manual for those.
- Where one part of a mesh sinks deep into another, such as a hand through a thigh, anything caught between them can't be pushed clear.
- Press the Common Button **Paint Deformer Weights** and select the Repel from the list to paint where it pushes.
- To delete a Repel, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
