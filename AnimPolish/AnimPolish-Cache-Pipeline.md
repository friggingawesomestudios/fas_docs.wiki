
Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. Each character or prop is an asset with its own versions, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, open **Setup**, set the Directory, press **Add** to make an asset, select its geo, and press **Load**. Then press **Export Cache** (and **Export Cameras**).
2. In a new scene, pick the asset in Setup, pick that version in Exported Caches, and press **Import Cache** (and **Import Cameras**).
3. Polish, then press **Export Cache** again to save it as a new version.
4. Back in the anim scene, pick the polished version, press **Import Cache**, then press **Attach To Anim** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

**Refresh Data** at the top reloads the fields from the current scene and rescans the assets and both lists. With Script Jobs on in Settings, the lists also follow the scene by themselves.

Every sub-section starts closed. **Exclude From One-At-A-Time Focus**, at the bottom, lets them stay open together even with One-At-A-Time UI Focus on in [Settings](AnimPolish-Settings-and-Menus). It's on to start with, and grayed out while that setting is off.

## Setup

| Control | Description |
| --- | --- |
| Directory | The folder that gets filled with polish caches. Each asset gets its own folder in it. Paths with spaces don't work. |
| Default | Sets it to a `polish` folder at the top of the Scene Data path from [Settings](AnimPolish-Settings-and-Menus), so the anim and polish scenes share it. By default that's an `animPolish` folder next to the scene. |
| Browse | Picks a folder. If it isn't named `polish`, a `polish` folder is added inside it. |
| Asset | The asset to work on. Export, Exported Caches, and Scene Caches all use the one picked here, and their titles show it. **(Unsorted)** holds versions from before assets, which can be imported and swapped but not exported to. |
| Add | Adds a new asset to the Directory and picks it. Names can only have letters, numbers, and underscores, and can't start with a number. |
| Geo/Grp | The geometry, or parent groups, the picked asset caches. **Load** sets it from the selection, and asks first if that changes what it cached before. |
| Status line | What Export Cache would write right now, or what's missing. |

After the first Load, Export Cache finds the asset's geo on its own:

- In an anim scene, it looks for the saved Geo/Grp. A rig loaded again under another namespace still counts. If two copies match, it stops and asks you to select the right one and press Load.
- In a polish scene, it exports the asset's cache instead, so Geo/Grp doesn't need setting there. If the scene has more than one cache of that asset, pick the one to export in Scene Caches.

Each asset is a folder with an `asset.json` saying what it caches, and its numbered versions next to it. Exported meshes carry the asset's name too.

## Export

| Control | Description |
| --- | --- |
| Custom Cache Name | When exporting to New Version, added to the new version's folder name, and to its group when imported. IE: `hands` on the asset `hero` makes the folder `002_polish_hands` and the group `hero_hands_002_ApCache`. Letters, numbers, and underscores only, and it can't start with a number. |
| Export Cache | Exports Alembic caches of the picked asset into the version picked in Exported Caches. Exporting into an existing version overwrites it, after a confirmation. A version the scene is reading can't be overwritten. |
| Export Normals (Slower Export) | Also writes `geometry_normals.abc`, with normals baked in, for renders or other software that reads the cache directly. AnimPolish doesn't need it. Exporting takes 2 to 3 times as long. |
| Export Subframes | Also saves each mesh a quarter frame before and after every frame, for motion blur in renders. The cache gets about 3 times bigger. |

Every export saves each mesh's hard edges next to the cache, so the cache itself stays fast. In a polish scene, the hard edges come from the version the cache came from, so nothing gets captured again. Meshes hidden for the whole frame range are skipped.

Polish exports keep the original hierarchy, so every version of an asset lines up.

## Exported Caches

