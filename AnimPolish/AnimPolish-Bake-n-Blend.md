<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [What Gets Removed](#what-gets-removed)
- [Controls](#controls)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Bakes your polished meshes to caches when a scene gets too heavy. Each mesh is baked to an Alembic cache, and its deformers are deleted, or muted if Mute Deformers Instead Of Deleting is on. The cache is blended back on with a `Bake-n-Blend` attribute that can be turned down.

## Basic Use

1. Select the meshes. **Select All Polished Meshes** selects every mesh with AnimPolish deformers, Sticky Mods, or Flutters on it.
2. Set the Frame Range.
3. Save your scene, then press **Bake-n-Blend Selected Meshes**.

The caches are saved in the scene's folder in the Scene Data Path (see Settings), so the scene has to be saved first. Running it again on a mesh replaces its existing bake.

## What Gets Removed

With **Remove Non-AnimPolish Deformers** on, every deformer on each baked mesh is removed, not only the AnimPolish ones, since the cache holds the result of all of them. Turn it off to keep pre-existing deformers, like skin clusters and blend shapes, under the bake. Then only AnimPolish deformers, Sticky Mods, Flutters, and Silhouette Lattices come off, and turning down the `Bake-n-Blend` attribute shows the rig without your polish.

- Referenced deformers, such as a referenced rig's skin cluster, can't be deleted, so they're muted instead.
- A deformer shared with other meshes is only taken off the baked mesh. If it would have been muted, it's left on, since the bake blends over it anyway.
- A baked mesh is taken off its Flutter systems, and a system with no meshes left is deleted.

Turn on **Mute Deformers Instead Of Deleting** to mute them instead, so the deformers can be restored later with **Unmute Deformers (Selected Meshes)**. Deleted deformers don't come back.

## Controls

| Control | Description |
| --- | --- |
| Bake-n-Blend Selected Meshes | Bakes each selected mesh to a cache, deletes or mutes its deformers, and blends the cache back on with a `Bake-n-Blend` attribute. Save your scene first. |
| Select All Polished Meshes | Selects every mesh with AnimPolish deformers, Sticky Mods, or Flutters on it. |
| Unmute Deformers (Selected Meshes) | Unmutes the deformers that Bake-n-Blend muted on the selected meshes. Turn down the `Bake-n-Blend` attribute to see them. |
| Remove Non-AnimPolish Deformers | Removes every deformer on the mesh, including pre-existing deformers like skin clusters and blend shapes. Turn it off to keep pre-existing deformers, so turning down the `Bake-n-Blend` attribute shows the rig without your polish. |
| Mute Deformers Instead Of Deleting | Mutes the deformers instead of deleting them, so they can be unmuted later. Referenced deformers always get muted. |
| Frame Range | The frames that get baked, in the Frame Range sub-toolbar. Cache Handle Frames in Settings adds frames before and after it. With a range shift-selected on the time slider, baking and **Set** ask whether to use it instead. |

To delete a bake, select its `Bake-n-Blend` attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Muted deformers get unmuted, but deleted ones don't come back.

## How It Works

Each mesh gets a clean duplicate, named like `body_GEO_1_Bnb`, in the hidden `anipol_bakeNBlend_Grp` group, inside the `anipol_Grp` group. Each duplicate's motion is written to an Alembic (.abc) file, so Cached Playback keeps working with bakes in the scene. The deformers are then stripped from the originals, and each duplicate is blended onto its original with a blendShape driven by the `Bake-n-Blend` attribute. That's the attribute's name in the channel box. Its long name is `bakeNBlend`.

Deformers muted by a bake are not affected by the Common Button **Toggle Mute Deformer/s** or the Deformer Overview. They stay muted until Unmute Deformers (Selected Meshes) restores them.

## Extra Tips

- To make changes later, turn on Mute Deformers Instead Of Deleting before baking, then use Unmute Deformers (Selected Meshes) to get them back. Turn the `Bake-n-Blend` attribute down to see them.
- Pause Viewport On Bakes in Settings makes the bake faster on heavy scenes.
- If the cache files go missing, such as after a shot folder moved, **General > Relink Moved Caches** finds them in the scene's Scene Data folder. A bake can't be re-evaluated, so bake it again if the files are gone.
