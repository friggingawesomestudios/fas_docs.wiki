
Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. The caches are versioned, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, set the Directory in Cache Settings, load your geo (and cameras), and press **Export Without Normals** (and **Export Cameras**).
2. In a new scene, pick that version in Stored Caches and press **Import Cache** and **Import Cameras**.
3. Polish, then press **Export Without Normals** again to save it as a new version.
4. Back in the anim scene, pick the polished version, press **Import Cache**, then press **Attach To Anim** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

**Refresh Data** at the top reloads the fields from the current scene and rescans both lists. With Script Jobs on in Settings, the lists also follow the scene by themselves.

## Stored Caches

| Control | Description |
| --- | --- |
| Custom Name | When exporting to New Version, added to the new version's folder name, and to its group when imported. IE: `hands` makes the folder `002_polish_hands` and the group `hands_002_ApCache`. Letters, numbers, and underscores only, and it can't start with a number. |
| Geo/Grp | The geometry, or parent groups of geometry, that gets cached. **Load** puts the selection in the field. |
| Stored Caches list | The polish versions in the Directory. **New Version** creates the next numbered version on export. Hover over a version to see when it was exported, its frame range, whether it has normals, how many meshes it has, and which scene and Maya version it came from. |
| Export Without Normals (High FPS, For Working) | Exports Alembic caches of the loaded geo into the chosen version, without normals, so they play back fast. Exporting into an existing version overwrites it, after a confirmation. |
| Export With Normals (Low FPS, For Final) | The same, with normals, so hard edges come through. Use it when the cache itself is the final geo. It plays back slower, so stick with Export Without Normals while working. |
| Import Cache | Imports the cached geo from the chosen version. |

Meshes hidden for the whole frame range are skipped on export.

Each version is a folder with `geometry.abc`, plus the hard edges, shader assignments, and export info saved beside it. For the sake of performance, normals are saved in a file next to the cache instead of in it, and imported caches use standard Maya normals. Export With Normals puts the saved normals back on for the export, then takes them off your live scene again.

## Scene Caches

| Control | Description |
| --- | --- |
| Scene Caches list | The caches imported into this scene. Picking one selects its `_ApCache` node, and selecting that node highlights it in the list. |
| Attach To Anim | For the `_ApCache` nodes selected in Scene Caches or the outliner, or all of them if nothing is selected, blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. The group is hidden, and gets an `envelope` attribute that blends the whole version on and off. |
| Swap Version | Switches the cache picked in Scene Caches to the version picked in Stored Caches, keeping any sculpts, blendShapes, and shaders on it. Needs a pick in both lists. Meshes only in the new version get added, and meshes missing from it stop moving. Stops if a mesh has a different vertex count in the new version. |
| Delete From Scene | Deletes the `_ApCache` nodes selected in Scene Caches or the outliner, their caches, and the blendShapes they drive. |

Imported geo is parented under a group named for the version, IE: `polish_001_ApCache`, or `hands_002_ApCache` with a Custom Name, inside `ApCaches`. The group's Node State pauses the cache when it's set to Has No Effect.

Attach To Anim finds the original geo by the name it had when it was exported, so run it in the scene the caches came from, with the rigs loaded.

## Cache Settings

| Control | Description |
| --- | --- |
| Directory | The folder that gets filled with polish caches. Paths with spaces don't work. |
| Default | Sets it to a `polish` folder next to the current scene file. |
| Browse | Picks a folder. If it isn't named `polish`, a `polish` folder is added inside it. |
| Export Subframes | Also saves each mesh a quarter frame before and after every frame, for motion blur in renders. |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. |
| Shader Management | What shaders imported geo gets. See below. |

The Directory, Geo/Grp, Cameras, and Custom Name fields are saved in the scene on a hidden `animPolish_cache_Data` node, so they come back when the scene is opened.

## Shader Management

Shader assignments get saved with every export, including per face assignments, so any of these works later.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray. |
| Auto-Assign Random Colors | Random colors from [Assign Colors](AnimPolish-Assign-Colors), using its Lambert or Blinn setting. |
| Reassign Textures (Lambert / Blinn) | A lambert or blinn for each material, with its color texture (UDIMs and image sequences are fine) or flat color. Rig driven colors keep their current color. Materials with layered or procedural textures are left gray with a warning. |
| Recreate Shader Networks (Experimental) | Copies of the full original shaders, with any rig inputs saved at their current values. |

## Cameras

| Control | Description |
| --- | --- |
| Cameras | The cameras, or their parent groups, that get cached. **Load** puts the selection in the field. |
| Export Cameras | Exports the loaded cameras to `cameras.ma` in the Directory, after a confirmation if it's already there. |
| Import Cameras | Imports the cached cameras. |

## Extra Tips

- Every export writes every mesh in the Geo/Grp field, so after a polish pass the field is usually the imported `_ApCache` nodes, which Import Cache fills in for you.
- Swap Version keeps everything built on top of the cache, since Maya can't repath an Alembic cache by itself.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
- Delete From Scene needs the cache picked in Scene Caches, or its `_ApCache` node selected in the outliner.
