
## A Tool Won't Run

Most tools need the mesh selected and the tool's attribute picked in the channel box, IE: Edit Sculpt, Re-Evaluate, Rename, and the Delete Deformer/s shortcut button. The warning at the bottom of Maya says what to select. Sticky Mods need their handle selected instead.

## The Fix Doesn't Follow the Animation

Subdue, Smear, and Baked Smooth Irons are caches. Press **Re-Evaluate** after the animation changes. A Simple Smear has no Re-Evaluate, so delete it and create it again. Sculpts, Sticky Mods, Wraps, Grow/Shrinks, and Live Smooth Irons are live.

## Sticky Mod Handles Sit Off the Surface

Deformers were added after the Sticky Mods. Pick them in the Sticky Mod List and press **Move To Top**, or select them in the scene and press it with nothing picked. See [Workflow](AnimPolish-Workflow#deformer-order).

## Sculpt Asks To Move the Sculpts

Other deformers went on top of the sculpts since you last sculpted. Say yes, so the new sculpts land on the same blendShape as the old ones. **Move Sculpts To Top of Deformer Stack** in the Sculpt Utilities does it any time.

## Local Space Is Greyed Out

Local sculpts need Maya 2025 or newer. In older versions the option is off, and imported local sculpts are skipped, since they can crash Maya 2024 and older.

## Mirror Does Nothing or Looks Wrong

Sculpt's Mirror and Blend Sculpt's Mirror Current Sculpt use the rig's rest pose to match up the vertices, so they only work on symmetrical, rigged meshes, not caches. Sticky Mod's Mirror uses the undeformed mesh across the axis in Across Undeformed Axis. See [Sticky Mod Troubleshooting](Sticky-Mod-Troubleshooting).

## Playback Got Slow

- Live Smooth Iron playback is tied to its Iterations attribute, and each Pass above 1 adds another smoothing node. Lower Iterations, or switch them to Baked Smooth and press Re-Evaluate.
- Wraps, Subdues, and Smears each carry a duplicate mesh. Use [Bake-n-Blend](AnimPolish-Bake-n-Blend) when the scene gets heavy, or polish in a cached scene with [Cache Pipeline](AnimPolish-Cache-Pipeline).
- Leave Import Normals off while working in a cached scene. It puts hard edges back on, which plays back a little slower.

## The Viewport Stopped Updating

A Quick-Bake or export was interrupted while Pause Viewport On Bakes had the viewport off. Use **Utilities > Rivet + Bake > Fix Viewport**.

## Bake-n-Blend Won't Run

Save the scene first. The caches go in the scene's folder in the Scene Data Path, set in Settings.

## Cache Pipeline Won't Export or Import

- The Directory can't have spaces in it.
- Export Cache needs an asset picked in the Asset menu, with its Geo/Grp set by Load. If something's missing, Export Cache says what.
- If the rig is in the scene twice, select the right copy and press Load again.
- Swap Version only swaps between versions of the same asset.
- Swap Version stops if a mesh has a different vertex count in the new version.
- Attach To Anim needs the original geo in the scene, under the path it was exported with (another namespace is fine). Run it in the anim scene.
- If the cache's frames don't line up, check that the anim and polish scenes use the same frame rate. Import Cache warns when they don't.
- Red errors about faces on referenced meshes during Subdue can be ignored.

## Channel Box Attributes Are Out of Order

Undo after a delete can leave them out of order. Press **Sort Channel Box** in the Sculpt Utilities, or **Sort Channel Box From Deformation Order** in the Deformer Overview.

## Script Jobs Aren't Allowed

Turn off Script Jobs in Settings. The lists stop updating on their own, so use the Refresh buttons, sculpts aren't renamed when their keys move, and unused cache files aren't cleaned up on save.

## UI Issues

- If the window looks broken, turn on **Native Maya Styling** in Settings.
- If the window is the wrong size, or a field is stuck, use **General > Reset UI State**.
- If emojis show up as boxes, turn off **Emojis** in Settings.
- If warnings don't show in color in Maya 2025 and up, turn on **Force Colored Warnings**.

## Bug Reports

Use **Help > Contact**, and include your Maya version and the warning from the Script Editor.
