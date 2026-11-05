
Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. Each character or prop is an asset with its own versions, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, set the Path, press **Edit Assets**, then **Add** to make an asset, select its geo, and press **Load**. Then press **Export** (and **Export Cameras**).
2. In a new scene, set the same Path, pick the asset and that version in Exported Caches, and press **Import** (and **Import Cameras**).
3. Polish, then press **Export** again to save it as a new version.
4. Back in the anim scene, pick the polished version, press **Import**, then press **Attach** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

## Path and Assets

These sit at the top of Cache Pipeline.

| Control | Description |
| --- | --- |
| Path | The folder that gets filled with polish caches. Each asset gets its own folder in it. It needs to be a full path, without spaces, accents, or `;`. Environment variables like `$JOB` or `%SHOW%` work, and stay in the field as typed, so the scene still works on other machines. Quotes from a pasted Copy As Path get removed. |
| Default (icon next to Path) | Sets it to an `apCaches` folder at the top of the Scene Data path from [Settings](AnimPolish-Settings-and-Menus), so the anim and polish scenes share it. By default that's the `animPolish` folder next to the scene. If the Scene Data path has no `animPolish` folder, one gets added for it. Older `ApCaches` folders keep working. |
| Browse (icon next to Path) | Picks a folder. A folder that already holds caches or exported cameras is used as it is. Otherwise, an `apCaches` folder inside it gets used, in an `animPolish` folder unless the picked folder is already in one. |
| Asset | The asset to work on. Export, Exported Caches, and Caches In Scene all use the one picked here. **(Unsorted)** holds versions from before assets, which can be imported and swapped but not exported to. If the scene's asset isn't in the Path folder, it shows as **(Missing)**, so nothing gets exported to another asset by accident. |
| Edit Assets | Opens the Edit Assets window, the only place an asset's geo gets set (see below). |
| Refresh Data | Reloads the fields from the current scene and rescans the assets and both lists. With Script Jobs on in Settings, the lists also follow the scene by themselves. |

### Edit Assets window

| Control | Description |
| --- | --- |
| Asset | The same assets as the main Asset menu. Picking one here picks it there too. |
| Add | Adds a new asset to the Path folder and picks it. Names can only have letters, numbers, and underscores, and can't start with a number. Windows device names like CON or NUL aren't allowed. |
| Rename | Renames the picked asset. Its versions named after it get the new name too, like `hero_001` becoming `villain_001`, and so do this scene's caches of them. Other scenes using those versions lose them. Geo tagged with the old name still counts as this asset, so older anim scenes keep exporting and attaching. It can't be undone, so if this scene reads it, the undo queue gets cleared. |
| Geo/Group | The geometry, or parent groups, the picked asset caches. **Load** sets it from the selection, and asks first if that changes what it cached before. If the asset already has exported versions, it warns that different geo may not line up with them, since Swap, Attach, and overwriting only work when the meshes match. For different geo, add a new asset instead. |
| Select | Selects the asset's geo in this scene, even under another namespace, and says which parts aren't in the scene. |

After the first Load, Export finds the asset's geo on its own:

- In an anim scene, it looks for the saved Geo/Group. A rig loaded again under another namespace, or moved under another group, still counts. A copy of the same rig that belongs to another asset doesn't. If two copies match, it stops and asks you to select the right one and press Load.
- In a polish scene, it exports the asset's cache instead, so Geo/Group doesn't need setting there. If the scene has more than one cache of that asset, pick the one to export in Caches In Scene.

Each asset is a folder with an `asset.json` saying what it caches, and its numbered versions next to it. Exported meshes carry the asset's name too.

The sub-sections below start closed.

## Export & Import

