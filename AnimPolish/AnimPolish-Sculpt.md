<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Space](#space)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Sculpt Buttons](#sculpt-buttons)
  - [Parameters](#parameters)
  - [Standard Sculpts](#standard-sculpts)
    - [Blend Shape](#blend-shape)
  - [Pose-To-Pose Sculpts](#pose-to-pose-sculpts)
  - [Utilities Menu](#utilities-menu)
  - [Blend Sculpt](#blend-sculpt)
    - [Blend To Modes](#blend-to-modes)
    - [Blend Styles](#blend-styles)
    - [Previous/Next Sculpt](#previousnext-sculpt)
    - [Smeared](#smeared)
  - [Silhouette Lattice](#silhouette-lattice)
  - [Deformer Stack](#deformer-stack)
    - [Higher Deformation Warning](#higher-deformation-warning)
  - [Channel Box Selection](#channel-box-selection)
<!-- /contents -->

# Overview

Animate custom sculpts on meshes and nurbs curves. The mesh gets duplicated, you sculpt it using any tools you like, and then apply it as either a Standard or Pose-To-Pose sculpt. All sculpts are stored under blend shape nodes.

## Basic Use

1. Select a mesh and press **Sculpt**. The mesh is swapped for a sculptable duplicate.
2. Sculpt the duplicate with any tools you like.
3. Set Mode to **Standard** or **Pose-To-Pose**, then press **Apply Standard** or **Apply Pose-To-Pose**.
4. Key Standard sculpts as you like, but don’t manually key Pose-To-Pose sculpts, since those are automatically keyed between themselves.

## Modes

**Standard:** A single fix, keyed on and off around the current frame by **Blend In**, **Hold**, and **Blend Out**. Leave those parameters at 0 if you’d prefer to key manually.

**Pose-To-Pose (P2P):** Each P2P sculpt gets automatically keyed in and out of other P2P sculpts on its same P2P level. Raise the P2P **Level** to start a new set of auto-keyed sculpts on a mesh that already has some.

## Space

**World:** The sculpt doesn't rotate with surface deformation, though it does rotate if the mesh's transform is rotated.

**Local (2025+):** The sculpt rotates with surface deformation. Densely packed or overlapping components can be unstable.

To convert existing sculpts, select them in the channel box and use **Set To Local** or **Set To World** in Sculpt's Utilities menu (the wrench on its toolbar). With no channels selected, they convert every sculpt on the selected meshes.

## Extra Tips

- **Sculpt From Zero** duplicates the mesh with your existing sculpts zeroed out. The **From Zero** menu sets which ones are zeroed out.
- To adjust a sculpt later, select it in the channel box, press **Edit Sculpt**, make your changes, then press **Apply Edit**.
- **Blend Sculpt** allows you to blend another pose into your in-progress sculpt, such as the previous/next sculpt on the time slider, a relaxed shape, or a smeared shape.
- **Silhouette Lattice** reshapes the selected meshes with lattices. Use ‘Camera’ Space for quick ‘2D’ silhouette changes.

# Technical Documentation

**API:** [Sculpt API](AnimPolish-API-Sculpt)

## Sculpt Buttons

| Button | Description |
| --- | --- |
| Sculpt | Duplicates the selected meshes for sculpting, named like `body_GEO_1_Scu`. If Vis Toggle is on, the originals get hidden while you sculpt. |
| Sculpt From Zero | Duplicates the selected meshes for sculpting, with your existing sculpts zeroed out. The From Zero menu determines which sculpts get zeroed. |
| Edit Sculpt | Edits the sculpt selected in the channel box. Jumps to its frame so you can adjust it, then press Apply Edit. |
| Apply Edit | Applies your changes back to the sculpt being edited. Runs on the selected in-progress edit meshes, or all of them if nothing is selected. |
| Abort Sculpt | Deletes the selected in-progress sculpt meshes, or all of them if nothing is selected. |
| Select Sculpts | Selects all in-progress sculpt meshes. |

The duplicate always has all deformation on, so you sculpt against the final shape.

## Parameters

| Control | Description |
| --- | --- |
| Sculpt Color | Color of the sculpt meshes, so they're easy to spot. ‘None’ keeps the mesh's original shader. Also recolors any sculpt meshes in progress, though switching those to ‘None’ gives them the default shader. |
| From Zero | Which sculpts get zeroed out when using Sculpt From Zero. ‘Current P2P Lv’ is the level in the Level field. |
| Space | World or Local for new sculpts. Local needs Maya 2025+, and Nurbs Curves always use World. |
| Key Curves | The tangent type of auto-applied keyframes: ‘Auto-Tangent’, ‘Linear’, or ‘Stepped’. Auto-Tangent eases in and out of keys without overshooting. Starts on the Auto-Envelope Key Tangent in Settings. |
| Update Key Curves | Changes the key tangents of the sculpts selected in the channel box to the Key Curves type. With none selected in the channel box, every sculpt on the selected meshes changes. |
| Show Space In Attr | Includes the sculpt's space on the end of its channel box name, like ‘Sculpt \| Fr 12 1 \| Local’. Toggling it also renames the sculpts selected in the channel box, or every sculpt on the selected meshes. |
| Vis Toggle | Automatically toggles visibility between the original meshes and their sculpt meshes when entering Sculpt mode. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. |

Local sculpts can pop where faces fold back over each other, such as on hair cards, so World is safer there. Vertices on collapsed faces can't be Local, so a sculpt with any is made World instead.

## Standard Sculpts

A Standard sculpt gets an attribute named like `fr1001_1_Scu`, shown as ‘Sculpt | Fr 1001 1’, for its frame and its number on that frame. Sculpts applied together get the same attribute name on every mesh.

| Control | Description |
| --- | --- |
| Apply Standard | Applies the selected sculpt mesh, or all in-progress sculpt meshes if nothing is selected, as a Standard sculpt with a keyable attribute on the mesh. If Blend In or Blend Out are above 0, it gets keyed on and off around the current frame. |
| Blend In | How many frames the sculpt blends in over, before the current frame. If 0, no keys are set. |
| Hold | How many frames the sculpt holds at full strength before blending out. |
| Blend Out | How many frames the sculpt blends out over, after the Hold. If 0, no keys are set. |
| Update Blend/Hold | Re-keys the Standard sculpts selected in the channel box with the current Blend In, Hold, Blend Out, and Key Curves. Their old keys are replaced, and with Blend In and Blend Out at 0, the sculpt is left fully on with no keys. |
| Prefix | If filled, replaces ‘Sculpt’ in the ‘Nice’ attribute names of new Standard sculpts. Channel box names need to be set to ‘Nice’ to see this. |
| Reset Prefix | Sets the Prefix field back to ‘Sculpt’. |
| Rename Sculpts | Renames the Standard sculpts selected in the channel box to use the Prefix typed in the field, so ‘Sculpt \| Fr 12 1’ becomes ‘Smile \| Fr 12 1’. |

### Blend Shape

Standard sculpts go in a blend shape named like `body_GEO_sculpt_Bs`. A mesh can have multiple, like `body_GEO_sculpt_1_Bs`, such as one under a later deformer and one on top of it.

| Control | Description |
| --- | --- |
| Blend Shape | Which Standard blend shape Apply Standard puts sculpts in, for the selected mesh. ‘Create New’ starts a new one on top of the deformer stack. |
| New Deformer | Creates a new Standard blend shape on top of the selected meshes' deformer stacks, and selects it in the Blend Shape menu. |
| Refresh Deformer | Refreshes the Blend Shape menu from the selection. Only needed if Script Jobs are off in Settings. |
| Rename Deformer | Renames the blend shape selected in the menu. Referenced blend shapes can't be renamed. |
| Automatic Blend Shape Assignment | Puts new Standard sculpts in the top blend shape on each mesh, or starts one if there's none. Turn it off to choose one manually. |

The menu reads ‘Auto’ while Automatic Blend Shape Assignment is on. With it off, it reads ‘Auto (All)’ with nothing selected, ‘Auto (2+ Selected)’ with multiple sculpted meshes, and ‘Invalid Target Selected’ with no meshes or curves, and each mesh uses its top Standard blend shape.

## Pose-To-Pose Sculpts

A P2P sculpt is keyed to 1 on its frame and 0 on the frames of the other poses on its level. Its attribute is named like `lv1_fr1001_1_P2P`, shown as ‘P2P Sculpt | Lv1 | Fr 1001 1’. Each level has its own blend shape, like `body_GEO_p2pLv1_Bs`, and a ‘P2P Envelope | Lv1’ attribute to dial the whole level back.

| Control | Description |
| --- | --- |
| Apply Pose-To-Pose | Applies the selected sculpt mesh as a Pose-To-Pose sculpt, or all in-progress sculpt meshes if nothing is selected, automatically keying in and out of the existing P2P sculpts on the same P2P level. |
| Create P2P Zero | Creates a P2P sculpt with no deformation, skipping the sculpt step. The level needs at least one P2P sculpt already. |
| Create P2P Hold | Creates a P2P sculpt that holds the pose of the previous P2P sculpt on this level, skipping the sculpt step. |
| Level | When creating P2P sculpts, the automatic keying only takes P2P sculpts of the same level into account. Use separate levels to keep sets of poses from affecting each other. |
| Name | A custom name for the current P2P level to use. The name goes in its attributes, nice names, and blend shapes, so ‘Jaw’ makes `lv1_Jaw_fr1001_1_P2P`. Letters and numbers only, starting with a letter. |
| Reset Name | Sets Name back to Auto. |
| Rename Level | Renames the P2P level on the selected meshes to what’s in the field. Applying never renames an existing level. |
| Level Eyedropper | Sets Level and Name from the P2P attribute selected in the channel box. A P2P Envelope works too. |

If the selected meshes have the same level under different names, nothing is applied, and the P2P Conflict dialog says to apply one mesh at a time. Deleting a P2P Envelope deletes every pose on its level.

## Utilities Menu

Open it with the wrench icon on the Sculpt toolbar, or by right-clicking the toolbar.

| Item | Description |
| --- | --- |
| Mirror Selected Sculpts | Copies one side of the sculpts selected in the channel box onto the opposite side, in the direction you pick. Only works on symmetrical, rigged meshes, since it matches vertices by the rig's rest shape. |
| Set To Local / Set To World | Converts the sculpts selected in the channel box to Local (2025+) or World. With no channels selected, it does every sculpt on the selected meshes, after asking. Each sculpt still looks the same on the frame it was created. |
| Sort Channel Box | Sorts the sculpt attributes in the channel box. Only needed if you used undo after one of the delete buttons. |
| Move Sculpts To Top of Deformer Stack | Moves the sculpts on the selected meshes to the top of the deformer stack. Local sculpts may look different afterwards. Referenced deformers can't be moved. |
| Jump To Frame | Goes to the frame the selected sculpt in progress started on, or the frame the sculpt selected in the channel box was made on. A mesh with only one sculpt doesn't need it selected in the channel box. |
| Update Sculpt Names From Current Frames | Renames sculpts whose keys were moved to another frame, so each name matches the frame it's keyed on now. Works on the selected meshes, or on every mesh with sculpts if nothing is selected. |
| Update Sculpt Names On Key Shift | Renames a sculpt as soon as its keys are moved to another frame. Needs Script Jobs on in Settings. May cause instabilities. |
| Export | Saves the sculpts selected in the channel box to a .json file, with their keys. If none are selected, saves all sculpts on the mesh. |
| Import | Loads sculpts from a file onto the selected meshes. The vertex count needs to match the mesh they were exported from. Local sculpts are skipped on curves and in Maya 2024 and older. |
| Import At Current Frame | Imports sculpts, but ignores the frames they were created on, and instead starts from the current frame. |

## Blend Sculpt

While sculpting, blends the sculpt mesh towards another shape, using the Blend slider. Press **Engage Blend**, drag the slider, then press **Commit Blend** to keep the result or **Abort Blend** to cancel it. Anything sculpted in the meantime is preserved either way.

Each blend is a temporary blend shape on the sculpt mesh, named like `body_GEO_1_Scu_blendInto_Tmp`. Commit Blend bakes it into the sculpt mesh and deletes it.

| Control | Description |
| --- | --- |
| Blend To | What pose Engage Blend blends the selected sculpt meshes towards, taking painted weight map into account. See [Blend To Modes](#blend-to-modes). |
| Blend Style | How Previous/Next Sculpt and Custom Sculpt blend their deformation in: ‘Replace Sculpt Deltas’, ‘Add Sculpt Deltas’, or ‘Replace All’. See [Blend Styles](#blend-styles). |
| Blend | Blends in the engaged blend on the selected sculpt meshes, live. With nothing selected, it sets every live sculpt blend in the scene. Goes from 0 to 1, or from -1 to 1 for Previous/Next Sculpt mode, and typed values can go past that. |
| Engage Blend | Starts a blend on the selected sculpt meshes, set with the Blend slider. A locked `blend_sculpt` attribute in the channel box shows its value. With a plain mesh selected, it offers to start a sculpt first, and a sculpt mesh that already has a blend asks to commit or abort it. |
| Commit Blend | Commits the current blend. With nothing selected, it commits every blend in the scene. |
| Abort Blend | Cancels the blend on the selected sculpt meshes. With nothing selected, it aborts every blend in the scene. |
| Paint Blend | Paints the engaged blend’s weights on the selected sculpt mesh, so you can paint parts of the blend out. |
| Refresh Selection | Sets Blend To, Blend Style, and the Blend slider to match the blends on the selected sculpt meshes. Only needed with Script Jobs turned off in Settings. |

Changing Blend To, Blend Style, or **Limit To Current P2P Lv For P2P Sculpts** with blends on the selected sculpt meshes offers to **Update Blend**, which remakes them and preserves their painted weights and value. Switching Blend To to ‘Custom Sculpt’ offers **Commit Blend** instead, since its sculpt has to be selected before you engage it.

### Blend To Modes

- **Erase Existing Sculpts:** Turns off your applied sculpts.
- **Erase In-Progress Sculpt:** The mesh before you started this sculpt.
- **Erase Sculpts + In-Progress Sculpt:** Turns off your applied sculpts and your in-progress sculpt.
- **Previous/Next Sculpt:** The previous (-1) and next (1) sculpt on the time slider. Every sculpt on that frame is included, unless limited to the current P2P level (see below).
- **Custom Sculpt:** The sculpt selected in **Blend In Custom Sculpt**, which lists the sculpts on the selected mesh.
- **Multiply Active Sculpts:** Multiplies the sculpts on the current frame.
- **Multiply In-Progress Sculpt:** Multiplies your in-progress sculpt.
- **Relax In-Progress Sculpt:** Relaxes your in-progress sculpt, without smoothing the mesh under it.
- **Mirror In-Progress Sculpt:** Copies your in-progress sculpt to the opposite side, in the direction set in **Blend In Mirror**, like ‘+X to -X’. Symmetrical, rigged meshes only.
- **Smeared:** A smear from the current frame toward the frame selected in **Blend In Smeared**, similar to [Schmear](AnimPolish-Schmear)’s Directionally Aware Smearing. Only the side facing away from the motion deforms.
- **Undeformed:** The mesh with no deformers on it.

### Blend Styles

- **Replace Sculpt Deltas:** Takes off your in-progress sculpting and the sculpts on this frame, then adds that sculpt’s deltas.
- **Add Sculpt Deltas:** Keeps everything and adds that sculpt’s deltas on top.
- **Replace All:** Blends every vertex to exactly where it is on that sculpt’s frame, including the deformation from the rig.

### Previous/Next Sculpt

| Control | Description |
| --- | --- |
| Limit To Current P2P Lv For P2P Sculpts | Previous/Next Sculpt only blends toward sculpts on the current P2P level (the Level field), skipping frames without one. With Replace Sculpt Deltas, only that level’s sculpts come off first. Meshes without P2P sculpts aren’t affected. |

### Smeared

| Control | Description |
| --- | --- |
| Blend In Smeared | Which frame it smears from. ‘Last Sculpt’ is the frame of the closest sculpt before the current frame, ‘Last Frame’ is one frame back, and ‘Custom’ uses the Frame field. World space motion counts too. |
| Frame / From Time Slider | The frame to smear from. From Time Slider sets it to the current frame. |
| Directional Shaping Smoothness | How gently the blend fades from the trailing side to the leading side. 1 fades across the whole mesh, and 0 is a hard cut. |

## Silhouette Lattice

Shape in-progress sculpts, or any meshes or curves, with a lattice. Each one is a group named like `body_GEO_1_Scu_Lat1_Grp`. Applying a sculpt keeps what its lattice did.

| Control | Description |
| --- | --- |
| Engage Lattice | Adds a Silhouette Lattice to the selected meshes or curves, or to every in-progress sculpt if nothing is selected. With vertices selected, it only covers those and fades out around them. |
| Commit Lattice | Bakes the Silhouette Lattice into the selected meshes or curves and removes it. With nothing selected, it runs on every Silhouette Lattice. Meshes with other deformers get skipped. Abort those instead. |
| Update Lattice | Update selected Silhouette Lattices with the current parameters, while attempting to keep the current pose. With nothing selected, it runs on all Silhouette Lattices. |
| Abort Lattice | Deletes selected Silhouette Lattices. With nothing selected, it removes every Silhouette Lattice. |
| Space | How the lattice orients when it's engaged or updated. ‘Camera’ gets a 2D control setup, in which each control affects all points behind it from the camera’s POV. ‘World’ and ‘Object’ get full 3D control. |
| Camera | The camera the lattice faces in Camera space. ‘Active Viewport’ uses the camera in the viewport you last interacted with. |
| Density | How many divisions the lattice gets along its longest side, up to 15. |
| Padding % | How much bigger the lattice is than the components/mesh it was created on, up to 50. |
| Falloff | The falloff of deformation around the lattice. Only used by lattices made from selected vertices. |
| Create Controls | Adds sphere controls that move the lattice points. |

## Deformer Stack

New deformers are added on top of the sculpt blend shapes. To move just one sculpt blend shape, use [Searchlight](AnimPolish-Searchlight).

### Higher Deformation Warning

Apply Standard, Apply Pose-To-Pose, and Apply Edit ask what to do when the sculpt's blend shape has another deformer, or Local sculpts, above it. World sculpts above it don't count.

| Choice | Description |
| --- | --- |
| Extract Higher Deformation | Applies the sculpt to the existing blend shape, with the deformation above it worked back out. Results can vary. The default for edits. |
| Start New Deformer | The sculpt goes in a new Standard blend shape at the top of the stack. The default for new Standard sculpts. |
| Start New P2P Level | The pose goes on the next unused level, in a new blend shape at the top of the stack. A P2P level is never split across blend shapes. The default for new P2P sculpts. |
| Move Deformer To Top Of Stack | Moves the sculpt blend shape to the top of the stack, then applies. Reads like ‘Move P2P Lv1 To Top Of Stack’ for P2P sculpts. Local sculpts it moves past can shift. |

Mirror Selected Sculpts and Import ask to **Move To Top** before adding to a P2P level that's under other deformers.

## Channel Box Selection

- Edit Sculpt, Update Blend/Hold, Rename Sculpts, Mirror Selected Sculpts, and Export run on the sculpts selected in the channel box. Update Blend/Hold, Rename Sculpts, Mirror Selected Sculpts, Jump To Frame, and the Level Eyedropper also run with just the mesh selected, if it has only one sculpt or P2P level they can use.
- **Load Parameters From Selection** loads the mode, Space, Key Curves, and timing or level from the sculpt selected in the channel box. Smooth key tangents set by hand in the Graph Editor load as ‘Auto-Tangent’. Blend Sculpt and Silhouette Lattice have their own, which load from a selected sculpt mesh's blend or a selected Silhouette Lattice.
- To paint part of a sculpt out, use the Common Button, **Paint Deformer Weights**, and select the sculpt from the list.
- Delete sculpts or P2P Envelopes selected in the channel box with the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon).
