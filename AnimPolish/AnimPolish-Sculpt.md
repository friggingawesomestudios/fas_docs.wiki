
Sculpt fixes by hand on any frame. You sculpt a duplicate of the mesh with Maya's sculpting tools, and the changes get applied to the original as a blendShape target, driven by a keyable attribute. Sculpts are layered on top of the rig's deformation, so the rig keeps working underneath.

## Basic Use

1. Select a mesh and press **Sculpt**. The mesh is swapped for a sculptable duplicate, named like `body_GEO_1_Scu`, in the Sculpt Color. With Vis Toggle on, the original is hidden while you work.
2. Sculpt the duplicate with Maya's sculpting tools. The Sculpt Geometry Tool common button at the top of the window has them in its right-click menu.
3. Set **Mode** to Standard or Pose-To-Pose, then press **Apply Standard** or **Apply Pose-To-Pose**. The duplicate is deleted, the original comes back, and the sculpt is in the channel box.

The Mode buttons only change which apply buttons and options show under them.

Multiple meshes can be sculpted at once. Each one gets its own duplicate.

**Abort Sculpt** deletes the selected sculpt meshes, or all of them if nothing is selected. **Select Sculpts** selects every sculpt mesh in progress.

## Standard Sculpts

A standard sculpt is a single fix. It gets an attribute named like `Sculpt | Fr1001_1`, for the frame it was applied on. Prefix replaces 'Sculpt' in the names of new sculpts.

| Option | Description |
| --- | --- |
| Blend In | How many frames the sculpt blends in over, before the current frame. |
| Hold | How many frames it holds at full strength before blending out. |
| Blend Out | How many frames it blends out over, after the Hold. |

If Blend In and Blend Out are both 0, the sculpt stays on at all times, and can be keyed by hand. If only one of them is 0, the sculpt stays on that side. Key Curves sets the tangents of the keys.

**Update Blend/Hold**, the button after Blend Out, re-keys the standard sculpts selected in the channel box with the current Blend In, Hold, Blend Out, and Key Curves, around the frame each one is fully on. If any of them already have keys, it asks before replacing them. With Blend In and Blend Out at 0, their keys are removed and they stay on at all times. P2P sculpts are skipped.

## Pose-To-Pose Sculpts

A Pose-To-Pose (P2P) sculpt is a whole pose, named like `P2P Sculpt | Lv1 | Fr1001_1`. Each pose is keyed to 1 on its frame and 0 on the frames of the other poses, so the mesh blends from one pose to the next automatically. Add a pose on any frame and the keys around it are redone.

- **P2P Level** determines which level a new pose is added to. The automatic keying only takes poses on the same level into account, so use separate levels to keep sets of poses from affecting each other. Each level gets a `P2P Envelope | Lv1` attribute to dial the whole level back.
- The eyedropper after P2P Level sets it from the P2P sculpt or P2P Envelope selected in the channel box. With nothing selected there, it uses the selected mesh's P2P level, if it only has one.
- **Create P2P Zero** adds a pose with no deformation on the current frame, skipping the sculpt step. Use it to return to the rig's own shape between poses.
- **Create P2P Hold** adds a pose that holds the previous pose on this level until the current frame.
- To delete a whole level, select its `P2P Envelope | Lv1` attribute in the channel box and press the **Delete AnimPolish Systems** common button. Every pose on the level goes with it.

The From Zero menu and Sculpt From Zero (below) decide what you see when you start a P2P sculpt.

## Sculpt From Zero

**Sculpt From Zero** duplicates the mesh with your existing sculpts zeroed out, so you sculpt against the rig's own shape. The From Zero menu determines which ones: All Sculpts, Standard, P2P, or Current P2P Lv.

## Editing a Sculpt

1. Select the mesh, and select one sculpt in the channel box.
2. Press **Edit Sculpt**. Maya jumps to the sculpt's frame and duplicates the mesh with the sculpt fully on.
3. Make your changes, then press **Apply Edit**. The sculpt's attribute and keys are preserved.

## Space

| Space | Description |
| --- | --- |
| World | The sculpt stays fixed in the mesh's object space. If the arm swings away, the sculpt stays behind. |
| Local | The sculpt follows along with the surface and rotates with it, so it travels with the arm, such as for a sculpt held over a move. Works on rigs, referenced rigs, and caches. Maya 2025+. |

