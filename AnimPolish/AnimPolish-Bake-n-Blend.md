
When a scene gets too heavy, this bakes your polished meshes to caches so they play back fast. Each mesh is baked to a geometry cache and its deformers are deleted, or muted if Mute Deformers Instead Of Deleting is on. The cache is blended back on with a `Bake-n-Blend` attribute that can be turned down.

## Basic Use

1. Add meshes to the list. **Add All Polished Meshes** adds everything with AnimPolish deformers or Sticky Mods on it, and **Add Selected Meshes** adds the selection.
2. Set the Frame Range.
3. Save your scene, then press **Bake-n-Blend Loaded Meshes**.

The caches go in the scene's folder in the Scene Data Path (see Settings), so the scene has to be saved first. Running it again on a mesh replaces its old bake.

## What Gets Removed

Every deformer on each baked mesh is deleted, not only the AnimPolish ones, since the cache holds the result of all of them. Referenced deformers, like a referenced rig's skin cluster, can't be deleted, so they're muted instead. A deformer shared with other meshes is only taken off the baked mesh.

Turn on **Mute Deformers Instead Of Deleting** to mute everything instead, so the deformers can be brought back later with **Unmute Deformers**. Deleted deformers don't come back.

## Controls

| Control | Description |
| --- | --- |
| Filter | Only shows meshes with this text in their name. Hidden meshes still get baked. |
| List | The meshes Bake-n-Blend Loaded Meshes will bake. Click them to select them in the scene. The list follows renames and reparenting. |
| Remove / Remove All | Removes the meshes picked in the list, or clears it. |
| Frame Range | The frames that get baked. |
| Remove Meshes From List After Bake | Takes the baked meshes out of the list once the bake finishes. |
| Mute Deformers Instead Of Deleting | Mutes the deformers instead of deleting them, so they can be unmuted later. Referenced deformers always get muted. |
| Unmute Deformers (Selected Meshes) | Unmutes the deformers Bake-n-Blend muted on the selected meshes. The bake stays on until the `Bake-n-Blend` attribute is turned down. |
| Delete Bake-n-Blend | Deletes the bakes selected in the channel box, and unmutes any muted deformers. Deleted deformers don't come back. |

## How It Works

Each mesh gets a clean duplicate in the `anipol_bakeNBlend_Grp` group, inside the hidden `anipol_Grp` group. The rig is stepped through once for all of them, and each duplicate's motion is written to an Alembic (.abc) file, so Cached Playback keeps working with bakes in the scene. Then the deformers are stripped off the originals, and each duplicate is blended onto its original with a blendShape driven by the `Bake-n-Blend` attribute. What got muted is remembered on the mesh, so the Mute Deformer/s shortcut button and the Deformer Overview leave it muted until Unmute Deformers brings it back.

## Extra Tips

- To make changes later, mute instead of deleting, then use Unmute Deformers to get the tools back. Turn the `Bake-n-Blend` attribute down to see them.
- Pause Viewport On Bakes in Settings makes the bake much faster on heavy scenes.
- Delete Bake-n-Blend needs the bake's attribute selected in the channel box.
