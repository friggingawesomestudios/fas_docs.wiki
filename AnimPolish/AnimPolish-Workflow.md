<!-- contents -->
**Contents**

- [Polish Comes Last](#polish-comes-last)
- [Two Ways To Work](#two-ways-to-work)
- [A Typical Pass](#a-typical-pass)
- [Deformer Order](#deformer-order)
- [Weights](#weights)
- [Files On Disk](#files-on-disk)
<!-- /contents -->

Where AnimPolish fits in a shot, and the order things usually go in.

## Polish Comes Last

AnimPolish is for finished animation. Each tool is a deformer added on top of the mesh's existing deformation, so the rig keeps working, and the animation can still be changed. Tools that read the animation over time (Repel, Subdue, Smear, Jiggle, Transform Jiggle, and Bake-n-Blend) are baked, so they need **Re-Bake + Re-Eval** after the animation changes, or a new bake for Bake-n-Blend. Arc Trackers need **Re-Eval**. Sculpts, Sticky Mods, Glues, Inflates, Irons, and Flutters are live, and update with the animation. See [Re-Bake + Re-Eval](AnimPolish-Basic-Use#re-bake--re-eval).

## Two Ways To Work

**In the anim scene:** Add the tools directly to the rigged meshes. There's nothing to set up, and the animation stays editable.

**In a polish scene:** Use [Cache Pipeline](AnimPolish-Cache-Pipeline) to export the meshes to Alembic, open a new scene, and import the caches. The scene is light, so sculpting and playback are fast. When the polish is done, export a new version, and **Attach** blends it back onto the rigs in the anim scene. This works best on heavy shots, or when the animation is locked.

## A Typical Pass

1. **Big fixes first:** [Sculpt](AnimPolish-Sculpt) and [Sticky Mod](Sticky-Mod) handle most of it, such as interpenetrations, lost volume, contact, and shapes the rig can't make. [Glue](AnimPolish-Glue) pins clothes and props, [Repel](AnimPolish-Repel) keeps clothes and body parts from passing through each other, and [Inflate](AnimPolish-Inflate) restores volume.
2. **Then the motion:** [Subdue](AnimPolish-Subdue) removes jitter and pops, [Smear](AnimPolish-Smear) adds drag on fast motion, [Jiggle](AnimPolish-Jiggle) adds overshoot and settle, [Flutter](AnimPolish-Flutter) adds wind, and [Iron](AnimPolish-Iron) smooths lumps and pinches.
3. **Check and manage:** [Arc Tracker](AnimPolish-Arc-Tracker) draws the path of a vertex or control, for checking arcs and spacing. [Deformer Overview](AnimPolish-Deformer-Overview) lists everything on every mesh, so you can reorder it, and the Common Buttons delete or mute what's selected in it. The Common Button **Toggle Mute Deformer/s** at the top of the UI mutes or unmutes all the polish at once, for a before and after.
4. **Keep it fast:** Lower the Iterations on Irons, and when the scene gets heavy, [Bake-n-Blend](AnimPolish-Bake-n-Blend) caches the polished meshes so they play back fast.

## Deformer Order

Maya evaluates a mesh's deformers in a stack. A new deformer goes on top, so it's evaluated last and sees the result of everything under it. This matters in a few places:

- A Sticky Mod follows along with the mesh as it enters the Sticky Mod's softMod. If deformers are added after a Sticky Mod, it sits off the surface by however much they moved the mesh. **Move To Top** in the Sticky Mod List fixes that.
- Sculpts go in sculpt blendShapes. If other deformers, or Local sculpts, were added on top of one, applying a sculpt to it asks whether to extract their deformation, start a new blendShape on top, or move the blendShape to the top. See [Higher Deformation Warning](AnimPolish-Sculpt#higher-deformation-warning). **Move Sculpts To Top of Deformer Stack**, in Sculpt's Utilities menu, moves them back to the top at any time.
- Repels, Subdues, Smears, and Advanced Jiggles cache the mesh as it is under them, so use **Re-Bake + Re-Eval** on them after changing the deformers below them.
- Deformer Overview's arrows and **Move To Top** reorder any deformer, and **Sort Channel Box From Deformation Order** sorts the channel box to match.

## Weights

Most tools have a weight map. Press the Common Button **Paint Deformer Weights** and select the tool from the list to paint it, or select its attribute in the channel box and use the [Weights](AnimPolish-Weights) menu to flood, copy, paste, mirror, invert, or export it. For most tools, selecting vertices before creating one floods the map to only those vertices, smoothed by Smooth Map. Glue, Repel, Subdue, Smear, and Jiggle use their Flood Verts fields instead. See [Common Controls](AnimPolish-Basic-Use#common-controls).

## Files On Disk

- Repel, Subdue, Smear, Advanced Jiggle, and Bake-n-Blend write geometry caches to the scene's folder in the Scene Data Path, under `<scene>/<tool>`. By default that's an `animPolish` folder next to the scene file, so the scene needs to be saved first. The Maya project isn't used.
- With Script Jobs on in Settings, caches made since Maya was opened that the scene no longer uses are deleted when the scene is saved. A cache any scene was saved with is preserved, so Save As versions keep working.
- Maya's Alembic node can't read folders with accents or other special characters, so keep the Scene Data Path to plain letters.
- Cache Handle Frames in Settings adds frames before and after the range to every cache, for shot handles.
- Cache Pipeline writes each version to a numbered folder in its asset's folder in the Path, like `apCaches/hero/hero_001`.

Keep these folders with the scene when it moves between machines.
