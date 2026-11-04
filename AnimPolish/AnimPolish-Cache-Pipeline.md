
Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. Each character or prop is an asset with its own versions, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, set the Directory, press **Add** to make an asset, select its geo, and press **Load**. Then press **Export Cache** (and **Export Cameras**).
2. In a new scene, set the same Directory, pick the asset and that version in Exported Caches, and press **Import Cache** (and **Import Cameras**).
3. Polish, then press **Export Cache** again to save it as a new version.
4. Back in the anim scene, pick the polished version, press **Import Cache**, then press **Attach To Anim** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

## Directory and Assets

These sit at the top of Cache Pipeline.

| Control | Description |
| --- | --- |
| Directory | The folder that gets filled with polish caches. Each asset gets its own folder in it. Paths with spaces don't work. |
| Default | Sets it to an `ApCaches` folder at the top of the Scene Data path from [Settings](AnimPolish-Settings-and-Menus), so the anim and polish scenes share it. By default that's an `animPolish` folder next to the scene. |
| Browse | Picks a folder. If it isn't named `ApCaches` and doesn't already hold caches, an `ApCaches` folder inside it gets used. |
| Asset | The asset to work on. Export Cache, Exported Caches, and Scene Caches all use the one picked here. **(Unsorted)** holds versions from before assets, which can be imported and swapped but not exported to. If the scene's asset isn't in the Directory, it shows as **(Missing)**, so nothing gets exported to another asset by accident. |
| Add | Adds a new asset to the Directory and picks it. Names can only have letters, numbers, and underscores, and can't start with a number. |
| Geo/Grp | The geometry, or parent groups, the picked asset caches. **Load** sets it from the selection, and asks first if that changes what it cached before. |
| Refresh Data | Reloads the fields from the current scene and rescans the assets and both lists. With Script Jobs on in Settings, the lists also follow the scene by themselves. |

After the first Load, Export Cache finds the asset's geo on its own:

- In an anim scene, it looks for the saved Geo/Grp. A rig loaded again under another namespace, or moved under another group, still counts. A copy of the same rig that belongs to another asset doesn't. If two copies match, it stops and asks you to select the right one and press Load.
- In a polish scene, it exports the asset's cache instead, so Geo/Grp doesn't need setting there. If the scene has more than one cache of that asset, pick the one to export in Scene Caches.

Each asset is a folder with an `asset.json` saying what it caches, and its numbered versions next to it. Exported meshes carry the asset's name too.

The sub-sections below start closed.

## Export & Import

| Control | Description |
| --- | --- |
| Custom Cache Name | When exporting to New Version, added to the new version's name. IE: `hands` on the asset `hero` makes the version `hero_hands_002`, and its group `hero_hands_002_ApCache` when imported. Without one, it's just `hero_002`. Letters, numbers, and underscores only, and it can't start with a number. |
| Export Cache | Exports Alembic caches of the picked asset into the version picked in Exported Caches. Exporting into an existing version overwrites it, after a confirmation. It's only overwritten if its meshes are the same as before (none added, left out, put in another order, or moving where they didn't before), since saved scenes reading a version are wired to its meshes in order, and would get them mixed up. Otherwise, export a New Version. A version the scene is reading can't be overwritten. |
| Export Normals | Also writes `geometry_normals.abc`, with normals baked in, for renders or other software that reads the cache directly. AnimPolish doesn't need it. Exporting takes longer, up to about 3 times as long. |
| Export Subframes | Also saves each mesh a quarter frame before and after every frame, for motion blur in renders. The cache gets about 3 times bigger. |
| Exported Caches list | The picked asset's versions. **New Version** creates the next numbered version on export, and gets picked again after an import, so the next export doesn't overwrite what the scene is reading. Pick a version, then hover over the list to see when it was exported, its frame range and frame rate, whether it has a baked normals file, how many meshes it has, and which scene and Maya version it came from. |
| Import Cache | Imports the cached geo from the chosen version. Shader Mode sets which shaders it gets. |
| Rename Cache | Renames the version picked in Exported Caches. Only its Custom Cache Name part changes, so the asset name and number stay. Caches of it in this scene get renamed too and keep playing, but other scenes using it lose it. It can't be undone, so if this scene reads it, the undo queue gets cleared. Nothing changes if any of its files are open somewhere else, or if a referenced scene reads it. |
| Delete Cache Data | Permanently deletes the version picked in Exported Caches and all of its files, after a confirmation. Other scenes using that version lose it. A version this scene is reading can't be deleted, and nothing gets deleted if any of its files are open somewhere else. If this scene's undo queue still holds its files open, like right after a swap, the undo queue gets cleared. |
| Import Normals (Slower Playback, Accurate Shading) | Puts each mesh's saved hard edges back on when importing, so hard-surface parts shade like the original. Meshes with no hard edges aren't affected. Left off, every edge shades soft, which is usually what you want while polishing. |
| Scene Caches list | The picked asset's caches in this scene. Picking one selects its `_ApCache` node, and selecting that node highlights it in the list. |
| Attach To Anim | For the `_ApCache` nodes selected in Scene Caches or the outliner, or all of the picked asset's caches if nothing is selected, blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. The group is hidden, and gets an `envelope` attribute that blends the whole version on and off. |
| Swap Version | Switches the cache picked in Scene Caches to the version picked in Exported Caches, keeping any sculpts, blendShapes, and shaders on it. Needs a pick in both lists, and only swaps between versions of the same asset. Stops if a mesh's verts changed in the new version, like a different vertex count, or the same count numbered in another order, which would scramble the tools on it. |
| Delete From Scene | Deletes the `_ApCache` nodes selected in Scene Caches or the outliner, their caches, the blendShapes Attach To Anim made from them, and the AnimPolish tools on the cache meshes. Shaders from Shader Mode stay. |

