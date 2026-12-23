<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Controls](#controls)
  - [What Gets Removed](#what-gets-removed)
  - [Baking Again](#baking-again)
  - [How It Works](#how-it-works)
<!-- /contents -->

# Overview

Bake heavy meshes to blend shaped caches, and then delete all other live deformers, for faster playback.

## Basic Use

1. Select the meshes, or press **Select All Polished Meshes**.
2. Set the **Frame Range**.
3. Back up your scene, then press **Bake-N-Blend Selected Meshes**.

## Extra Tips

- To make changes later, turn on **Mute Deformers Instead Of Deleting** before baking, then use **Unmute Deformers (Selected Meshes)** to get them back. However, muting increases performance much less than deleting, so it may not be worth it.
- Turn off **Remove Non-AnimPolish Deformers** to keep pre-existing deformers under the bake. Referenced deformers are never deleted, though.
- The caches go in the scene’s Scene Data folder, so keep that folder with the scene when you move or share it.

# Technical Documentation

**API:** [Bake-N-Blend API](AnimPolish-API-Bake-N-Blend)

## Controls

| Control | Description |
| --- | --- |
| Bake-N-Blend Selected Meshes | Bakes each selected mesh to a cache, deletes or mutes its deformers, and blends the cache back on with a `Bake-N-Blend` attribute. Also works on Nurbs Curves. The scene has to be saved first. A mesh that already has a bake can be baked again once there are new deformers on top of it. |
| Select All Polished Meshes | Selects all meshes with AnimPolish deformers on them, Sticky Mods and Flutters included. |
| Unmute Deformers (Selected Meshes) | Unmutes the deformers that Bake-N-Blend muted on the selected meshes. Turn down the `Bake-N-Blend` attribute to see them. |
| Remove Non-AnimPolish Deformers | Removes every deformer on the mesh, including pre-existing deformers like skin clusters and blend shapes, as long as they aren’t referenced. When off, turning down the `Bake-N-Blend` attribute shows the rig without your polish. |
| Mute Deformers Instead Of Deleting | Mutes the deformers instead of deleting them, so they can be unmuted later. Referenced deformers always get muted. |
| Frame Range | The frames that get baked, in the Frame Range sub-toolbar. Cache Handle Frames in Settings adds frames before and after it. With a range shift-selected on the time slider, baking and **Set** ask whether to use it instead. |

To delete a bake, select its `Bake-N-Blend` attribute in the channel box and press the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon). Muted deformers get unmuted, but deleted ones don't come back.

## What Gets Removed

With Remove Non-AnimPolish Deformers on, every deformer on each baked mesh comes off, since the cache holds the result of all of them. With it off, only AnimPolish deformers, Sticky Mods, Flutters, and Silhouette Lattices come off.

- Referenced deformers, such as a referenced rig's skin cluster, can't be deleted, so they're muted instead.
- A deformer shared with other meshes is only taken off the baked mesh. If it would have been muted, it's left on, since the bake blends over it.
- A baked mesh is taken off its Flutter systems, and a system with no meshes left is deleted.

## Baking Again

If a mesh already has a bake, and there are new deformers on top of it, baking again combines the two into one new bake that looks the same. The new bake covers the old one's frames too, even if the **Frame Range** is shorter, and its `Bake-N-Blend` attribute starts at 1, without the old one's keys.

If there's nothing new on top, a mesh with deformers still under its bake is skipped. To bake the rig again instead, such as after its animation changes, delete the old bake first. Deformers that the old bake deleted don't come back, so any AnimPolish work it had is lost.

## How It Works

Each mesh gets a clean duplicate, named like `body_GEO_1_Bnb`, in the hidden `anipol_bakeNBlend_Grp` group inside `anipol_Grp`. Each duplicate's motion is written to an Alembic (.abc) file in the scene's Scene Data folder, so Cached Playback keeps working. The duplicate is blended onto its original with a blend shape driven by the `Bake-N-Blend` attribute (long name `bakeNBlend`).

Deformers muted by a bake are skipped by the Common Button, **Toggle Mute Deformer/s** (‘no’ icon), and Searchlight, and stay muted until Unmute Deformers (Selected Meshes) restores them. If the cache files go missing, **General > Relink Moved Caches** finds them in the scene's Scene Data folder. A bake can't be re-evaluated, so bake it again if the files are gone.