New sculpts use the Space menu. **Set To Local** and **Set To World**, in the [Utilities menu](#utilities-menu), convert the sculpts selected in the channel box. Each one is converted on its own frame, so it still looks the same there. With Show Space In Attr on, sculpt names end in `| Local` or `| World` in the channel box.

## Options

| Option | Description |
| --- | --- |
| Sculpt Color | The material the sculpt meshes get, so they're easy to spot. 'None' leaves the mesh's own shader. Also recolors any sculpt meshes in progress. |
| From Zero | Which sculpts Sculpt From Zero zeroes out. |
| Show Space In Attr | If enabled, sculpt names end in their space, IE: `Sculpt \| Fr12_1 \| Local`. If disabled, the space is left out. Toggling it also renames the sculpts selected in the channel box, or every sculpt on the selected meshes if no channels are selected. On by default. |
| Vis Toggle | Hides the original mesh while its sculpt mesh is out, and shows it again on apply. |
| Hide Data | Hides the sculpt blendShapes from the channel box's inputs. |
| Space | World or Local, for new sculpts. Starts on Local in Maya 2025+. |
| Key Curves | The tangents of the keys sculpts get: Linear, Spline, Ease In/Out, or Stepped. Starts on the Auto-Envelope Key Tangent from Settings. |
| Update (after Key Curves) | Changes the keys of the sculpts selected in the channel box to the Key Curves type, standard and P2P alike. With none selected there, every keyed sculpt on the selected meshes changes. |

## Utilities Menu

Open it with the wrench icon on the Sculpt toolbar, or by right-clicking the toolbar. See [Basic Use](AnimPolish-Basic-Use) for the rest of the toolbar's icons.

| Item | Description |
| --- | --- |
| Mirror Selected Sculpts | Copies one side of the sculpts selected in the channel box onto the opposite side, in the direction picked from its submenu, IE: '+X to -X'. Only works on symmetrical, rigged meshes, not caches, since it matches vertices by the rig's rest pose. |
| Set To Local / Set To World | Converts the sculpts selected in the channel box. See Space. Set To Local needs Maya 2025+. |
| Sort Channel Box | Sorts the sculpt attributes in the channel box. Only needed if undo after a delete left them out of order. |
| Move Sculpts To Top of Deformer Stack | If other deformers were added after the sculpts on the selected meshes, moves the sculpts back to the top of the stack. Existing sculpts stop being affected by those deformers. |
| Jump To Frame | Goes to the frame the sculpt selected in the channel box was made on. If the mesh has only one sculpt, it doesn't need to be selected. |
| Update Sculpt Names From Current Frames | Renames sculpts whose keys were moved to another frame, so each name matches the frame it's keyed on now. P2P levels with a moved pose are re-keyed too. Runs on the selected meshes, or on all meshes with sculpts if nothing is selected. |
| Update Sculpt Names On Key Shift | A checkbox. If enabled, a sculpt is renamed as soon as its keys are moved, instead of waiting for the item above. Off by default, and needs Script Jobs on in Settings. |
| Export | Saves the sculpts selected in the channel box to a .json file, with their keys. With none selected, saves every sculpt on the mesh. |
| Import | Loads sculpts from a file onto the selected meshes. The vertex count needs to match the mesh they were exported from. |
| Import At Current Frame | Imports like Import, but offsets the sculpts so the first one lands on the current frame. |

## Blend Sculpt

While a sculpt mesh is out, Blend Sculpt blends it towards another shape with an attribute in the channel box, so you can see the fix at half strength, or mix in another sculpt, without committing to it.

1. Select the sculpt mesh and set the Mode.
2. Press **Engage Blend**. A blend attribute is added to the sculpt mesh. You can keep sculpting while it's engaged.
3. Press **Commit Blend** to keep the blended result, or **Abort Blend** to cancel it. Anything sculpted in the meantime is preserved either way.

| Mode | Blends towards |
| --- | --- |
| No Existing Sculpts | The mesh with your applied sculpts turned off, and the current sculpt preserved. |
| No Current Sculpt | The mesh before you started this sculpt. |
| Previous/Next Sculpt | The sculpt before the current frame (below 0) or after it (above 0). |
| Other Sculpt | The sculpt selected in the Blend In Other Sculpt menu. |
| Multiply Sculpts | The sculpts on the current frame, multiplied up. |
| Multiply Current Sculpt | What you've sculpted, multiplied up. |
| Relax Current Sculpt | What you've sculpted, relaxed. |
| Mirror Current Sculpt | What you've sculpted, copied to the opposite side, in the direction set in Blend In Mirror. Rigs only. |
| Smeared | A smear from the current frame toward the frame set in Blend In Smeared, with the same directionally aware smearing as [Smear](AnimPolish-Smear): Only the trailing side of the mesh smears. |
| Undeformed | The mesh with no deformers on it at all. |

**Blend In Smeared** determines which frame Smeared smears from. **Last Frame** is one frame back, **Last Sculpt** is the frame of the closest sculpt before the current one, and **Custom** uses the **Frame** field, which **From Time Slider** sets to the current frame. The mesh's world space motion counts, so a character moving through the shot smears too.

**Directional Shaping Smoothness** sets how gently Smeared fades from the trailing side to the leading side. 1 fades across the whole mesh, lower values cut sharper at the sides, and 0 is a hard cut.

## Silhouette Lattice

Shapes sculpts in progress, or any meshes or curves, with a lattice. In Camera space the lattice faces the camera, so you can push the silhouette around as the camera sees it.

1. Select sculpt meshes, other meshes or curves, or vertices on them, and press **Engage Lattice**. With nothing selected, it goes on every sculpt in progress.
2. Move the lattice's controls, or its points if Create Controls is off.
3. Press **Commit Lattice** to bake it in, or **Abort Lattice** to remove it. Applying a sculpt keeps what its lattice did, and removes the lattice with the sculpt mesh.

| Control | Description |
| --- | --- |
| Engage Lattice | Adds a lattice group named like `body_GEO_1_Scu_Lat1_Grp`. With vertices selected, it only covers those and fades out around them. Meshes with other deformers ask first, since their lattice can only be aborted later, not committed. |
| Commit Lattice | Bakes the lattices into the selected meshes or curves and removes them, or every Silhouette Lattice if nothing is selected. Meshes with other deformers, such as a rig, are skipped. Sculpts in progress can always be committed. |
| Update Lattice | Gives the selected lattices the current Density and Falloff while preserving their shape, or every Silhouette Lattice if nothing is selected. |
| Abort Lattice | Removes the selected lattices without keeping what they did, or every Silhouette Lattice if nothing is selected. |
| Space | How the lattice orients when it's engaged. **Camera** faces the camera, **World** orients to the world, and **Object** orients to the first selected object. |
| Camera | The camera the lattice faces in Camera space. 'Active Viewport' uses the camera in the viewport you last clicked in. |
| Density | How many divisions the lattice gets along its longest side, up to 15. The other sides get enough to keep the cells about square. The default is 6. |
| Padding % | How much room the lattice leaves around the meshes or curves, as a percent of their size. The default is 6. |
| Falloff | How far past its edges a lattice made from selected vertices fades out, as a fraction of the lattice's size. At 0, it stops at the edges. The default is 0.5. |
| Create Controls | Adds sphere controls that move the lattice points. In Camera space, each control moves a front point and the one behind it together. In World and Object, every point gets its own control. |

## Naming

| Control | Description |
| --- | --- |
| Prefix | Replaces 'Sculpt' in the names of new standard sculpts. **Rename** gives the standard sculpts selected in the channel box the Prefix, IE: `Sculpt \| Fr12_1` becomes `Smile \| Fr12_1`. Only the Nice name changes, and P2P sculpts are skipped. **Reset** puts the field back to 'Sculpt'. |

## Deformer Stack

All the standard sculpts on a mesh share one blendShape, and each P2P level has its own. New deformers are added on top of them. If that's happened since you last sculpted, Sculpt asks whether to move the sculpts back to the top of the stack (recommended), so the new sculpts are added to the same blendShape, with the other deformers underneath all of them. If you decline, new standard sculpts are added to a new blendShape, and a P2P level can't be added to until it's moved.

Moving them back merges any extra blendShapes into one. Painted weights are preserved, including a blendShape's base map, so every sculpt looks the same after the merge.

## Extra Tips

- Edit Sculpt, Update Blend/Hold, Delete AnimPolish Systems, Mirror Selected Sculpts, Set To Local, Set To World, and Export run on the sculpts selected in the channel box. Select the mesh, then click the sculpt's attribute.
- The eyedropper on the Sculpt toolbar, Load Settings From Selected Deformer, sets the Mode from the sculpt selected in the channel box, plus Blend In, Hold, and Blend Out for a standard sculpt, or P2P Level for a P2P sculpt.
- To paint part of a sculpt out, press **Paint Deformer Weights** and select the sculpt from the list. It paints the sculpt's own target weights.
- Moving a sculpt's keys to a different frame leaves its name on the old frame, until you press **Update Sculpt Names From Current Frames**, or turn on **Update Sculpt Names On Key Shift** to rename it right away.
- Delete sculpts with the **Delete AnimPolish Systems** common button at the top of the window, without other attributes selected in the channel box.