Every export saves each mesh's hard edges next to the cache, so the cache itself stays fast. In a polish scene, the hard edges come from the version the cache came from, so nothing gets captured again. Meshes hidden for the whole frame range are skipped.

Polish exports keep the original hierarchy, so every version of an asset lines up.

Alembic doesn't save motion from an Offset Parent Matrix below the top of the hierarchy, like Transform Jiggle's, so Export Cache warns about those. Bake that motion into their channels first.

Swap Version pairs meshes up by the original geo they came from, so it works even when versions were exported from different groups or under another namespace. Meshes only in the new version get added, and meshes missing from it keep playing their old cache. Meshes that move in one version and stand still in the other follow the new one either way. Tools baked from the old version, like Smear, Subdue, Transform Jiggle, or Wrap To World, don't follow the new one, so Swap Version lists them for a rebake. A cache from a referenced polish scene gets swapped in that scene, not in the scene referencing it.

Imported geo is parented under a group named for the version, IE: `hero_001_ApCache`, or `hero_hands_002_ApCache` with a Custom Cache Name, inside `ApCaches`. The group's Node State pauses the cache when it's set to Has No Effect.

Attach To Anim finds the original geo by the path it had when it was exported, even under another namespace, so run it in the scene the caches came from, with the rigs loaded. Meshes whose verts changed since they were cached, like after a rig update, are skipped and listed, since they would come out scrambled.

## Cameras

| Control | Description |
| --- | --- |
| Cameras | The cameras, or their parent groups, that get cached. **Load** puts the selection in the field, or type their names. |
| Export Cameras | Exports the loaded cameras to the Directory, after a confirmation if they're already there. |
| Import Cameras | Imports the cached cameras. |

Cameras belong to the shot, so they don't need an asset. They're saved as `cameras.ma`, or as `cameras.mb` when the scene is a .mb with data from plugins that aren't loaded, since Maya won't switch file types then.

## Cache Settings

| Control | Description |
| --- | --- |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. |
| Shader Mode | What shaders imported geo gets. See below. |
| Sort Lists | How both lists are ordered, oldest first for the dates. **Date Created** goes by version number in Exported Caches, and by when the cache was imported in Scene Caches. **Date Modified** goes by when the version was last exported, and by when the cache was imported or last swapped. **Alphabetical** goes by the names shown. |
| List Height | How tall both lists are. |
| Use Nice Names | Shows both lists without suffixes and underscores, with a capital starting each word. IE: `hero_hands_002_ApCache` shows as `Hero Hands 002`. |
| Exclude From One-At-A-Time UI Focus | Lets Cache Pipeline's sub-sections stay open together, even with One-At-A-Time UI Focus on in [Settings](AnimPolish-Settings-and-Menus). It's on to start with, and grayed out while that setting is off. |

The Directory, the picked asset, Cameras, and Custom Cache Name are saved in the scene on an `animPolish_cache_Data` node, so they come back when the scene is opened.

Studios can force Export Normals and Export Subframes on for everyone with **Cache Pipeline: Always Export Normals** and **Cache Pipeline: Always Export Subframes** in [Settings](AnimPolish-Settings-and-Menus).

## Shader Mode

Shader assignments get saved with every export, including per face assignments, so any of these works later.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray. |
| Auto-Assign Random Colors | Random colors from [Shader Colors](AnimPolish-Shader-Colors), using its Lambert or Blinn setting. |
| Reassign Textures (Lambert / Blinn) | A lambert or blinn for each material, with its color texture (UDIMs and image sequences are fine) or flat color. Rig driven colors keep their current color. Materials with layered or procedural textures are left gray with a warning. |
| Recreate Network (Experimental) | Copies of the full original shaders, with any rig inputs saved at their current values. |

## Extra Tips

- Swap Version keeps everything built on top of the cache, since Maya can't repath an Alembic cache by itself.
- If the Directory moved, set the new one and swap each cache to the same version. That points it at the new spot.
- Versions with older names, like `002_polish_hands`, still import and swap, and new versions keep counting up from them.
- Caches go by seconds, so keep the anim and polish scenes at the same frame rate. Import Cache warns when they're different.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
- Delete From Scene needs the cache picked in Scene Caches, or its `_ApCache` node selected in the outliner.
