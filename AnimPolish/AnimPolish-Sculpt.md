
Sculpt fixes by hand on any frame. You sculpt a duplicate of the mesh with Maya's sculpting tools, and the changes get applied to the original as a blendShape target, driven by a keyable attribute. Sculpts are layered on top of the rig's deformation, so the rig keeps working underneath.

## Basic Use

1. Select a mesh and press **Sculpt**. The mesh is swapped for a sculptable duplicate, named like `body_GEO_1_Scu`, in the Sculpt Color. With Vis Toggle on, the original is hidden while you work.
2. Sculpt the duplicate with Maya's sculpting tools. The Sculpt Geometry Tool shortcut button at the top of the window has them in its right-click menu.
3. Press **Apply Standard** or **Apply Pose-To-Pose**. The duplicate is deleted, the original comes back, and the sculpt is in the channel box.

Multiple meshes can be sculpted at once. Each one gets its own duplicate.

**Abort Sculpt** deletes the selected sculpt meshes, or all of them if nothing is selected.

## Standard Sculpts

A standard sculpt is a single fix. It gets an attribute named like `Sculpt | Fr1001_1`, for the frame it was applied on. Prefix replaces 'Sculpt' in the names of new sculpts.

| Option | Description |
| --- | --- |
| Blend In | How many frames the sculpt blends in over, before the current frame. |
| Hold | How many frames it holds at full strength before blending out. |
| Blend Out | How many frames it blends out over, after the Hold. |

If Blend In and Blend Out are both 0, the sculpt stays on at all times, and can be keyed by hand. If only one of them is 0, the sculpt stays on that side. Key Curves sets the tangents of the keys.

## Pose-To-Pose Sculpts

A Pose-To-Pose (P2P) sculpt is a whole pose, named like `P2P Sculpt | Lv1 | Fr1001_1`. Each pose is keyed to 1 on its frame and 0 on the frames of the other poses, so the mesh blends from one pose to the next automatically. Add a pose on any frame and the keys around it are redone.

- **P2P Lv** sets which level a new pose goes on. The automatic keying only takes poses on the same level into account, so use separate levels to keep sets of poses from affecting each other. Each level gets a `P2P Envelope | Lv1` attribute to dial the whole level back.
- **Create P2P Zero** adds a pose with no deformation on the current frame, skipping the sculpt step. Use it to return to the rig's own shape between poses.
- **Create P2P Hold** adds a pose that holds the previous pose on this level until the current frame.
- **Delete All P2P** deletes every pose and the envelope of the current P2P Lv.

The From Zero menu and Sculpt From Zero (below) decide what you see when you start a P2P sculpt.

## Sculpt From Zero

**Sculpt From Zero** duplicates the mesh with your existing sculpts zeroed out, so you sculpt against the rig's own shape. The From Zero menu sets which ones: All Sculpts, Standard, P2P, or Current P2P Lv.

## Editing a Sculpt

1. Select the mesh, and select one sculpt in the channel box.
2. Press **Edit Sculpt**. Maya jumps to the sculpt's frame and duplicates the mesh with the sculpt fully on.
3. Make your changes, then press **Apply Edit**. The sculpt's attribute and keys stay the same.

## Space

| Space | Description |
| --- | --- |
| World | The sculpt stays fixed in the mesh's object space. If the arm swings away, the sculpt stays behind. |
| Local | The sculpt sticks to the surface and rotates with it, so it travels with the arm. Useful for sculpts held over a move. Works on rigs, referenced rigs, and caches. Maya 2025+. |

New sculpts use the Space menu. **Set To Local** and **Set To World** convert the sculpts selected in the channel box. Each one is converted on its own frame, so it still looks the same there. Local sculpts end in `| Local` in the channel box.

## Options

| Option | Description |
| --- | --- |
| Sculpt Color | The material the sculpt meshes get, so they're easy to spot. None keeps the mesh's own shader. Changing it recolors any sculpt meshes in progress. |
| From Zero | Which sculpts Sculpt From Zero zeroes out. |
| Vis Toggle | Hides the original mesh while its sculpt mesh is out, and shows it again on apply. |
| Hide Data | Keeps the sculpt blendShapes out of the channel box's inputs. |
| Prefix | Replaces 'Sculpt' in the names of new standard sculpts. |
| Space | World or Local, for new sculpts. |
| Key Curves | The tangents of the keys sculpts get: Linear, Spline, Ease In/Out, or Stepped. Starts on the Auto-Envelope Key Tangent from Settings. |

## Sculpt Utilities

