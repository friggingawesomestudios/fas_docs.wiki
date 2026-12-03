<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Modes](#modes)
- [Sculpt Buttons](#sculpt-buttons)
  - [Editing a Sculpt](#editing-a-sculpt)
- [Parameters](#parameters)
- [Space](#space)
- [Standard Sculpts](#standard-sculpts)
  - [Blend Shape](#blend-shape)
- [Pose-To-Pose Sculpts](#pose-to-pose-sculpts)
- [Utilities Menu](#utilities-menu)
- [Blend Sculpt](#blend-sculpt)
  - [Smeared](#smeared)
- [Silhouette Lattice](#silhouette-lattice)
- [Deformer Stack](#deformer-stack)
  - [Higher Deformation Warning](#higher-deformation-warning)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Animate custom sculpts on meshes and Nurbs Curves. The mesh gets duplicated, you sculpt it using any tools you like, and then apply it as either a Standard or Pose-To-Pose sculpt. All sculpts are stored under blendShape nodes, driven by keyable attributes on the mesh, and sit on top of pre-existing deformers, so the rig keeps working underneath.

## Basic Use

1. Select a mesh and press **Sculpt**. The mesh is swapped for a sculptable duplicate, named like `body_GEO_1_Scu`, in the Sculpt Color. If Vis Toggle is on, the original is hidden while you sculpt.
2. Sculpt the duplicate with any tools you like. The Common Button **Sculpt Geometry Tool** has Maya's sculpting tools in its right-click menu.
3. Set the mode to **Standard** or **Pose-To-Pose**, then press **Apply Standard** or **Apply Pose-To-Pose**. The duplicate is deleted, the original comes back, and the sculpt is in the channel box.
4. Key Standard sculpts as you like, but don't manually key Pose-To-Pose sculpts, since those are automatically keyed between themselves.

Multiple meshes can be sculpted at once, each with its own duplicate. Sculpts applied together on the same frame get the same attribute name on every mesh, so they can be changed together in the channel box.

## Modes

| Mode | Description |
| --- | --- |
| Standard | A single fix, keyed on and off around the current frame by Blend In, Hold, and Blend Out. Leave those parameters at 0 if you'd prefer to key manually. See [Standard Sculpts](#standard-sculpts). |
| Pose-To-Pose (P2P) | Each P2P sculpt gets automatically keyed in and out of other P2P sculpts on its same P2P level. Raise the Level to start a new set of auto-keyed sculpts on a mesh that already has some. See [Pose-To-Pose Sculpts](#pose-to-pose-sculpts). |

The mode buttons only change which apply buttons and parameters show under them.

## Sculpt Buttons

| Button | Description |
| --- | --- |
| Sculpt | Duplicates the selected meshes for sculpting. If Vis Toggle is on, the originals get hidden while you sculpt. |
| Sculpt From Zero | Duplicates the selected meshes for sculpting, with your existing sculpts zeroed out, so you sculpt against the rig's own shape. The From Zero menu determines which sculpts get zeroed. |
| Edit Sculpt | Edits the one sculpt selected in the channel box. Jumps to its frame and duplicates the mesh with the sculpt fully on, so you can adjust it, then press Apply Edit. |
| Apply Edit | Applies your changes back to the sculpt being edited. Its attribute and keys are preserved. Runs on the selected in-progress edit meshes, or all of them if nothing is selected. |
| Abort Sculpt | Deletes the selected in-progress sculpt meshes, or all of them if nothing is selected, and shows the originals again. |
| Select Sculpts | Selects all in-progress sculpt meshes. |

With nothing selected, Apply Standard, Apply Pose-To-Pose, Apply Edit, and Abort Sculpt run on every in-progress sculpt, after a confirm if there are multiple. Sculpt and Edit Sculpt always duplicate the mesh with all its deformation on, so you sculpt against the final shape.

### Editing a Sculpt

1. Select the mesh, and select one sculpt in the channel box.
2. Press **Edit Sculpt**. Maya jumps to the sculpt's frame and duplicates the mesh with the sculpt fully on.
3. Make your changes, then press **Apply Edit**.

## Parameters

| Control | Description |
| --- | --- |
| Sculpt Color | Color of the sculpt meshes, so they're easy to spot. ‘None’ keeps the mesh's original shader. Also recolors any in-progress sculpt meshes. |
| From Zero | Which sculpts get zeroed out when using Sculpt From Zero: ‘All Sculpts’, ‘Standard’, ‘P2P’, or ‘Current P2P Lv’, which is the level in the Level field. |
| Space | World or Local, for new sculpts. Starts on Local in Maya 2025+, and is World only in older versions. See [Space](#space). |
| Key Curves | The tangent type of auto-applied keyframes: Linear, Spline, Ease In/Out, or Stepped. Starts on the Auto-Envelope Key Tangent in Settings. |
| Update Key Curves | Changes the key tangents of the sculpts selected in the channel box to the Key Curves type, for both Standard and P2P. With none selected in the channel box, every keyed sculpt on the selected meshes changes. |
| Show Space In Attr | Includes the sculpt's space, Local or World, on the end of its channel box name, like ‘Sculpt \| Fr 12 1 \| Local’. Toggling it also renames the sculpts selected in the channel box, or every sculpt on the selected meshes if no channels are selected. |
| Vis Toggle | Automatically toggles visibility between the original meshes and their sculpt meshes when entering Sculpt mode, and back when the sculpt is applied or aborted. |
| Hide Data | Hides the data nodes of new sculpt deformers in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |

## Space

| Space | Description |
| --- | --- |
| World | The sculpt doesn't rotate with surface deformation, though it does rotate if the mesh's transform is rotated. |
| Local (2025+) | The sculpt rotates with surface deformation, such as for a sculpt held over a move. Densely packed or overlapping components can be unstable. Nurbs Curves always use World. |

To convert existing sculpts, select them in the channel box and use **Set To Local** or **Set To World** in the [Utilities menu](#utilities-menu). With no channels selected, they convert every sculpt on the selected meshes that isn't in that space yet, after a confirm. A selected P2P Envelope converts its whole level. Each sculpt is converted on its own frame, so it still looks the same there.

- A Local sculpt can pop on vertices where faces fold back over each other, such as on hair cards. A warning counts them when the sculpt is applied, and World is safer there.
- Vertices on collapsed faces can't be Local, so a sculpt with any is made World instead.

## Standard Sculpts

A Standard sculpt is a single fix. It gets an attribute named like `fr1001_1_Scu`, shown in the channel box as ‘Sculpt | Fr 1001 1’, for the frame it was applied on and its number on that frame.

| Control | Description |
| --- | --- |
| Apply Standard | Applies the selected sculpt mesh, or all in-progress sculpt meshes if nothing is selected, as a Standard sculpt with a keyable attribute on the mesh. If Blend In or Blend Out are above 0, it gets keyed on and off around the current frame. |
| Blend In | How many frames the sculpt blends in over, before the current frame. If 0, no keys are set on that side, so the sculpt stays on. |
| Hold | How many frames the sculpt holds at full strength before blending out. |
| Blend Out | How many frames the sculpt blends out over, after the Hold. If 0, no keys are set on that side, so the sculpt stays on. |
| Update Blend/Hold | Re-keys the Standard sculpts selected in the channel box with the current Blend In, Hold, Blend Out, and Key Curves, around the frame each one is fully on. Their old keys are replaced, and with Blend In and Blend Out at 0, their keys are removed. P2P sculpts are skipped. |
| Prefix | If filled, replaces ‘Sculpt’ in the ‘Nice’ attribute names of new Standard sculpts. Channel box names need to be set to ‘Nice’ to see this. |
| Reset Prefix | Sets the Prefix field back to ‘Sculpt’. |
| Rename Sculpts | Renames the Standard sculpts selected in the channel box to use the Prefix, so ‘Sculpt \| Fr 12 1’ becomes ‘Smile \| Fr 12 1’. Only the Nice name changes, and P2P sculpts are skipped. |

If Blend In and Blend Out are both 0, the sculpt stays on at all times, and can be keyed by hand.

### Blend Shape

Standard sculpts go in a sculpt blendShape on the mesh, named like `body_GEO_sculpt_Bs`. A mesh can have multiple, like `body_GEO_sculpt_1_Bs`, such as one under a later deformer and one on top of it. The Blend Shape row determines which one Apply Standard uses.

| Control | Description |
| --- | --- |
| Blend Shape | Which Standard blendShape Apply Standard puts sculpts in, for the selected mesh. Lists ‘Create New’, then the mesh's Standard sculpt blendShapes, top of the deformer stack first, and starts on the one last used on the mesh. ‘Create New’ starts a new one on top of the deformer stack. |
| New Deformer | Creates a new Standard blendShape on top of the selected meshes' deformer stacks, and selects it in the Blend Shape menu. New Standard sculpts go into it from then on. |
| Refresh Deformer | Refreshes the Blend Shape menu from the selection. Only needed if Script Jobs are off in Settings. |
| Rename Deformer | Renames the blendShape selected in the menu. Referenced blendShapes can't be renamed. |
| Automatic Blend Shape Assignment | Puts new Standard sculpts in the top Standard blendShape on each mesh, or starts one if there's none. The Blend Shape row is grayed out, and its menu reads ‘Auto’. Turn it off to choose one manually. |

With Automatic Blend Shape Assignment off, the menu follows the selection, and a selected sculpt mesh lists the blendShapes of the mesh it came from. When there isn't one mesh to list, it's grayed out, and each mesh uses its top Standard blendShape:

- ‘Auto (All)’: Nothing is selected.
- ‘Auto (2+ Selected)’: Multiple selected meshes have Standard sculpts.
- ‘Invalid Target Selected’: The selection has no meshes or curves.

## Pose-To-Pose Sculpts

A Pose-To-Pose (P2P) sculpt is a whole pose, shown in the channel box like ‘P2P Sculpt | Lv1 | Fr 1001 1’. Each pose is keyed to 1 on its frame and 0 on the frames of the other poses on its level, so the mesh blends from one pose to the next automatically. Add a pose on any frame and the keys around it are redone.

| Control | Description |
| --- | --- |
| Apply Pose-To-Pose | Applies the selected sculpt mesh as a P2P sculpt, or all in-progress sculpt meshes if nothing is selected, automatically keying in and out of the existing P2P sculpts on the same P2P level. |
| Create P2P Zero | Creates a P2P sculpt with no deformation on the current frame, skipping the sculpt step. Use it to return to the rig's own shape between poses. The level needs at least one P2P sculpt already. |
| Create P2P Hold | Creates a P2P sculpt that holds the pose of the previous P2P sculpt on this level until the current frame, skipping the sculpt step. |
| Level | When creating P2P sculpts, the automatic keying only takes P2P sculpts of the same level into account. Use separate levels to keep sets of poses from affecting each other. |
| Name | A custom name for a new P2P level, so ‘Jaw’ makes ‘P2P Sculpt \| Lv1 Jaw \| Fr 1001 1’. The name goes in its attributes, nice names, and blendShapes. Left empty, it reads ‘Auto (Lv1)’ and uses the level number alone. |
| Reset Name | Sets Name back to Auto. |
| Rename Level | Renames the P2P level on the selected meshes to what's in the Name field, or takes its name off with Name on Auto. A level with a referenced blendShape can't be renamed. |
| Level Eyedropper | Sets Level and Name from the P2P sculpt or P2P Envelope selected in the channel box. With nothing selected there, it uses the selected mesh's P2P level, if it only has one. |

- Each level gets a ‘P2P Envelope | Lv1’ attribute to dial the whole level back, and its own blendShape, named like `body_GEO_p2pLv1_Bs`, or `body_GEO_p2pLv1_Jaw_Bs` with a Name.
- Names are letters and numbers only. Applying to a level that already exists preserves the name it has, so use Rename Level to change it.
- Changing Level fills Name from that level on the selected mesh. With Script Jobs on in Settings, Level and Name follow the top P2P level of the selected mesh.
- If the selected meshes already have the level under different names, nothing is applied, and a P2P Conflict dialog says to apply one mesh at a time.
- To delete a whole level, select its ‘P2P Envelope | Lv1’ attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Every pose on the level is deleted with it.

## Utilities Menu

Open it with the wrench icon on the Sculpt toolbar, or by right-clicking the toolbar. See [Basic Use](AnimPolish-Basic-Use#toolbars) for the rest of the toolbar's icons.

| Item | Description |
| --- | --- |
| Mirror Selected Sculpts | Copies one side of the sculpts selected in the channel box onto the opposite side, in the direction selected in its submenu, like ‘+X to -X’. Only works on symmetrical, rigged meshes, since it matches vertices by the rig's rest shape. |
| Set To Local | Converts the sculpts selected in the channel box to Local (2025+), so they rotate with surface deformation. With no channels selected, it does every sculpt on the selected meshes, after a confirm. Each sculpt still looks the same on the frame it was created. |
| Set To World | Converts the sculpts selected in the channel box to World, so they don't rotate with surface deformation. With no channels selected, it does every sculpt on the selected meshes, after a confirm. Each sculpt still looks the same on the frame it was created. |
| Sort Channel Box | Sorts the sculpt attributes in the channel box. Only needed if you used undo after one of the delete buttons, which can leave them out of order. |
| Move Sculpts To Top of Deformer Stack | If other deformers were added after the sculpts on the selected meshes, moves the sculpt blendShapes back to the top of the stack, in the same order. Local sculpts may look different afterwards, since they follow the deformation under them. Referenced deformers can't be moved. |
| Jump To Frame | Goes to the frame the sculpt selected in the channel box was made on. If the mesh has only one sculpt, it doesn't need to be selected. |
| Update Sculpt Names From Current Frames | Renames sculpts whose keys were moved to another frame, so each name matches the frame it's keyed on now. P2P levels with a moved pose are re-keyed too. Works on the selected meshes, or on every mesh with sculpts if nothing is selected. |
| Update Sculpt Names On Key Shift | Renames a sculpt as soon as its keys are moved to another frame, so its name keeps matching its frame. Needs Script Jobs on in Settings. May cause instabilities. |
| Export | Saves the sculpts selected in the channel box to a .json file, with their keys. If none are selected, saves all sculpts on the mesh. Select one mesh or curve. |
| Import | Loads sculpts from a file onto the selected meshes. The vertex count needs to match the mesh they were exported from. Local sculpts are skipped on curves and in Maya 2024 and older. |
| Import At Current Frame | Imports sculpts, but ignores the frames they were created on, and instead starts from the current frame. |

## Blend Sculpt

While sculpting, Blend Sculpt blends the sculpt mesh towards another shape, using the **Blend** slider. Use it to see a fix at half strength, or to blend in another pose, such as the previous or next sculpt on the time slider, a relaxed shape, or a smeared shape.

1. Select the sculpt mesh and set **Blend To**.
2. Press **Engage Blend**. You can keep sculpting while it's engaged.
3. Drag the **Blend** slider, or type a value in its field.
4. Press **Commit Blend** to keep the blended result, or **Abort Blend** to cancel it. Anything sculpted in the meantime is preserved either way.

| Control | Description |
| --- | --- |
| Blend To | What pose Engage Blend blends the selected sculpt meshes towards, taking the painted weight map into account. See the table below. |
| Blend Style | How Previous/Next Sculpt and Custom Sculpt blend their deformation in. Grayed out for the other Blend To choices. |
| Blend | Blends in the engaged blend on the selected sculpt meshes, live. With nothing selected, it sets every engaged sculpt blend in the scene. Goes from 0 to 1, or from -1 to 1 for Previous/Next Sculpt. Type a value in the field to go past that, up to 100. |
| Engage Blend | Starts a blend on the selected sculpt meshes, set with the Blend slider. A locked `blend_sculpt` attribute in the channel box shows its value, but only the slider sets it. With a plain mesh selected, it offers to start a Sculpt or Sculpt From Zero first. |
| Commit Blend | Commits the current blend. With nothing selected, it commits every blend in the scene. |
| Abort Blend | Cancels the blend on the selected sculpt meshes. With nothing selected, it aborts every blend in the scene. |
| Refresh Selection | Sets Blend To, Blend Style, and the Blend slider to match the blends on the selected sculpt meshes. Only needed with Script Jobs turned off in Settings. |

You can paint parts of the blend out with the Common Button **Paint Deformer Weights**.

Blend To, Blend Style, and the slider follow the blends on the selected sculpt meshes, and gray out when those blends differ. Changing Blend To or Blend Style with blends on the selected meshes offers to **Update Blend**, which remakes them with the new choice and preserves their painted weights and value.

| Blend To | Blends towards |
| --- | --- |
| Erase All Sculpts | The mesh with your applied sculpts turned off, and the in-progress sculpt preserved. |
| Erase In-Progress Sculpt | The mesh before you started this sculpt. |
| Previous/Next Sculpt | The previous (-1) and next (1) sculpt on the time slider. |
| Custom Sculpt | The sculpt selected in the **Blend In Custom Sculpt** menu, which shows in this mode. |
| Multiply Active Sculpts | The sculpts on the current frame, multiplied. |
| Multiply In-Progress Sculpt | Your in-progress sculpt, multiplied. |
| Relax In-Progress Sculpt | Your in-progress sculpt, relaxed. |
| Mirror In-Progress Sculpt | Your in-progress sculpt, copied to the opposite side, in the direction set in **Blend In Mirror**. Symmetrical, rigged meshes only. |
| Smeared | A smear from the current frame toward the frame set in **Blend In Smeared**, similar to [Smear](AnimPolish-Smear)'s Directionally Aware Smearing. Only the side facing away from the motion deforms. |
| Undeformed | The mesh with no deformers on it. |

| Blend Style | Description |
| --- | --- |
| Replace | Overrides your current pose with that sculpt's pose. |
| Add | Adds that sculpt's pose to your current pose. |
| Subtract | Removes that sculpt's pose from your current pose. |

### Smeared

| Control | Description |
| --- | --- |
| Blend In Smeared | Which frame Smeared mode smears from. ‘Last Sculpt’ is the frame of the closest sculpt before the current frame, ‘Last Frame’ is one frame back, and ‘Custom’ uses the Frame field. The mesh's world space motion counts, so a character moving through the shot smears too. |
| Frame | The frame to smear from, with Blend In Smeared on ‘Custom’. |
| From Time Slider | Sets the Frame field to the current frame on the time slider. |
| Directional Shaping Smoothness | How gently the Smeared blend fades from the trailing side to the leading side. 1 fades across the whole mesh, lower values cut sharper at the sides, and 0 is a hard cut. |

## Silhouette Lattice

Shape in-progress sculpts, or any meshes or curves, with a lattice. Use Camera space for quick ‘2D’ silhouette changes.

1. Select sculpt meshes, other meshes or curves, or vertices on them, and press **Engage Lattice**.
2. Move the lattice's controls, or its points if Create Controls is off.
3. Press **Commit Lattice** to bake it in, or **Abort Lattice** to remove it. Applying a sculpt keeps what its lattice did, and removes the lattice with the sculpt mesh.

| Control | Description |
| --- | --- |
| Engage Lattice | Adds a Silhouette Lattice to the selected meshes or curves, or to every in-progress sculpt if nothing is selected. It's a group named like `body_GEO_1_Scu_Lat1_Grp`. With vertices selected, it only covers those and fades out around them. |
| Commit Lattice | Bakes the Silhouette Lattice into the selected meshes or curves and removes it. With nothing selected, it runs on every Silhouette Lattice. Meshes with other deformers, such as a rig, get skipped. Abort those instead. |
| Update Lattice | Updates the selected Silhouette Lattices with the current parameters, while preserving their shape. With nothing selected, it runs on all Silhouette Lattices. Lowering Density or changing Space keeps the shape close, but not exact. |
| Abort Lattice | Deletes the selected Silhouette Lattices without keeping what they did. With nothing selected, it removes every Silhouette Lattice. |
| Space | How the lattice orients when it's engaged or updated. See the table below. |
| Camera | The camera the lattice faces in Camera space. ‘Active Viewport’ uses the camera in the viewport you last interacted with. Grayed out in World and Object space. |
| Density | How many divisions the lattice gets along its longest side, up to 15. The other sides get enough to keep the cells about square. |
| Padding % | How much bigger the lattice is than the components or meshes it was created on, as a percent of their size, up to 50. |
| Falloff | How far past its edges a lattice made from selected vertices fades out, as a fraction of the lattice's size. |
| Create Controls | Adds sphere controls that move the lattice points. |

| Space | Description |
| --- | --- |
| Camera | The lattice faces the camera, with a 2D control setup, in which each control affects all points behind it from the camera's POV. |
| World | The lattice orients to the world, with full 3D control, meaning every point on the lattice gets a control. |
| Object | The lattice orients to the first selected object, with full 3D control. |

- A mesh with other deformers asks before it gets a lattice, since that lattice can only be aborted later, not committed. Sculpts in progress can always be committed.
- A mesh that already has a Silhouette Lattice can get another on top, or have the existing one committed or aborted first.
- Commit or abort a Blend Sculpt before engaging a lattice on the same sculpt mesh.
- The lattice and ffd nodes are hidden from the channel box.

## Deformer Stack

Standard sculpts go in their Standard blendShapes, and each P2P level has its own. New deformers are added on top of them. Sculpt and Edit Sculpt always duplicate the mesh with all its deformation on, so you sculpt against the final shape.

### Higher Deformation Warning

Apply Standard, Apply Pose-To-Pose, and Apply Edit ask what to do when the sculpt's blendShape has deformation above it that changes how the sculpt comes out: another deformer, or a sculpt blendShape with Local sculpts in it. World sculpts above it just add on, so they don't ask.

| Choice | Description |
| --- | --- |
| Extract Higher Deformation | Applies the sculpt to the existing blendShape, with the deformation above it worked back out, so the mesh ends up like the sculpt mesh. Results can vary. If they aren't acceptable, move the sculpt blendShape to the top of the stack instead. The default for edits. |
| Start New Deformer | Standard sculpts only. The sculpt goes in a new Standard blendShape at the top of the stack, with its own weight maps. The default for new Standard sculpts. |
| Start New P2P Level | P2P sculpts only. The pose goes on the next unused level, in a new blendShape at the top of the stack, and the Level field changes to it. A P2P level is never split across blendShapes. The default for new P2P sculpts. |
| Move Deformer To Top Of Stack | Moves the sculpt blendShape to the top of the stack, then applies. For a P2P sculpt it reads ‘Move P2P Lv1 To Top Of Stack’. Local sculpts follow the deformation under them, so the ones it moves past can shift. |
| Cancel | Leaves the sculpt mesh as it is. |

Edits get Extract Higher Deformation, the Move choice, and Cancel. Create P2P Hold never asks, since it copies the level's own poses. Mirror Selected Sculpts and Import ask to **Move To Top** before adding to a P2P level that's under other deformers.

**Move Sculpts To Top of Deformer Stack**, in the Utilities menu, moves a mesh's sculpt blendShapes back to the top at any time. To move just one, use the [Deformer Overview](AnimPolish-Deformer-Overview).

## Extra Tips

- Edit Sculpt, Update Blend/Hold, Rename Sculpts, Mirror Selected Sculpts, Export, and Delete AnimPolish Systems run on the sculpts selected in the channel box. Select the mesh, then click the sculpt's attribute. Update Blend/Hold, Rename Sculpts, and Mirror Selected Sculpts also run with just the mesh selected, if it has only one sculpt they can use.
- The toolbar eyedropper, Load Parameters From Selection, sets the mode, Space, and Key Curves from the sculpt selected in the channel box, plus Blend In, Hold, and Blend Out for a Standard sculpt, or Level and Name for a P2P sculpt. The Blend Sculpt and Silhouette Lattice sub-toolbars have their own Load Parameters From Selection, which loads from the blend on a selected sculpt mesh, or from a selected lattice or the mesh it's on.
- To paint part of a sculpt out, press the Common Button **Paint Deformer Weights** and select the sculpt from the list. It paints the sculpt's own target weights.
- Moving a sculpt's keys to a different frame leaves its name on the old frame, until you use **Update Sculpt Names From Current Frames**, or turn on **Update Sculpt Names On Key Shift** to rename it right away.
- Delete sculpts with the Common Button **Delete AnimPolish Systems**, with only sculpts or P2P Envelopes selected in the channel box. With multiple meshes selected, the sculpts are deleted from every mesh that has them, after a confirm.
