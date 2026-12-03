<!-- contents -->
**Contents**

- [A Tool Won't Run](#a-tool-wont-run)
- [The Fix Doesn't Follow the Animation](#the-fix-doesnt-follow-the-animation)
- [Sticky Mods Sit Off the Surface](#sticky-mods-sit-off-the-surface)
- [Sculpt Shows a Higher Deformation Warning](#sculpt-shows-a-higher-deformation-warning)
- [A Local Sculpt Pops or Shifts](#a-local-sculpt-pops-or-shifts)
- [Local Space Is Greyed Out](#local-space-is-greyed-out)
- [Mirror Does Nothing or Looks Wrong](#mirror-does-nothing-or-looks-wrong)
- [Subdue Shows Red Errors](#subdue-shows-red-errors)
- [Playback Got Slow](#playback-got-slow)
- [The Viewport Stopped Updating](#the-viewport-stopped-updating)
- [Bake-n-Blend, Repel, Subdue, Smear, or Advanced Jiggle Won't Run](#bake-n-blend-repel-subdue-smear-or-advanced-jiggle-wont-run)
- [Cache Pipeline Won't Export or Import](#cache-pipeline-wont-export-or-import)
- [Channel Box Attributes Are Out of Order](#channel-box-attributes-are-out-of-order)
- [Script Jobs Aren't Allowed](#script-jobs-arent-allowed)
- [UI Issues](#ui-issues)
- [Bug Reports](#bug-reports)
<!-- /contents -->

## A Tool Won't Run

Buttons that change an existing deformer need the tool's attribute selected in the channel box, like Edit Sculpt, Re-Eval, Rename, and the Common Button **Delete AnimPolish Systems**. Most of them also run with just the mesh selected when it has only one of that tool, but with multiple on the mesh, select the one you want in the channel box. Delete buttons always need the channel box selection. The warning at the bottom of Maya says what to select. Sticky Mods, Flutter controls, and Arc Trackers are selected in the scene instead. See [Channel Box Selection](AnimPolish-Basic-Use#channel-box-selection).

Repel, Subdue, Smear, and Jiggle run on selected meshes. To work on part of a mesh, load its vertices into Evaluated Verts instead of selecting them.

## The Fix Doesn't Follow the Animation

Repel, Subdue, Smear, Jiggle, and Transform Jiggle are baked. Press **Re-Bake + Re-Eval** after the animation changes. **Re-Eval** alone only applies new parameters, and doesn't pick up animation changes. Arc Trackers need **Re-Eval**. Sculpts, Sticky Mods, Glues, Inflates, Irons, and Flutters are live.

## Sticky Mods Sit Off the Surface

Deformers were added after the Sticky Mods. Select them in the Sticky Mod List and press **Move To Top**, or select them in the scene and press it with nothing selected in the list. See [Workflow](AnimPolish-Workflow#deformer-order).

## Sculpt Shows a Higher Deformation Warning

Other deformers, or Local sculpts, sit above the blendShape the sculpt is going into, so they'd change how it comes out. **Start New Deformer** or **Start New P2P Level** puts the sculpt on top of them, and is the default for new sculpts. See [Higher Deformation Warning](AnimPolish-Sculpt#higher-deformation-warning) for the other choices. **Move Sculpts To Top of Deformer Stack**, in Sculpt's Utilities menu on the wrench button of its toolbar, moves a mesh's sculpts back to the top at any time.

## A Local Sculpt Pops or Shifts

- Local sculpts can pop on vertices where faces fold back over each other, such as on hair cards. Use World there.
- A Local sculpt follows the deformation under it, so moving its blendShape in the deformer stack, or changing the deformers below it, can shift it.

## Local Space Is Greyed Out

Local sculpts need Maya 2025+. In older versions, the option is disabled, and imported Local sculpts are skipped.

## Mirror Does Nothing or Looks Wrong

Sculpt's Mirror Selected Sculpts and Blend Sculpt's Mirror In-Progress Sculpt use the rig's rest pose to match up the vertices, so they only work on symmetrical, rigged meshes, not caches. Sticky Mod's Mirror Across Undeformed Axis, in its Utilities menu, uses the undeformed mesh, across the axis chosen in its submenu. See [Sticky Mod Troubleshooting](Sticky-Mod-Troubleshooting).

## Subdue Shows Red Errors

Red errors about faces on referenced meshes during Subdue can be ignored.

## Playback Got Slow

- Iron playback speed depends on its Iterations attribute. Lower it until the mesh plays back fast enough.
- Glues, Repels, Subdues, Smears, and Advanced Jiggles each carry a duplicate mesh. Use [Bake-n-Blend](AnimPolish-Bake-n-Blend) when the scene gets heavy, or polish in a cached scene with [Cache Pipeline](AnimPolish-Cache-Pipeline).
- Leave Import Normals off while working in a cached scene. It restores hard edges, which plays back slightly slower.

## The Viewport Stopped Updating

A Quick-Bake or export was interrupted while Pause Viewport On Bakes had the viewport paused. Use **Fix Viewport** in the Utilities menu.

## Bake-n-Blend, Repel, Subdue, Smear, or Advanced Jiggle Won't Run

Save the scene first. The caches go in the scene's folder in the Scene Data Path, set in Settings.

## Cache Pipeline Won't Export or Import

- The Path can't have spaces, accents, or `;` in it.
- Export needs an asset selected in the Asset menu, with its Geo/Group set with Load in the Edit Assets window.
- If the rig is in the scene twice, select the right copy and press Load again.
- Swap only works between versions of the same asset.
- Swap stops if a mesh has a different vertex count in the new version.
- Attach needs the original geo in the scene, under the path it was exported with (a different namespace is fine). Run it in the anim scene.
- If the cache's frames don't line up, check that the anim and polish scenes use the same frame rate.

## Channel Box Attributes Are Out of Order

Undo after a delete can leave them out of order. Use **Sort Channel Box** in Sculpt's Utilities menu, or **Sort Channel Box From Deformation Order** in the Deformer Overview.

## Script Jobs Aren't Allowed

Turn off Script Jobs in Settings. The lists stop updating automatically, so use the Refresh buttons. Sculpts aren't renamed when their keys move, and unused cache files aren't deleted on save.

## UI Issues

- If the UI looks broken, set **UI Drawing Style** to ‘Maya Native - True’ in Settings.
- If the UI takes a long time to launch, set **UI Drawing Style** to one of the Maya Native styles.
- If the UI is the wrong size, or a field is stuck, use **General > Reset UI State**. To reset one field, right-click it and choose **Reset To Default**, or use the Reset button on a toolbar to reset that tool.
- If emojis show up as boxes, turn off **Emojis** in Settings.
- If warnings don't show in color in Maya 2025+, turn on **Force Colored Warnings**.

## Bug Reports

Use **Help > Contact**, and include your Maya version and the warning from the Script Editor.
