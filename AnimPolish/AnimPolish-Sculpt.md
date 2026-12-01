
Sculpt fixes by hand on any frame. You sculpt a duplicate of the mesh with Maya's sculpting tools, and the changes get applied to the original as a blendShape target, driven by a keyable attribute. Sculpts are layered on top of the rig's deformation, so the rig keeps working underneath.

## Basic Use

1. Select a mesh and press **Sculpt**. The mesh is swapped for a sculptable duplicate, named like `body_GEO_1_Scu`, in the Sculpt Color. With Vis Toggle on, the original is hidden while you work.
2. Sculpt the duplicate with Maya's sculpting tools. The Sculpt Geometry Tool common button at the top of the window has them in its right-click menu.
3. Set **Mode** to Standard or Pose-To-Pose, then press **Apply Standard** or **Apply Pose-To-Pose**. The duplicate is deleted, the original comes back, and the sculpt is in the channel box.

The Mode buttons only change which apply buttons and options show under them.

Multiple meshes can be sculpted at once. Each one gets its own duplicate. Sculpts applied together on the same frame get the same attribute name on every mesh, so they can be changed together in the channel box.

**Abort Sculpt** deletes the selected sculpt meshes, and **Select Sculpts** selects every sculpt mesh in progress. With nothing selected, Abort Sculpt, Apply Standard, Apply Pose-To-Pose, and Apply Edit run on every sculpt in progress, after a confirm if there's more than one.

## Standard Sculpts

A standard sculpt is a single fix. It gets an attribute named like `Sculpt | Fr 1001 1`, for the frame it was applied on and its number on that frame. Prefix replaces 'Sculpt' in the names of new sculpts.

| Option | Description |
| --- | --- |
| Blend In | How many frames the sculpt blends in over, before the current frame. |
| Hold | How many frames it holds at full strength before blending out. |
| Blend Out | How many frames it blends out over, after the Hold. |

If Blend In and Blend Out are both 0, the sculpt stays on at all times, and can be keyed by hand. If only one of them is 0, the sculpt stays on that side. Key Curves sets the tangents of the keys.

The update icon at the end of the Blend In / Hold / Blend Out row re-keys the standard sculpts selected in the channel box with the current Blend In, Hold, Blend Out, and Key Curves, around the frame each one is fully on. If any of them already have keys, it asks before replacing them. With Blend In and Blend Out at 0, their keys are removed and they stay on at all times. P2P sculpts are skipped.

### Blend Shape

Standard sculpts go in a sculpt blendShape on the mesh, named like `body_GEO_sculpt_Bs`. A mesh can have more than one, IE: `body_GEO_sculpt_1_Bs`, such as one under a later deformer and one on top of it. The Blend Shape row, under Blend In / Hold / Blend Out, determines which one Apply Standard uses.

| Control | Description |
| --- | --- |
| Automatic Blend Shape Assignment | New standard sculpts go in the top sculpt blendShape on each mesh, or a new one if the mesh has none. The Blend Shape row is grayed out, and its menu reads 'Auto'. Turn it off to choose a blendShape in the menu. On by default. |
| Blend Shape | 'Create New', then the standard sculpt blendShapes on the selected mesh, with the top of the deformer stack first. It starts on the one last used on the mesh, or the top one. 'Create New' starts a new blendShape on top of the deformer stack. |
| Refresh | Refreshes the Blend Shape menu from the selection. Only needed with Script Jobs off in Settings. |
| New Sculpt Deformer | Starts a new standard sculpt blendShape on top of the deformer stack of each selected mesh, and selects it in the Blend Shape menu. New standard sculpts go in it from then on. |
| Rename | Renames the blendShape selected in the Blend Shape menu. Referenced blendShapes can't be renamed. |

The menu follows the selection, and a selected sculpt mesh lists the blendShapes of the mesh it came from. When there isn't one mesh to list, it's grayed out, and each mesh uses its usual blendShape:

- `Auto (All)`: Nothing is selected.
- `Auto (2+ Selected)`: More than one of the selected meshes has standard sculpts.
- `Invalid Target Selected`: The selection has no meshes or curves.

## Pose-To-Pose Sculpts

A Pose-To-Pose (P2P) sculpt is a whole pose, named like `P2P Sculpt | Lv1 | Fr 1001 1`. Each pose is keyed to 1 on its frame and 0 on the frames of the other poses, so the mesh blends from one pose to the next automatically. Add a pose on any frame and the keys around it are redone.