| Button | Description |
| --- | --- |
| Mirror | Copies one side of the sculpts selected in the channel box onto the other, in the direction set in the menu, IE: +X to -X. Uses the rig's rest pose to match up the vertices, so it only works on symmetrical, rigged meshes, not caches. |
| Set To Local / Set To World | Converts the sculpts selected in the channel box. See Space. |
| Select Active Sculpts | Selects every sculpt mesh in progress. |
| Sort Channel Box | Sorts the sculpt attributes in the channel box. Only needed if undo after a delete left them out of order. |
| Move Sculpts To Top of Deformer Stack | If other deformers were added after the sculpts on the selected meshes, moves the sculpts back to the top of the stack. Existing sculpts stop being affected by those deformers. |
| Export | Saves the sculpts selected in the channel box to a .json file, with their keys. With none selected, saves every sculpt on the mesh. |
| Import | Loads sculpts from a file onto the selected meshes. The vertex count needs to match the mesh they were exported from. With **Import At Current Frame** on, the sculpts are offset so the first one lands on the current frame. |
| Update Sculpt Names From Current Frames | Renames sculpts whose keys were moved to another frame, so each name matches the frame it's keyed on now. P2P levels with a moved pose get re-keyed too. Works on the selected meshes, or on every mesh with sculpts if nothing is selected. |

**Update Sculpt Names On Key Shift** renames a sculpt as soon as its keys are moved, instead of waiting for the button. It's off by default, and needs Script Jobs on in Settings. With it off, sculpts also get renamed when a Sculpt tool needs their frames, like Apply Pose-To-Pose, so P2P levels always key the right frames.

## Blend Sculpt

While a sculpt mesh is out, Blend Sculpt blends it towards another shape with an attribute in the channel box, so you can see the fix at half strength, or mix in another sculpt, without committing to it.

1. Select the sculpt mesh and pick a Mode.
2. Press **Engage Blend**. A blend attribute is added to the sculpt mesh. You can keep sculpting while it's engaged.
3. Press **Commit Blend** to keep the blended result, or **Abort Blend** to cancel it. Anything sculpted in the meantime is kept either way.

| Mode | Blends towards |
| --- | --- |
| No Existing Sculpts | The mesh with your applied sculpts turned off, but the current sculpt kept. |
| No Current Sculpt | The mesh before you started this sculpt. |
| Previous/Next Sculpt | The sculpt before the current frame (below 0) or after it (above 0). |
| Other Sculpt | The sculpt picked in the Blend In Other Sculpt menu. |
| Multiply Sculpts | The sculpts on the current frame, multiplied up. |
| Multiply Current Sculpt | What you've sculpted, multiplied up. |
| Relax Current Sculpt | What you've sculpted, relaxed. |
| Mirror Current Sculpt | What you've sculpted, copied to the opposite side, in the direction set in Blend In Mirror. Rigs only. |
| Smeared | A smear from the current frame toward the frame picked in Blend In Smeared, using the same directionally aware math as [Smear](AnimPolish-Smear): the side facing away from the motion moves, and the side facing into it stays put. |
| Undeformed | The mesh with no deformers on it at all. |

**Blend In Smeared** sets which frame Smeared smears from. **Last Frame** is one frame back, **Last Sculpt** is the frame of the closest sculpt before the current one, and **Custom** uses the **Frame** field. The mesh's world space motion counts, so a character moving through the shot smears too.

Switching Mode while a blend is engaged asks whether to commit or abort it first.

## Deformer Stack

All the standard sculpts on a mesh share one blendShape, and each P2P level has its own. New deformers go on top of them. If that's happened since you last sculpted, Sculpt asks whether to move the sculpts back to the top of the stack (recommended), so the new sculpts land on the same blendShape and all of them see the other deformers underneath. If you say no, new standard sculpts go on a new blendShape, and a P2P level can't be added to until it's moved.

Moving them back merges any extra blendShapes into one. Painted weights come along, including a blendShape's own base map, so every sculpt looks the same after the merge.

## Extra Tips

- Edit Sculpt, Delete, Mirror, Set To Local, Set To World, and Export need the sculpt selected in the channel box. Select the mesh, then click the sculpt's attribute.
- To paint part of a sculpt out, press **Paint Deformer Weights** and pick the sculpt from the list. It paints the sculpt's own target weights.
- Moving a sculpt's keys to a different frame leaves its name on the old frame, until you press **Update Sculpt Names From Current Frames**, or turn on **Update Sculpt Names On Key Shift** to rename it right away.
- Delete sculpts with the **Delete Deformer/s** shortcut button at the top of the window, on their own, without other attributes picked in the channel box.
