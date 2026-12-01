
Bakes your polished meshes to caches, so a heavy scene plays back fast. Each mesh is baked to an Alembic cache, and its deformers are deleted, or muted if Mute Deformers Instead Of Deleting is on. The cache is blended back on with a `Bake-n-Blend` attribute that can be turned down.

## Basic Use

1. Select the meshes. **Select All Polished Meshes** selects every mesh with AnimPolish deformers, Sticky Mods, or Flutters on it.
2. Set the Frame Range.
3. Save your scene, then press **Bake-n-Blend Selected Meshes**.

The caches are saved in the scene's folder in the Scene Data Path (see Settings), so the scene has to be saved first. Running it again on a mesh replaces its existing bake.

## What Gets Removed

With **Remove Non-AnimPolish Deformers** on (the default), every deformer on each baked mesh is removed, not only the AnimPolish ones, since the cache holds the result of all of them. Turn it off to keep the rig's deformers, such as its skinClusters and blendShapes, under the bake. Then only AnimPolish deformers, Sticky Mods, and Flutters come off, and turning down the `Bake-n-Blend` attribute shows the rig without your polish.

- Referenced deformers, such as a referenced rig's skin cluster, can't be deleted, so they're muted instead.
- A deformer shared with other meshes is only taken off the baked mesh. If it would have been muted, it's left on, since the bake blends over it anyway.
- A baked mesh is taken off its Flutter systems, and a system with no meshes left is deleted.

Turn on **Mute Deformers Instead Of Deleting** to mute everything instead, so the deformers can be restored later with **Unmute Deformers**. Deleted deformers don't come back.

## Controls

| Control | Description |
| --- | --- |
| Bake-n-Blend Selected Meshes | Bakes each selected mesh to a cache, deletes or mutes its deformers, and blends the cache back on with a `Bake-n-Blend` attribute. |
| Select All Polished Meshes | Selects every mesh with AnimPolish deformers, Sticky Mods, or Flutters on it. |
| Unmute Deformers (Selected Meshes) | Unmutes the deformers that Bake-n-Blend muted on the selected meshes. The bake stays on until the `Bake-n-Blend` attribute is turned down. |
| Remove Non-AnimPolish Deformers | On by default. Removes every deformer on the mesh, not just AnimPolish ones. Off keeps the rig's deformers under the bake. |
| Mute Deformers Instead Of Deleting | Mutes the deformers instead of deleting them, so they can be unmuted later. Referenced deformers always get muted. |
| Frame Range | The frames that get baked, in the Frame Range sub-section. Cache Handle Frames in Settings adds frames before and after it. With a range shift-selected on the timeline, baking asks whether to use it instead. |

To delete a bake, select its `Bake-n-Blend` attribute in the channel box and press the **Delete AnimPolish Systems** common button. Muted deformers get unmuted, but deleted ones don't come back.

## How It Works

Each mesh gets a clean duplicate, named like `body_GEO_1_Bnb`, in the hidden `anipol_bakeNBlend_Grp` group, inside the `anipol_Grp` group. Each duplicate's motion is written to an Alembic (.abc) file, so Cached Playback keeps working with bakes in the scene. The deformers are then stripped from the originals, and each duplicate is blended onto its original with a blendShape driven by the `Bake-n-Blend` attribute. That's the attribute's name in the channel box. Its long name is `bakeNBlend`.

Deformers muted by a bake are not affected by the Toggle Mute Deformer/s common button or the Deformer Overview. They stay muted until Unmute Deformers restores them.

## Extra Tips

- To make changes later, mute instead of deleting, then use Unmute Deformers to restore the deformers. Turn the `Bake-n-Blend` attribute down to see them.
- Pause Viewport On Bakes in Settings makes the bake much faster on heavy scenes.
- If the cache files go missing, such as after a shot folder moved, **Utilities > Relink Moved Caches** finds them in the scene's Scene Data folder. A bake can't be re-evaluated, so bake it again if the files are gone.