- **Level** determines which level a new pose is added to. The automatic keying only takes poses on the same level into account, so use separate levels to keep sets of poses from affecting each other. Each level gets a `P2P Envelope | Lv1` attribute to dial the whole level back.
- **Name** names a new level, IE: `Jaw` makes `P2P Sculpt | Lv1 Jaw | Fr 1001 1` and `P2P Envelope | Lv1 Jaw`. Letters and numbers only. Left empty, it reads `Auto (Lv1)`, and the level has no name. Applying to a level that already exists preserves the name it has.
- **Reset**, after Name, sets it back to Auto. **Rename** gives the level on the selected meshes the Name, or takes its name off with Name on Auto. A level with a referenced blendShape can't be renamed.
- The eyedropper at the end of the row sets Level and Name from the P2P sculpt or P2P Envelope selected in the channel box. With nothing selected there, it uses the selected mesh's P2P level, if it only has one.
- Changing Level fills Name from that level on the selected mesh. With Script Jobs on in Settings, Level and Name follow the top P2P level of the selected mesh.
- **Create P2P Zero** adds a pose with no deformation on the current frame, skipping the sculpt step. Use it to return to the rig's own shape between poses.
- **Create P2P Hold** adds a pose that holds the previous pose on this level until the current frame.
- To delete a whole level, select its `P2P Envelope | Lv1` attribute in the channel box and press the **Delete AnimPolish Systems** common button. Every pose on the level goes with it.

If the selected meshes already have the level under different names, nothing is applied, and a P2P Conflict dialog says to apply one mesh at a time.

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
| Local | The sculpt follows along with the surface and rotates with it, so it travels with the arm, such as for a sculpt held over a move. Works on rigs, referenced rigs, and caches. Nurbs Curves always use World. Maya 2025+. |

