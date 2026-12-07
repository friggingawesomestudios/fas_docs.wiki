<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Polish Comes Last](#polish-comes-last)
  - [Two Ways To Work](#two-ways-to-work)
  - [A Typical Pass](#a-typical-pass)
  - [Deformer Order](#deformer-order)
  - [Weights](#weights)
  - [Files On Disk](#files-on-disk)
<!-- /contents -->

# Overview

Where AnimPolish fits in a shot, and the order things usually go in.

AnimPolish is for finished animation. Each tool is a deformer added on top of the mesh's existing deformation, so the rig keeps working, and the animation can still be changed.

# Technical Documentation

## Polish Comes Last

Tools that read the animation over time (Repel, Subdue, Schmear, Blubber, Whiplash, and Bake-N-Blend) are baked. They need **Re-Bake + Re-Eval** after the animation changes, or a new bake for Bake-N-Blend, and Arc Riders need **Re-Eval**. Sculpts, Sticky Mods, Glues, Inflates, Irons, and Flutters are live, and update with the animation. See [Re-Bake + Re-Eval](AnimPolish-Basic-Use#re-bake--re-eval).

## Two Ways To Work

**In the anim scene:** Add the tools directly to the rigged meshes. There's nothing to set up, and the animation stays editable.

**In a polish scene:** Use [Cache Flow](AnimPolish-Cache-Flow) to export the meshes to Alembic, open a new scene, and import the caches. The scene is light, so sculpting and playback are fast. When the polish is done, export a new version, and **Attach** blends it back onto the rigs in the anim scene. This works best on heavy shots, or when the animation is locked.

## A Typical Pass

1. **Big fixes first:** [Sculpt](AnimPolish-Sculpt) and [Sticky Mod](Sticky-Mod) handle most of it, such as clipping, lost volume, contact, and shapes the rig can't make. [Glue](AnimPolish-Glue) pins clothes and props, [Repel](AnimPolish-Repel) pushes clothes and body parts out of each other, and [Inflate](AnimPolish-Inflate) restores volume.
2. **Then the motion:** [Subdue](AnimPolish-Subdue) smooths out jitter and pops, [Schmear](AnimPolish-Schmear) adds drag on fast motion, [Blubber](AnimPolish-Blubber) adds overshoot and settle, [Whiplash](AnimPolish-Whiplash) adds jiggle and overlapping action to Sticky Mods and chains of controls, [Flutter](AnimPolish-Flutter) adds wind, and [Iron](AnimPolish-Iron) smooths out lumps and creases.
3. **Check and manage:** [Arc Rider](AnimPolish-Arc-Rider) draws the path of a vertex or control, for checking arcs and spacing. [Searchlight](AnimPolish-Searchlight) lists everything on every mesh, so you can reorder it. The Common Button, **Toggle Mute Deformer/s** (‘no’ icon), mutes or unmutes all the polish at once, for a before and after.
4. **Keep it fast:** Lower the Iterations on Irons, and when the scene gets heavy, [Bake-N-Blend](AnimPolish-Bake-N-Blend) caches the polished meshes so they play back fast.

## Deformer Order

Maya evaluates a mesh's deformers in a stack. A new deformer goes on top, so it's evaluated last and sees the result of everything under it. This matters in a few places:

- A Sticky Mod follows along with the surface as it enters the Sticky Mod's soft mod. Deformers added after it make it sit off the surface. **Move To Top** in the Sticky Mod List fixes that.
- Sculpts go in sculpt blend shapes. Applying a sculpt to one with other deformers, or Local sculpts, on top of it asks what to do. See [Higher Deformation Warning](AnimPolish-Sculpt#higher-deformation-warning). **Move Sculpts To Top of Deformer Stack**, in Sculpt's Utilities menu, moves them back to the top at any time.
- Repels, Subdues, Smears, and Advanced Blubbers cache the mesh as it is under them, so use **Re-Bake + Re-Eval** on them after changing the deformers below them.
- Searchlight's arrows and **Move To Top** reorder any deformer, and **Sort Channel Box From Deformation Order** sorts the channel box to match.

## Weights

Most tools have a weight map. Press the Common Button, **Paint Deformer Weights**, and select the tool from the list to paint it, or use the [Weights](AnimPolish-Weights) menu to flood, copy, paste, mirror, invert, or export it. For most tools, selecting vertices before creating one floods the map to only those vertices, smoothed by Smooth Map. Glue, Repel, Subdue, Schmear, and Blubber use their Flood Verts fields instead. See [Common Controls](AnimPolish-Basic-Use#common-controls).

## Files On Disk

- Repel, Subdue, Schmear, Advanced Blubber, and Bake-N-Blend write geometry caches to the scene's folder in the Scene Data Path, under `<scene>/<tool>`. By default that's an `animPolish` folder next to the scene file, so the scene needs to be saved first.
- With Script Jobs on in Settings, caches made since Maya was opened that the scene no longer uses are deleted when the scene is saved. A cache any scene was saved with is preserved, so Save As versions keep working.
- Maya's Alembic node can't read folders with accents or other special characters, so keep the Scene Data Path to plain letters.
- Cache Handle Frames in Settings adds frames before and after the range to every cache, for shot handles.
- Cache Flow writes each version to a numbered folder in its Asset's folder in the Path, like `apCaches/hero/hero_001`.

Keep these folders with the scene when it moves between machines.
