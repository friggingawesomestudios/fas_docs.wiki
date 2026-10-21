
Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. The caches are versioned, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, set the Directory, load your geo (and cameras), and press **Export Without Normals** (and **Export Cameras**).
2. In a new scene, pick that version from the list and press **Import Geo** and **Import Cameras**.
3. Polish, then press **Export Without Normals** again to save it as a new version.
4. Back in the anim scene, pick the polished version and press **Attach To Anim** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

## Directory and Versions

| Control | Description |
| --- | --- |
| Directory | The folder that gets filled with polish caches. Paths with spaces don't work. |
| Reset | Sets it to a `polish` folder next to the current scene file. |
| Browse | Picks a folder. If it isn't named `polish`, a `polish` folder is added inside it. |
| Suffix | When exporting to New Version, added to the end of the new version's folder name. IE: `hands` makes `002_polish_hands`. |
| Version list | The polish versions in the Directory. **New Version** creates the next numbered version on export. Hover over a version to see when it was exported, its frame range, whether it has normals, how many meshes it has, and which scene and Maya version it came from. |
| Refresh Data | Reloads the fields from the current scene and rescans the versions. |

The Directory, Geo/Grp, Cameras, and Suffix fields are saved in the scene on a hidden `animPolish_cache_Data` node, so they come back when the scene is opened.

## Geometry

| Control | Description |
| --- | --- |
| Geo/Grp | The geometry, or parent groups of geometry, that gets cached. **Load** puts the selection in the field. |
| Export Without Normals (High FPS, For Working) | Exports Alembic caches of the loaded geo into the chosen version, without normals, so they play back fast. Exporting into an existing version overwrites it, after a confirmation. |
| Export With Normals (Low FPS, For Final) | The same, with normals, so hard edges come through. Use it when the cache itself is the final geo. It plays back slower, so stick with Export Without Normals while working. |
| Import Geo | Imports the cached geo from the chosen version. |
| Swap Version | Switches the selected `_Abc_Ctrl` to the version picked in the list, keeping any sculpts, blendShapes, and shaders on it. Meshes only in the new version get added, and meshes missing from it stop moving. Stops if a mesh has a different vertex count in the new version. |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. |
| Shader Management | What shaders imported geo gets. See below. |

Meshes hidden for the whole frame range are skipped on export.

Each version is a folder with `geometry.abc`, plus the hard edges, shader assignments, and export info saved beside it. For the sake of performance, normals are saved in a file next to the cache instead of in it, and imported caches use standard Maya normals. Export With Normals puts the saved normals back on for the export, then takes them off your live scene again.

Imported geo is parented under a control named for the version, IE: `_001_polish_Abc_Ctrl`, inside `anipol_Abc_Ctrl_Grp`. The control's Node State pauses the cache when it's set to Has No Effect.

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

## Attaching

| Control | Description |
| --- | --- |
| Attach To Anim | For the selected `_Abc_Ctrl` nodes, or all of them if nothing is selected, blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. The control is hidden, and gets an `envelope` attribute that blends the whole version on and off. |
| Attach To Imported | With 2 `_Abc_Ctrl` nodes selected in the outliner, blends the first onto the second the same way. |
| Delete From Scene | Deletes the selected `_Abc_Ctrl` nodes, their caches, and the blendShapes they drive. |

Attach To Anim finds the original geo by the name it had when it was exported, so run it in the scene the caches came from, with the rigs loaded.

## Extra Tips

- Every export writes every mesh in the Geo/Grp field, so after a polish pass the field is usually the imported `_Abc_Ctrl` nodes, which Import Geo fills in for you.
- Swap Version keeps everything built on top of the cache, since Maya can't repath an Alembic cache by itself.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
- Delete From Scene needs the `_Abc_Ctrl` node selected in the outliner.