New sculpts use the Space menu. **Set To Local** and **Set To World**, in the [Utilities menu](#utilities-menu), convert the sculpts selected in the channel box. With no channels selected, they convert every sculpt on the selected meshes that isn't in that space yet, after a prompt. Each one is converted on its own frame, so it still looks the same there. With Show Space In Attr on, sculpt names end in `| Local` or `| World` in the channel box.

A Local sculpt can pop on vertices where faces fold back over each other, such as on hair cards. A warning counts them when the sculpt is applied, and World is safer there.

## Options

| Option | Description |
| --- | --- |
| Sculpt Color | The material the sculpt meshes get, so they're easy to spot. 'None' leaves the mesh's own shader. Also recolors any sculpt meshes in progress. |
| From Zero | Which sculpts Sculpt From Zero zeroes out. |
| Show Space In Attr | If enabled, sculpt names end in their space, IE: `Sculpt \| Fr 12 1 \| Local`. If disabled, the space is left out. Toggling it also renames the sculpts selected in the channel box, or every sculpt on the selected meshes if no channels are selected. On by default. |
| Vis Toggle | Hides the original mesh while its sculpt mesh is out, and shows it again on apply. |
| Hide Data | Hides the sculpt blendShapes from the channel box's inputs. |
| Space | World or Local, for new sculpts. Starts on Local in Maya 2025+. |
| Key Curves | The tangents of the keys sculpts get: Linear, Spline, Ease In/Out, or Stepped. Starts on the Auto-Envelope Key Tangent from Settings. |
| Update (after Key Curves) | Changes the keys of the sculpts selected in the channel box to the Key Curves type, standard and P2P alike. With none selected there, every keyed sculpt on the selected meshes changes. |

## Utilities Menu

Open it with the wrench icon on the Sculpt toolbar, or by right-clicking the toolbar. See [Basic Use](AnimPolish-Basic-Use#toolbars) for the rest of the toolbar's icons.

| Item | Description |
| --- | --- |
| Mirror Selected Sculpts | Copies one side of the sculpts selected in the channel box onto the opposite side, in the direction selected in its submenu, IE: '+X to -X'. Only works on symmetrical, rigged meshes, not caches, since it matches vertices by the rig's rest pose. |
| Set To Local / Set To World | Converts the sculpts selected in the channel box, or every sculpt on the selected meshes if no channels are selected, after a prompt. A selected P2P Envelope converts its whole level. See Space. Set To Local needs Maya 2025+. |
| Sort Channel Box | Sorts the sculpt attributes in the channel box. Only needed if undo after a delete left them out of order. |
| Move Sculpts To Top of Deformer Stack | If other deformers were added after the sculpts on the selected meshes, moves the sculpt blendShapes back to the top of the stack, in the same order. Existing sculpts stop being affected by those deformers. |
| Jump To Frame | Goes to the frame the sculpt selected in the channel box was made on. If the mesh has only one sculpt, it doesn't need to be selected. |
| Update Sculpt Names From Current Frames | Renames sculpts whose keys were moved to another frame, so each name matches the frame it's keyed on now. P2P levels with a moved pose are re-keyed too. Runs on the selected meshes, or on all meshes with sculpts if nothing is selected. |
| Update Sculpt Names On Key Shift | A checkbox. If enabled, a sculpt is renamed as soon as its keys are moved, instead of waiting for the item above. Off by default, and needs Script Jobs on in Settings. |
| Export | Saves the sculpts selected in the channel box to a .json file, with their keys. With none selected, saves every sculpt on the mesh. |
| Import | Loads sculpts from a file onto the selected meshes. The vertex count needs to match the mesh they were exported from. |
| Import At Current Frame | Imports like Import, but offsets the sculpts so the first one lands on the current frame. |

## Blend Sculpt

While a sculpt mesh is out, Blend Sculpt blends it towards another shape with the **Blend** slider, so you can see the fix at half strength, or mix in another sculpt, without committing to it.

1. Select the sculpt mesh and set **Blend To**.
2. Press **Engage Blend**. You can keep sculpting while it's engaged. With a plain mesh selected instead, it offers to start a Sculpt or Sculpt From Zero first.
3. Drag the **Blend** slider, or type a value in its field.
4. Press **Commit Blend** to keep the blended result, or **Abort Blend** to cancel it. Anything sculpted in the meantime is preserved either way.

The slider sets the blends on the selected sculpt meshes, or every blend in the scene with nothing selected. It goes from 0 to 1, or from -1 to 1 for Previous/Next Sculpt, and a typed value can go past that, from -100 to 100. A locked `blend_sculpt` attribute on the sculpt mesh shows the value in the channel box, but only the slider sets it. With nothing selected, Commit Blend and Abort Blend run on every blend in the scene.

| Blend To | Blends towards |
| --- | --- |
| Erase All Sculpts | The mesh with your applied sculpts turned off, and the in-progress sculpt preserved. |
| Erase In-Progress Sculpt | The mesh before you started this sculpt. |
| Previous/Next Sculpt | The sculpt before the current frame (below 0) or after it (above 0). |
| Custom Sculpt | The sculpt selected in the Blend In Custom Sculpt menu. |
| Multiply Active Sculpts | The sculpts on the current frame, multiplied up. |
| Multiply In-Progress Sculpt | What you've sculpted, multiplied up. |
| Relax In-Progress Sculpt | What you've sculpted, relaxed. |
| Mirror In-Progress Sculpt | What you've sculpted, copied to the opposite side, in the direction set in Blend In Mirror. Rigs only. |
| Smeared | A smear from the current frame toward the frame set in Blend In Smeared, with the same directionally aware smearing as [Smear](AnimPolish-Smear): Only the trailing side of the mesh smears. |
| Undeformed | The mesh with no deformers on it at all. |

**Blend Style** determines how Previous/Next Sculpt and Custom Sculpt blend their sculpt in. It's grayed out for the other Blend To choices.

Blend To, Blend Style, and the slider follow the blends on the selected sculpt meshes, and gray out when those blends differ. Changing Blend To or Blend Style with blends on the selected meshes asks to **Update Blend**, which remakes them with the new choice and preserves their painted weights and value. **Refresh Selection** matches the controls to the selection by hand, and is only needed with Script Jobs off in Settings.

| Blend Style | Description |
| --- | --- |
| Replace | Swaps the sculpts on the current frame, and what you've sculpted, for that sculpt. The default. |
| Add | Adds the part of that sculpt that isn't on yet. |
| Subtract | Takes that sculpt off. |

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
| Update Lattice | Gives the selected lattices the current Space, Density, Padding %, Falloff, and Create Controls while preserving their shape, or every Silhouette Lattice if nothing is selected. Lowering Density or changing Space keeps the shape close, but not exact. Undo after an Update puts the lattice back as it was. |
| Abort Lattice | Removes the selected lattices without keeping what they did, or every Silhouette Lattice if nothing is selected. |
| Space | How the lattice orients when it's engaged. **Camera** faces the camera, **World** orients to the world, and **Object** orients to the first selected object. |
| Camera | On the same row as Space. The camera the lattice faces in Camera space. 'Active Viewport' uses the camera in the viewport you last clicked in. Grayed out in World and Object. |
| Density | How many divisions the lattice gets along its longest side, from 2 to 15. The other sides get enough to keep the cells about square. The default is 4. |
| Padding % | How much room the lattice leaves around the meshes or curves, as a percent of their size. The default is 6. |
| Falloff | How far past its edges a lattice made from selected vertices fades out, as a fraction of the lattice's size, from 0.01 up. The default is 0.5. |
| Create Controls | Adds sphere controls that move the lattice points. In Camera space, each control moves a front point and the one behind it together. In World and Object, every point gets its own control. |

The lattice and ffd nodes are hidden from the channel box.

## Naming

| Control | Description |
| --- | --- |
| Prefix | Replaces 'Sculpt' in the names of new standard sculpts. **Rename** gives the standard sculpts selected in the channel box the Prefix, IE: `Sculpt \| Fr 12 1` becomes `Smile \| Fr 12 1`. Only the Nice name changes, and P2P sculpts are skipped. **Reset** puts the field back to 'Sculpt'. |

P2P levels are named with the Name field next to Level. See [Pose-To-Pose Sculpts](#pose-to-pose-sculpts).

## Deformer Stack

Standard sculpts go in a sculpt blendShape, and each P2P level has its own, named like `body_GEO_p2pLv1_Bs`, or `body_GEO_p2pLv1_Jaw_Bs` with a Name. New deformers are added on top of them. Sculpt and Edit Sculpt always duplicate the mesh with everything on, so you sculpt against the final shape.

### Higher Deformation Warning

Apply Standard, Apply Pose-To-Pose, and Apply Edit ask what to do when the sculpt's blendShape has deformation above it that changes how the sculpt comes out: another deformer, or a sculpt blendShape with Local sculpts in it. World sculpts above it just add on, so they don't ask.

| Choice | Description |
| --- | --- |
| Extract Higher Deformation | Applies the sculpt to the existing blendShape, with the deformation above it worked back out, so the mesh ends up like the sculpt mesh. Results can vary. If they aren't acceptable, move the sculpt blendShape to the top of the stack instead. The default for edits. |
| Start New Deformer | Standard sculpts only. The sculpt goes in a new sculpt blendShape at the top of the stack, with its own weight maps. The default for new standard sculpts. |
| Start New P2P Level | P2P sculpts only. The pose goes on the next unused level, in a new blendShape at the top of the stack, and the Level field changes to it. A P2P level is never split across blendShapes. The default for new P2P sculpts. |
| Move Deformer To Top Of Stack | Moves the sculpt blendShape to the top of the stack, then applies. For a P2P sculpt it reads **Move P2P Lv1 To Top Of Stack**. Local sculpts follow the deformation under them, so the ones it moves past can shift. |
| Cancel | Leaves the sculpt mesh as it is. |

Edits get Extract Higher Deformation, the Move choice, and Cancel. Create P2P Hold never asks, since it copies the level's own poses. Mirror Selected Sculpts and Import ask to **Move To Top** before adding to a P2P level that's under other deformers.

**Move Sculpts To Top of Deformer Stack**, in the Utilities menu, moves a mesh's sculpt blendShapes back to the top at any time. To move just one, use the [Deformer Overview](AnimPolish-Deformer-Overview).

## Extra Tips

- Edit Sculpt, the Blend In / Hold / Blend Out update icon, Delete AnimPolish Systems, Mirror Selected Sculpts, and Export run on the sculpts selected in the channel box. Select the mesh, then click the sculpt's attribute.
- The eyedropper on the Sculpt toolbar, Load Settings From Selected Deformer, sets the Mode, Space, and Key Curves from the sculpt selected in the channel box, plus Blend In, Hold, and Blend Out for a standard sculpt, or Level and Name for a P2P sculpt. The Blend Sculpt and Silhouette Lattice sub-toolbars have their own eyedroppers, which load from the blend on a selected sculpt mesh, or from a selected lattice or the mesh it's on.
- To paint part of a sculpt out, press **Paint Deformer Weights** and select the sculpt from the list. It paints the sculpt's own target weights.
- Moving a sculpt's keys to a different frame leaves its name on the old frame, until you press **Update Sculpt Names From Current Frames**, or turn on **Update Sculpt Names On Key Shift** to rename it right away.
- Delete sculpts with the **Delete AnimPolish Systems** common button at the top of the window, without other attributes selected in the channel box. With several meshes selected, the sculpts are deleted from every mesh that has them, after a confirm.