| Control | Description |
| --- | --- |
| Exported Caches list | The picked asset's versions. **New Version** creates the next numbered version on export. Hover over a version to see when it was exported, its frame range, whether it has a baked normals file, how many meshes it has, and which scene and Maya version it came from. |
| Import Cache | Imports the cached geo from the chosen version. Shader Mode sets which shaders it gets. |
| Import Normals (Slower Playback, Accurate Shading) | Puts each mesh's saved hard edges back on when importing, so hard-surface parts shade like the original. Meshes with no hard edges aren't affected. Left off, every edge shades soft, which is usually what you want while polishing. |

## Scene Caches

| Control | Description |
| --- | --- |
| Scene Caches list | The picked asset's caches in this scene. Picking one selects its `_ApCache` node, and selecting that node highlights it in the list. |
| Attach To Anim | For the `_ApCache` nodes selected in Scene Caches or the outliner, or all of the picked asset's caches if nothing is selected, blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. The group is hidden, and gets an `envelope` attribute that blends the whole version on and off. |
| Swap Version | Switches the cache picked in Scene Caches to the version picked in Exported Caches, keeping any sculpts, blendShapes, and shaders on it. Needs a pick in both lists, and only swaps between versions of the same asset. Stops if a mesh has a different vertex count in the new version. |
| Delete From Scene | Deletes the `_ApCache` nodes selected in Scene Caches or the outliner, their caches, and the blendShapes they drive. |

Swap Version pairs meshes up by the original geo they came from, so it works even when versions were exported from different groups. Meshes only in the new version get added, and meshes missing from it keep playing their old cache.

Imported geo is parented under a group named for the asset and version, IE: `hero_polish_001_ApCache`, or `hero_hands_002_ApCache` with a Custom Cache Name, inside `ApCaches`. The group's Node State pauses the cache when it's set to Has No Effect.

Attach To Anim finds the original geo by the name it had when it was exported, so run it in the scene the caches came from, with the rigs loaded.

## Cache Settings

| Control | Description |
| --- | --- |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. |
| Shader Mode | What shaders imported geo gets. See below. |
| Sort Lists | How both lists are ordered, oldest first for the dates. **Date Created** goes by version number in Exported Caches, and by when the cache was imported in Scene Caches. **Date Modified** goes by when the version was last exported, and by when the cache was imported or last swapped. **Alphabetical** goes by the names shown. |
| List Height | How tall both lists are. |
| Use Nice Names | Shows both lists without suffixes and underscores, with a capital starting each word. IE: `hero_hands_002_ApCache` shows as `Hero Hands 002`. |

The Directory, the picked asset, Cameras, and Custom Cache Name are saved in the scene on a hidden `animPolish_cache_Data` node, so they come back when the scene is opened.

Studios can force Export Normals and Export Subframes on for everyone with **Cache Pipeline: Always Export Normals** and **Cache Pipeline: Always Export Subframes** in [Settings](AnimPolish-Settings-and-Menus).

## Shader Mode

Shader assignments get saved with every export, including per face assignments, so any of these works later.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray. |
| Auto-Assign Random Colors | Random colors from [Assign Colors](AnimPolish-Assign-Colors), using its Lambert or Blinn setting. |
| Reassign Textures (Lambert / Blinn) | A lambert or blinn for each material, with its color texture (UDIMs and image sequences are fine) or flat color. Rig driven colors keep their current color. Materials with layered or procedural textures are left gray with a warning. |
| Recreate Network (Experimental) | Copies of the full original shaders, with any rig inputs saved at their current values. |

## Cameras

| Control | Description |
| --- | --- |
| Cameras | The cameras, or their parent groups, that get cached. **Load** puts the selection in the field. |
| Export Cameras | Exports the loaded cameras to `cameras.ma` in the Directory, after a confirmation if it's already there. |
| Import Cameras | Imports the cached cameras. |

Cameras belong to the shot, so they don't need an asset.

## Extra Tips

- Swap Version keeps everything built on top of the cache, since Maya can't repath an Alembic cache by itself.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
- Delete From Scene needs the cache picked in Scene Caches, or its `_ApCache` node selected in the outliner.
