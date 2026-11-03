
Where AnimPolish fits in a shot, and the order things usually go in.

## Polish Comes Last

AnimPolish is for finished animation. Each tool is a deformer added on top of the rig's deformation, so the rig keeps working, and the animation can still be changed. Tools that read the animation over time (Subdue, Smear, Baked Smooth Irons, and Bake-n-Blend) are caches, so they need **Re-Evaluate** after the animation changes. Sculpts, Sticky Mods, Wraps, Grow/Shrinks, and Live Smooth Irons are live, and follow along on their own.

## Two Ways To Work

**In the anim scene.** Add the tools straight onto the rigged meshes. Nothing to set up, and the animation stays editable.

**In a polish scene.** Use [Cache Pipeline](AnimPolish-Cache-Pipeline) to export the meshes to Alembic, open a new scene, and import the caches. The scene is light, so sculpting and playback are fast, and the rigs aren't at risk. When the polish is done, export a new version and **Attach To Anim** blends it back onto the rigs in the anim scene. This is the better way on heavy shots, or when the animation is locked.

## A Typical Pass

1. **Big fixes first.** [Sculpt](AnimPolish-Sculpt) and [Sticky Mod](Sticky-Mod) handle most of it: interpenetrations, lost volume, contact, and shapes the rig can't make. [Wrap](AnimPolish-Wrap) pins clothes and props, and [Grow/Shrink](AnimPolish-Grow-Shrink) restores volume.
2. **Then the motion.** [Subdue](AnimPolish-Subdue) takes jitter and pops out, [Smear](AnimPolish-Smear) adds drag on fast motion, and [Iron](AnimPolish-Iron) smooths lumps and pinches.
3. **Check and manage.** [Deformer Overview](AnimPolish-Deformer-Overview) lists everything on every mesh, so you can mute, reorder, or delete it. The **Mute Deformer/s** shortcut button at the top of the window toggles all the polish at once, for a before and after.
4. **Keep it fast.** Set Irons to Baked Smooth, and when the scene gets heavy, [Bake-n-Blend](AnimPolish-Bake-n-Blend) caches the polished meshes so they play back fast.

## Deformer Order

Maya evaluates a mesh's deformers in a stack, and a new deformer goes on top, so it's evaluated last and sees the result of everything under it. This matters in a few places:

- Sticky Mod handles ride on the mesh as it comes into their softMod. If deformers are added after a Sticky Mod, the handle sits off the surface by however much they moved it. **Move To Top** in the Sticky Mod List fixes that.
- Sculpts share one blendShape per mesh. If other deformers went on top of it, AnimPolish asks to move the sculpts back up when you sculpt again. **Move Sculpts To Top of Deformer Stack** does it any time.
- Smear's **Move To Top Of Stack On Re-Evaluate** puts a Smear last again, so it drags everything under it.
- Deformer Overview's arrows and **Move To Top** reorder anything, and **Sort Channel Box From Deformation Order** lines the channel box up to match.

## Weights

Most tools have a weight map. Press **Paint Deformer Weights** and pick the tool from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu to flood, copy, paste, mirror, invert, or export it. Selecting vertices before creating a tool floods the map to just those vertices, smoothed by Smooth Map.

## Files On Disk

- Subdue, Smear, Baked Smooth Irons, and Bake-n-Blend write geometry caches to the scene's folder in the Scene Data Path, under `<scene>/<tool>`. By default that's an `animPolish` folder next to the scene file, so the scene needs to be saved first. Nothing uses the Maya project. With Script Jobs on in Settings, caches made since Maya was opened that the scene no longer uses are cleaned up when the scene is saved. A cache any scene was saved with is kept, so Save As versions keep working. Maya's Alembic node can't read folders with accents or other special letters, so AnimPolish uses Windows' short name for those folders when the drive has one, and otherwise asks you to pick a Scene Data path with plain letters.
- Cache Handle Frames in Settings adds frames before and after the range to every cache, for shot handles.
- Cache Pipeline writes each version to a numbered folder in its asset's folder in the Directory, IE: `apCaches/hero/hero_001`.

Keep these folders with the scene when it moves between machines.
