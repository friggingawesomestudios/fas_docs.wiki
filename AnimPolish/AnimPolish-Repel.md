
Keeps meshes, or parts of one mesh, from passing through each other, such as a shirt pushed off the body, or an arm kept out of the torso. The push is baked to a cache and blended onto the mesh, so playback stays fast with Parallel evaluation and GPU Override. Each Repel adds a keyable attribute to the mesh, with a paintable map.

## Basic Use

1. Choose a Mode.
2. Fill the fields marked **Required**, and select the meshes the Mode needs. See Modes below.
3. Set the Frame Range, then press **Create Repel**. Repel steps through the frame range, works out the push on each frame, and caches it.
4. After the animation changes, select the Repel's attribute in the channel box and press **Re-Evaluate**.

The attribute is named `repel_1`, or `repel_<name>` with a Name, and shows as `Repel 1 (Others)` in the channel box, with the Mode in brackets. 0 is off, 1 is the full push, and higher values push further, so changing the Gap is rarely needed.

Repel works on meshes only, not Nurbs Curves.

## Modes

| Mode | Description |
| --- | --- |
| Repel Others | Load the Collider Faces, then select the meshes to push, IE: the body in Collider Faces, with the shirt and pants selected. The collider only comes from Collider Faces, so its mesh doesn't need to be selected, and is left out if it is. |
| Repel Self (Auto) | Select the meshes. It finds the parts of each mesh that come together in the animation but sit apart in the neutral pose, and keeps them apart. Load Evaluated Verts to only check part of it, which is much faster on a big mesh. |
| Repel Self (Manual) | Load the vertices on one side into Evaluated Verts A, and the other side into Evaluated Verts B, IE: the arm, then the side of the torso under it. Both sides have to be on the same mesh, and nothing needs to be selected. |

Each Mode only shows the fields and settings it uses, and keeps its own field text while the window is open.

## Fields

| Field | Description |
| --- | --- |
| Evaluated Verts | Recommended, for Repel Others and Repel Self (Auto). If filled, only these vertices get pushed. In Auto, they're also the only ones checked, which is much faster on a big mesh. |
| Evaluated Verts A / B | Required, for Repel Self (Manual). The vertices on each side, which are the only ones that get pushed. A vertex can't be on both sides. |
| Flood Verts | Optional. If filled, the weights are flooded to 1 on these vertices and fade out over Softness. If empty, the Evaluated Verts get flooded in Repel Others and Repel Self (Auto). |
| Collider Faces | Required, for Repel Others. The selected meshes get pushed out of these faces. Load a whole mesh to push out of all of it. |

Empty fields that the current Mode needs show **Required** in red, and ones worth filling show **Recommended** in yellow.

**Load** fills a field from the selection. Collider Faces load the faces fully inside the selected vertices, edges, or faces, or the whole selected mesh, and the other fields load vertices, with edges and faces turned into their vertices. Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer fills the field with what the Repel selected in the channel box was made with.

## Settings

| Setting | Description |
| --- | --- |
| Re-Evaluate | Re-bakes the Repels selected in the channel box from the current animation, with the current Custom Neutral Frame, Gap, Softness, Ease, Subdue Jitter, and Subdue Motion. Each one keeps its Mode, fields, painted weights, and keys. |
| Custom Neutral Frame | Repel Self (Auto) only. If enabled, the pose on this frame decides which parts get kept apart, so choose a frame where they're apart, such as a T-pose. If disabled, rigs use the bind pose, and caches, such as Alembic meshes, use the frame the Repel was created on. **Set** puts the current frame in the field. |
| Update Evaluated Verts On Re-Evaluate | If enabled, Re-Evaluate uses the fields instead of the ones saved on each Repel, for Repels made with the current Mode. If the vertices changed, the weights get flooded again with the current Softness, which replaces painted weights. Off by default. |
| Hide Data | Hides the cache duplicate from the Outliner, and the blendShape from the channel box. |
| Gap | How far apart to keep them, in scene units. The default is 1. |
| Softness | How many rings of nearby vertices the push spreads across, so it doesn't leave a dent. The default is 5. |
| Ease | How many frames the push eases in before contact and back out after, so it doesn't pop. The default is 0. |
| Subdue Jitter | Smooths out spiky or folded vertices and one or two frame pops in the push, such as where a dense mesh wraps over a nose and lips. On by default. |
| Subdue Motion | Blurs the push over this many frames, so it moves smoothly between frames instead of popping. Off by default, at 4 frames. |

**Re-Evaluate Post-Processing** updates the Repels selected in the channel box with the current settings, without baking the animation again. It only redoes the steps the changed settings need, so it's quickest when only Ease, Subdue Jitter, or Subdue Motion changed. Use the main Re-Evaluate button after the animation or the frame range changes.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get repelled. Outside the range, the mesh plays without the Repel. |
| Blend Start/End | Eases the Repel in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Keys** applies it to the Repels selected in the channel box. |
| Update Frame Range On Re-Evaluate | If enabled, Re-Evaluate uses the Frame Range above. If disabled, each Repel keeps the frame range it already has. Off by default. |

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Repels with this instead of a number. IE: `shirt` makes `repel_shirt`. Letters and numbers only. **Rename** applies it to the Repels selected in the channel box, and all associated nodes, and **Clear** empties the field. |

## How It Works

Each Repel creates a hidden duplicate of the mesh, named like `body_GEO_1_Rpl`, in `anipol_repel_Grp`, and writes the push to Alembic (.abc) caches in the scene's folder in the Scene Data Path (see Settings), under `<scene>/repel`. The duplicate is blended onto the mesh with a blendShape named like `body_GEO_1_Rpl_Bs`, and the attribute drives its weight. The bake also saves the mesh's poses, the collision mesh's poses, and the push before Subdue, so Re-Evaluate Post-Processing can skip stepping through the rig. Since the caches are Alembic, Cached Playback still works with Repels in the scene.

The progress bar shows each step: Baking steps through the rig, Repelling works out the push, and Subduing runs Subdue Jitter and Subdue Motion, when either is on. Press Esc to cancel.

## Extra Tips

- Use Repel Self on the body first, then Repel Others on the clothes, so the clothes get pushed off the corrected body.
- Repel Self (Auto) leaves alone parts that sit close together in the neutral pose, such as fingers, lips, and eyelids, so they can still touch. Use Manual for those.
- Where one part of a mesh sinks deep into another, such as a hand through a thigh, anything caught between them can't be pushed clear.
- Press **Paint Deformer Weights** and select the Repel from the list to paint where it pushes.
- Re-Evaluate, Re-Evaluate Post-Processing, Update Keys, and Rename run on the Repel attributes selected in the channel box.
- Delete a Repel with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