| Control | Description |
| --- | --- |
| Name | When exporting to New Version, added to the new version's name. IE: `hands` on the asset `hero` makes the version `hero_hands_002`, and its group `hero_hands_002_ApCache` when imported. Without one, it's just `hero_002`. Letters, numbers, and underscores only, and it can't start with a number. |
| Export | Next to Name. Exports Alembic caches of the picked asset into the version picked in Exported Caches. Exporting into an existing version overwrites it, after a confirmation. It's only overwritten if its meshes are the same as before (none added, left out, put in another order, renumbered, or moving where they didn't before), and its frame rate and frame range still match, since saved scenes reading a version are wired to its meshes in order, and would get them mixed up. Either every file in the version gets replaced or none do, so a file held open by another program can't leave it half overwritten. Otherwise, export a New Version. A version the scene is reading, or one with read-only files, can't be overwritten. Overwriting needs PyAlembic, which comes with Maya, to compare the meshes. |
| Exported Caches list | The picked asset's versions. **New Version** creates the next numbered version on export, using a number the asset has never had, so a deleted version's number isn't used again and two people exporting at once get different numbers. It gets picked again after an import, so the next export doesn't overwrite what the scene is reading. Pick a version, then hover over the list to see when it was exported, its frame range and frame rate, whether it has a baked normals file, how many meshes it has, and which scene and Maya version it came from. |
| Import | Imports the cached geo from the chosen version. Shader Mode sets which shaders it gets. With Adjust Frame Range On Import off, the current frame and frame range stay as they are. A version where nothing moves can't be imported as a cache, and Export warns about that. |
| Rename | Renames the version picked in Exported Caches. Only its Name part changes, so the asset name and number stay. Caches of it in this scene get renamed too and keep playing, but other scenes using it lose it. It can't be undone, so if this scene reads it, the undo queue gets cleared. Nothing changes if any of its files are open somewhere else, or if a referenced scene reads it. |
| Delete (under Exported Caches) | Permanently deletes the version picked in Exported Caches and all of its files, after a confirmation. Other scenes using that version lose it. A version this scene is reading can't be deleted, and neither can one with read-only files, such as ones checked in to version control. Nothing gets deleted if any of its files are open somewhere else. If this scene's undo queue may still hold its files open, like right after a swap, it asks to clear the undo queue first. Its number isn't used again, so to replace a take in place, overwrite it instead. |
| Caches In Scene list | The picked asset's caches in this scene. Picking one selects its `_ApCache` node, and selecting that node highlights it in the list. |
| Attach | For the `_ApCache` nodes selected in Caches In Scene or the outliner, or all of the picked asset's caches if nothing is selected, blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. Groups that got blendShapes are hidden, and get an `envelope` attribute that blends the whole version on and off. If nothing could be attached, like when the cache file is missing or no rig is loaded, it says why in the Script Editor and leaves the group as it is. |
| Swap | Switches the cache picked in Caches In Scene to the version picked in Exported Caches, keeping any sculpts, blendShapes, and shaders on it. Needs a pick in both lists, and only swaps between versions of the same asset. Stops if a mesh's verts changed in the new version, like a different vertex count, or the same count numbered in another order, which would scramble the tools on it. Also stops if channels it needs to hook up are locked, before anything changes. A hidden copy of the new version stays in an `anipol_swapTmp` namespace until the cache is swapped again or deleted, so the swap can be undone safely. |
| Delete (under Caches In Scene) | Deletes the `_ApCache` nodes selected in Caches In Scene or the outliner, their caches, the blendShapes Attach made from them, and the AnimPolish tools on the cache meshes. That includes a Sticky Mod made on one of the meshes that also deforms other meshes, and Wrap To Mesh on other caches' meshes that wrap to them. Shaders from Shader Mode stay. It can be undone until the next Import or Swap, which clears the undo queue first, since undoing back past it after another import can crash Maya. A cache in a referenced scene can't be deleted, so only the blendShapes Attach made from it get deleted. |

Every export saves each mesh's hard edges next to the cache, so the cache itself stays fast. In a polish scene, the hard edges come from the version the cache came from, so nothing gets captured again. Meshes hidden for the whole frame range are skipped. Meshes hidden by LOD Visibility or a drawing override still get exported, since rigs use those to switch between proxy and render geo. An Animation Range that doesn't start and end on whole frames gets rounded out to whole frames, with a warning.

Polish exports keep the original hierarchy, so every version of an asset lines up.

Alembic doesn't save motion from an Offset Parent Matrix below the top of the hierarchy, like Transform Jiggle's, so Export warns about those. Bake that motion into their channels first.

Swap pairs meshes up by the original geo they came from, so it works even when versions were exported from different groups or under another namespace. Meshes only in the new version get added, and meshes missing from it keep playing their old cache. Meshes that move in one version and stand still in the other follow the new one either way. Tools baked from the old version, like Smear, Subdue, Transform Jiggle, or Wrap To World, don't follow the new one, so Swap lists them for a rebake. A cache from a referenced polish scene gets swapped in that scene, not in the scene referencing it.

