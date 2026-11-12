
Bakes your polished meshes to caches, so a heavy scene plays back fast. Each mesh is baked to an Alembic cache, and its deformers are deleted, or muted if Mute Deformers Instead Of Deleting is on. The cache is blended back on with a `Bake-n-Blend` attribute that can be turned down.

## Basic Use

1. Add meshes to the list. **Add All Polished Meshes** adds every mesh with AnimPolish deformers, Sticky Mods, or Flutter systems on it, and **Add Selected Meshes** adds the selected meshes.
2. Set the Frame Range.
3. Save your scene, then press **Bake-n-Blend Loaded Meshes**.

The caches are saved in the scene's folder in the Scene Data Path (see Settings), so the scene has to be saved first. Running it again on a mesh replaces its existing bake.

## What Gets Removed

Every deformer on each baked mesh is deleted, not only the AnimPolish ones, since the cache holds the result of all of them. Referenced deformers, such as a referenced rig's skin cluster, can't be deleted, so they're muted instead. A deformer shared with other meshes is only removed from the baked mesh. That includes Flutter systems: A baked mesh is taken off its Flutter systems, and a system with no meshes left is deleted.

Turn on **Mute Deformers Instead Of Deleting** to mute everything instead, so the deformers can be restored later with **Unmute Deformers**. Deleted deformers don't come back.

## Controls

| Control | Description |
| --- | --- |
| Filter | Only shows meshes with this text in their name. Hidden meshes still get baked. |
| List | The meshes that Bake-n-Blend Loaded Meshes will bake. Click them to select them in the scene. The list follows renames and reparenting. |
| Remove / Remove All | Removes the meshes selected in the list, or clears the list. |
| Frame Range | The frames that get baked. |
| Remove Meshes From List After Bake | Removes the baked meshes from the list once the bake finishes. |
| Mute Deformers Instead Of Deleting | Mutes the deformers instead of deleting them, so they can be unmuted later. Referenced deformers always get muted. |
| Unmute Deformers (Selected Meshes) | Unmutes the deformers that Bake-n-Blend muted on the selected meshes. The bake stays on until the `Bake-n-Blend` attribute is turned down. |
| Delete Bake-n-Blend | Deletes the bakes selected in the channel box, and unmutes any muted deformers. Deleted deformers don't come back. |

## How It Works

Each mesh gets a clean duplicate, named like `body_GEO_1_Bnb`, in the hidden `anipol_bakeNBlend_Grp` group, inside the `anipol_Grp` group. Each duplicate's motion is written to an Alembic (.abc) file, so Cached Playback keeps working with bakes in the scene. The deformers are then stripped from the originals, and each duplicate is blended onto its original with a blendShape driven by the `Bake-n-Blend` attribute. That's the attribute's name in the channel box. Its long name is `bakeNBlend`.

Deformers muted by a bake are not affected by the Toggle Mute Deformer/s common button or the Deformer Overview. They stay muted until Unmute Deformers restores them.

## Extra Tips

- To make changes later, mute instead of deleting, then use Unmute Deformers to restore the deformers. Turn the `Bake-n-Blend` attribute down to see them.
- Pause Viewport On Bakes in Settings makes the bake much faster on heavy scenes.
- Delete Bake-n-Blend needs the bake's attribute selected in the channel box.
