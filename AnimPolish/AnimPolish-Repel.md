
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

The Mode buttons are labeled Others, Self (Auto), and Self (Manual). Each Mode only shows the fields and settings it uses, and keeps its own field text while the window is open.

## Fields

| Field | Description |
| --- | --- |
| Evaluated Verts | Recommended, for Repel Others and Repel Self (Auto). If filled, only these vertices get pushed. In Auto, they're also the only ones checked, which is much faster on a big mesh. |
| Evaluated Verts A / B | Required, for Repel Self (Manual). The vertices on each side, which are the only ones that get pushed. A vertex can't be on both sides. |
| Flood Verts | Optional. If filled, the weights are flooded to 1 on these vertices and fade out over Softness. If empty, the Evaluated Verts get flooded in Repel Others and Repel Self (Auto). |
| Collider Faces | Required, for Repel Others. The selected meshes get pushed out of these faces, which can be on more than one mesh. Load a whole mesh to push out of all of it. |

Empty fields that the current Mode needs show **Required** in red, and ones worth filling show **Recommended** in yellow.

**Load** fills a field from the selection. Collider Faces load the faces fully inside the selected vertices, edges, or faces, or the whole selected mesh, and the other fields load vertices, with edges and faces turned into their vertices. Each field's arrow button opens a menu with **Select In Scene**, **Load From Selected Deformer**, and **Clear**. Load From Selected Deformer fills the field with what the Repel selected in the channel box was made with.

## Settings

| Setting | Description |
| --- | --- |
| Re-Evaluate | Re-bakes the Repels selected in the channel box from the current animation, with the current settings and Custom Neutral Frame. Each one keeps its Mode, fields, painted weights, keys, and frame range. If nothing is selected in the channel box, it runs on the selected mesh's only Repel. |
| Hide Data | Hides the blendShape from the channel box. |
| Custom Neutral Frame | Repel Self (Auto) only. If enabled, the pose on this frame decides which parts get kept apart, so choose a frame where they're apart, such as a T-pose. If disabled, rigs use the bind pose, and caches, such as Alembic meshes, use the frame the Repel was created on. **Set** puts the current frame in the field. |
| Update Components On Re-Evaluate | If enabled, Re-Evaluate uses the Evaluated Verts fields, plus Collider Faces in Repel Others, instead of the ones saved on each Repel made with the current Mode. New Evaluated Verts flood the weights again with the current Softness, which replaces painted weights. New Collider Faces can be on another mesh, and painted weights are preserved. Flood Verts always stay as saved. Off by default. |
| Gap | How far apart to keep them, in scene units. The default is 1. |
| Softness | How many rings of nearby vertices the push spreads across, so it doesn't leave a dent. The default is 5. |
| Ease | How many frames the push takes to ease back out after contact, so it doesn't pop back. It never starts before contact. Grayed out with Persistent Repel on, since held pushes never ease out. The default is 0. |
| Iterations (Longer Eval) | Splits each frame into this many steps when working out the push, from 1 to 16. Raise it when a fast moving collider skips past vertices between frames, IE: 4 is every quarter frame. Only whole frames are cached. The default is 1. |
| Persistent Repel | Pushed vertices never return to where they started, like footprints in snow or a dent in a cushion. Each vertex holds the furthest it's been pushed, and the dents move with the mesh. The dents end where the Repel's frame range ends. Off by default. |
| Direction | Which way Persistent Repel holds the push, along each vertex's normal. 'In' holds pushes into the mesh, usually right for Repel Self, and 'Out' holds pushes out of it, usually right for clothes over a body. Only used with Persistent Repel on. The default is 'In'. |
| Subdue Motion (Longer Eval) | Smooths out spiky or folded vertices and one or two frame pops in the push, then blurs it over this many frames, so it moves smoothly between frames. Points the blur pulls back in get pushed out again. On by default, at 4 frames. |
| Iron Deformation (Longer Eval) | Smooths out bumps in the push with a baked Delta Mush, using this many iterations. It only smooths what the Repel moved, and keeps the push where smoothing would bring points back inside. The Repel's Iron attribute, IE: `repel_1_iron`, blends it from 0 to 1. On by default, at 3 iterations. |

**Re-Evaluate Post-Processing** updates the Repels selected in the channel box with the current settings, without baking the animation again. It starts from the saved push unless Gap, the Custom Neutral Frame, or, in Repel Self (Auto), Softness changed. A changed Iterations bakes the animation again, and turning Iron Deformation off is instant. Use the main Re-Evaluate button after the animation or frame range changes. The button next to it, **Load Post-Processing From Selected Deformer**, fills Gap, Softness, Ease, Iterations, Subdue Motion, Iron Deformation, Persistent Repel, and its Direction from the Repel selected in the channel box.

The eyedropper on the Repel toolbar, Load Settings From Selected Deformer, fills the Mode, its fields, Custom Neutral Frame, and the post-processing settings. The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get repelled. Outside the range, the mesh plays without the Repel. The eyedropper loads the frame range of the Repel selected in the channel box. |
| Blend Start/End | Eases the Repel in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Keys** applies it to the Repels selected in the channel box. |
| Update Cache From Frame Range | Changes the Repels selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

Re-Evaluate always uses each Repel's saved frame range. With a range shift-selected on the timeline, creating and Re-Evaluate ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Repels with this instead of a number. IE: `shirt` makes `repel_shirt`. Letters and numbers only. **Rename** applies it to the Repels selected in the channel box, and all associated nodes, and **Clear** empties the field. |

## How It Works

Each Repel creates a hidden duplicate of the mesh, named like `body_GEO_1_Rpl`, in `anipol_repel_Grp`, and writes the push to Alembic (.abc) caches in the scene's folder in the Scene Data Path (see Settings), under `<scene>/repel`. The duplicate is blended onto the mesh with a blendShape named like `body_GEO_1_Rpl_Bs`, and the attribute drives its weight. The bake also saves the mesh's poses, the collision mesh's poses, and the push before Subdue, so Re-Evaluate Post-Processing can skip stepping through the rig. Since the caches are Alembic, Cached Playback still works with Repels in the scene.

With Iron Deformation on, the smoothed push is saved as its own cache, named like `body_GEO_1_Rpl_iron.abc`, and played by a blendShape on the duplicate, named like `body_GEO_1_Rpl_iron_Bs`, which the Iron attribute drives.

The progress bar shows each step: Baking steps through the rig, Repelling works out the push, Subduing runs Subdue Motion, Persistent Repel, Softness, and Ease, and Ironing runs Iron Deformation, when it's on. With only Persistent Repel on, the Subduing step is labeled Persisting. Press Esc to cancel.

## Extra Tips

- Use Repel Self on the body first, then Repel Others on the clothes, so the clothes get pushed off the corrected body.
- Repel Self (Auto) leaves alone parts that sit close together in the neutral pose, such as fingers, lips, and eyelids, so they can still touch. Use Manual for those.
- Where one part of a mesh sinks deep into another, such as a hand through a thigh, anything caught between them can't be pushed clear.
- Press **Paint Deformer Weights** and select the Repel from the list to paint where it pushes.
- Re-Evaluate, Re-Evaluate Post-Processing, Update Keys, and Rename run on the Repel attributes selected in the channel box.
- Delete a Repel with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