Imported geo is parented under a group named for the version, IE: `hero_001_ApCache`, or `hero_hands_002_ApCache` with a Name, inside `anipol_caches_Grp`. The group's Node State pauses the cache when it's set to Has No Effect.

Attach finds the original geo by the path it had when it was exported, even under another namespace, so run it in the scene the caches came from, with the rigs loaded. Meshes whose verts changed since they were cached, like after a rig update, are skipped and listed, since they would come out scrambled.

## Cameras

| Control | Description |
| --- | --- |
| Cameras | The cameras, or their parent groups, that get cached. **Load** puts the selection in the field, or type their names. |
| Export Cameras | Exports the loaded cameras to the Path folder, after a confirmation if they're already there. Cameras that are parented, constrained, or driven by the rig are saved as world space copies keyed on every frame of the Animation Range, so the rig doesn't come along. Those copies have no namespace or parent groups. |
| Import Cameras | Imports the cached cameras. If cameras from an earlier Import Cameras are in the scene, it asks whether to replace them or add a second set. Replace deletes those cameras, their keys, and their image planes. Warns if they were exported at another frame rate. |

Cameras belong to the shot, so they don't need an asset. They're saved as `cameras.ma`, or as `cameras.mb` when the scene is a .mb with data from plugins that aren't loaded, since Maya won't switch file types then.

## Cache Pipeline Settings

| Control | Description |
| --- | --- |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. |
| Export Normals | Also writes `geometry_normals.abc`, with normals baked in, for renders or other software that reads the cache directly. AnimPolish doesn't need it. Exporting takes longer, up to about 3 times as long. |
| Export Subframes | Also saves each mesh a quarter frame before and after every frame, for motion blur in renders. The cache gets about 3 times bigger. |
| Import Normals (Slower Playback, Accurate Shading) | Puts each mesh's saved hard edges back on when importing, so hard-surface parts shade like the original. Meshes with no hard edges aren't affected. Left off, every edge shades soft, which is usually what you want while polishing. |
| Shader Mode | What shaders imported geo gets. See below. |
| Sort Lists | How both lists are ordered, oldest first for the dates. **Date Created** goes by version number in Exported Caches, and by when the cache was imported in Caches In Scene. **Date Modified** goes by when the version was last exported, and by when the cache was imported or last swapped. **Alphabetical** goes by the names shown. |
| List Height | How tall both lists are. |
| Use Nice Names | Shows both lists without suffixes and underscores, with a capital starting each word. IE: `hero_hands_002_ApCache` shows as `Hero Hands 002`. |

The Path, the picked asset, Cameras, and Name are saved in the scene on an `anipol_cacheData` node in the hidden `anipol_Grp` group, so they come back when the scene is opened.

Export Normals and Export Subframes can be forced on for everyone with **Cache Pipeline: Always Export Normals** and **Cache Pipeline: Always Export Subframes** in [Settings](AnimPolish-Settings-and-Menus).

## Shader Mode

Shader assignments get saved with every export, including per face assignments, so any of these works later.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray. |
| Auto-Assign Random Colors | Random colors from [Shader Colors](AnimPolish-Shader-Colors), using its Lambert or Blinn setting. |
| Reassign Textures (Lambert / Blinn) | A lambert or blinn for each material, with its color texture (UDIMs and image sequences are fine) or flat color. Rig driven colors keep their current color. Materials with layered or procedural textures are left gray with a warning. |
| Recreate Network (Experimental) | Copies of the full original shaders, with any rig inputs saved at their current values. |

## Extra Tips

- Swap keeps everything built on top of the cache, since Maya can't repath an Alembic cache by itself.
- If the Path folder moved, set the new Path and swap each cache to the same version. That points it at the new spot.
- Versions with older names, like `002_polish_hands`, still import and swap, and new versions keep counting up from them.
- Caches go by seconds, so keep the anim and polish scenes at the same frame rate. Import warns when they're different. 29.97 and 29.97 drop frame count as the same rate.
- Scenes in meters or inches work too. Caches always import in the right place.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
- Delete under Caches In Scene needs the cache picked in that list, or its `_ApCache` node selected in the outliner.
