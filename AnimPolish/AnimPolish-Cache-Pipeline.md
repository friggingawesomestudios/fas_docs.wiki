<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Path and Assets](#path-and-assets)
  - [Edit Assets Window](#edit-assets-window)
- [Export & Import](#export--import)
  - [Overwriting a Version](#overwriting-a-version)
  - [Version Numbers](#version-numbers)
  - [What Gets Exported](#what-gets-exported)
  - [Imported Caches](#imported-caches)
  - [Attach](#attach)
  - [Swap](#swap)
- [Cameras](#cameras)
- [Settings](#settings)
- [Shader Mode](#shader-mode)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Lets you polish in a separate, lightweight scene with only Alembic caches, instead of the full rigs. Each character or prop is an asset with its own versions, and the polished version is blended back onto the rigs in the anim scene.

## Basic Use

1. In your anim scene, set the Path, press **Edit Assets**, then **Add** to make an asset, select its geo, and press **Load**. Then press **Export** (and **Export Cameras**).
2. In a new scene, set the same Path, choose the asset, select that version in Exported Caches, and press **Import** (and **Import Cameras**).
3. Polish, then press **Export** again to save it as a new version.
4. Back in the anim scene, select the polished version, press **Import**, then press **Attach** to blend it onto your rigs.

Exports use the Animation Range (the full range, not the time slider). Every button can be run in an anim or polish scene.

## Path and Assets

These are at the top of Cache Pipeline.

| Control | Description |
| --- | --- |
| Path | Required. The folder where polish caches are stored. Each asset gets its own folder inside it. It needs to be a full path, without spaces, accents, or `;`. Environment variables like ‘$JOB’ or ‘%SHOW%’ can be used, and are preserved as typed, so the scene still works on other machines. |
| Default (icon next to Path) | Sets the Path to an `apCaches` folder at the top of the Scene Data Path from [Settings](AnimPolish-Settings-and-Menus), so the anim and polish scenes share it. By default, that's the `animPolish` folder next to the scene, so the scene needs to be saved first. **Reset To Default** in the Path field's right-click menu does the same. |
| Browse (icon next to Path) | Sets the Path to a folder you choose with your default OS file browser. A folder that already holds caches or exported cameras is used as is. Otherwise, the Path is set to an `apCaches` folder inside it, under an `animPolish` folder if the folder isn't already in one. |
| Recent Paths (icon next to Path) | Picks one of the last 10 Paths you used, newest first. Paths whose folder is gone are grayed out and marked **(Missing)**. **Clear Recent Paths** at the bottom empties the menu. The list is stored per user, not in the scene. |
| Asset | The asset to work on. Each asset is a folder in the Path with its own versions. Export, Exported Caches, and Caches In Scene all use it. If the scene's asset isn't in the Path folder, it shows as **(Missing)**. |
| Edit Assets | Opens the Edit Assets window. It's the only place an asset's geo is set. |
| Refresh Data | Reloads the fields from the current scene, and rescans the assets and both lists. With Script Jobs on in Settings, the lists update automatically. |

A filled Path is never changed automatically, only by hand. When it's empty, opening a scene fills it with that scene's saved Path, if that folder exists.

### Edit Assets Window

| Control | Description |
| --- | --- |
| Asset | The same menu as Asset in Cache Pipeline. Changing one changes the other. |
| Add (icon next to Asset) | Adds a new asset to the Path folder and makes it the current asset. Letters, numbers, and underscores only, and it can't start with a number. |
| Rename (icon next to Asset) | Renames the current asset, along with its versions and this scene's caches of them, so ‘hero_001’ becomes ‘villain_001’. Other scenes using those versions lose them. This can't be undone, and it clears the undo queue if the scene is reading the asset. |
| Delete (icon next to Asset) | Permanently deletes the current asset's folder and all of its versions, after a confirmation. An asset the current scene is reading can't be deleted. Other scenes using its versions lose them. |
| Geo/Group | The geometry, or parent groups, that the current asset caches. Only needs to be set once, with **Load**, which sets it from the selection. If the asset already has exported versions, add a new asset for different geo, since Swap, Attach, and overwriting need matching meshes. |
| Select | Selects the asset's geo in the scene, even under a different namespace. |

After the first Load, Export finds the asset's geo automatically:

- In an anim scene, it looks for the saved Geo/Group. A rig under a different namespace or parent group still counts. A copy of the same rig that belongs to another asset is ignored. If two copies match, Export stops so you can select the right one and press **Load**.
- In a polish scene, it exports the asset's cache instead, so Geo/Group doesn't need to be set. If the scene has multiple caches of the asset, select the one to export in Caches In Scene.

Each asset is a folder with an `asset.json` that stores what it caches, with its numbered versions next to it. Exported meshes are tagged with the asset's name, so geo tagged with an old name still counts as that asset after a Rename.

The sub-toolbars below are closed by default.

## Export & Import

| Control | Description |
| --- | --- |
| Name | Optional. Added to the name of a New Version on export, so ‘hands’ on the asset ‘hero’ makes the version ‘hero_hands_002’. Without a Name, it's ‘hero_002’. Letters, numbers, and underscores only, and it can't start with a number. |
| Export | Exports an Alembic cache of the current asset. With New Version selected in Exported Caches, it creates the next numbered version. With an existing version selected, it overwrites that version after a confirmation. See [Overwriting a Version](#overwriting-a-version). |
| Exported Caches | Lists the current asset's versions, plus New Version. Select a version and hover over the list to see details such as its export date, frame range, frame rate, mesh count, and source scene. |
| Import | Imports the version selected in Exported Caches. Shader Mode determines which shaders the geo gets. If that version is already in the scene, you name the new copy. |
| Rename (under Exported Caches) | Renames the Name part of the version selected in Exported Caches. The asset name and number are preserved. Caches of it in the current scene are renamed too, but other scenes using that version lose it. This can't be undone. |
| Delete (under Exported Caches) | Permanently deletes the version selected in Exported Caches and all of its files, after a confirmation. A version the current scene is reading, or one with read-only files, can't be deleted. Other scenes using that version lose it. |
| Caches In Scene | Lists the current asset's caches in the scene. Selecting one selects its `_ApCache` node, and selecting the node highlights it in the list. |
| Attach | Blends each cached mesh onto the original geo it was exported from, with a blendShape named like `body_GEO_polished_1_Bs`. Runs on the `_ApCache` nodes selected in Caches In Scene or the outliner, or on all of the current asset's caches if nothing is selected. Attached groups are hidden, and get an `envelope` attribute that blends the whole version on and off. |
| Swap | Switches the cache selected in Caches In Scene to the version selected in Exported Caches. Sculpts, blendShapes, and shaders on it are preserved. Both versions need to be from the same asset, with the same vertex count and order on each mesh. |
| Rename (under Caches In Scene) | Renames the cache selected in Caches In Scene, along with its `_Abc` node. The version it reads keeps its name. A cache in a referenced scene can't be renamed. |
| Delete (under Caches In Scene) | Deletes the `_ApCache` nodes selected in Caches In Scene or the outliner, along with the blendShapes Attach made from them and the AnimPolish deformers on their meshes. Shaders from Shader Mode are preserved. It can be undone until the next Import or Swap. For a cache in a referenced scene, only the blendShapes from Attach are deleted. |

Right-click a row in either list for more options:

- **Exported Caches:** **Explore Folder** opens the version's folder with your default OS file browser, and **Select In Caches In Scene List** selects the caches in the scene that use it.
- **Caches In Scene:** **Select Cache Meshes**, **Select Original Meshes** (the meshes the cache attaches to), **Select Blend Shape Nodes** (the ones Attach made), and **Select In Exported Caches List** (the version it uses).

### Overwriting a Version

Exporting into an existing version only works if the new cache matches what was exported before:

- The same meshes, in the same order, with the same vertex numbering.
- No mesh is animated that was static before.
- The same frame rate, and a frame range that covers the one exported before.
- The version isn't being read by the current scene, and its files aren't read-only.

Otherwise, export a New Version. Scenes that already read a version are connected to its meshes in order, which is why the match is required.

### Version Numbers

New Version always uses a number the asset has never had, so the number of a deleted version isn't reused. After an import, Exported Caches goes back to New Version, so the next export doesn't overwrite the version the scene is reading.

### What Gets Exported

- The original hierarchy is preserved, so every version of an asset lines up.
- Meshes hidden for the whole frame range are skipped. Meshes hidden by LOD Visibility or a drawing override are still exported, since rigs use those to switch between proxy and render geo.
- Each mesh's hard edges are saved next to the cache. Import Normals determines whether they're applied on import.
- A version where nothing moves can't be imported as a cache.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, such as from [Transform Jiggle](AnimPolish-Transform-Jiggle). Bake that motion to the channels before exporting.

### Imported Caches

Imported geo is parented under a group named after the version, like ‘hero_001_ApCache’, or ‘hero_hands_002_ApCache’ with a Name, inside `anipol_caches_Grp`. A second copy of a version that's already in the scene gets the name you give it instead. Setting the group's Node State to Has No Effect pauses the cache.

### Attach

Attach finds the original geo by the path it had on export, even under a different namespace. Run it in the anim scene the caches were exported from, with the rigs loaded. Meshes whose vertex count or order changed since the export, such as after a rig update, are skipped and listed.

If some rig meshes are already attached, you choose once for all of them:

- **Replace Blend Shapes** deletes the old blendShapes from Attach and adds the new ones.
- **Add New Blend Shapes** stacks the new ones on top, and the newest one shows.

### Swap

- Meshes are matched by the original geo they were exported from, so versions exported from different groups or namespaces still swap.
- Meshes that are only in the new version are added. Meshes missing from it keep playing the old cache.
- Deformers baked from the old version, such as Repel, Smear, Subdue, Transform Jiggle, or Glue To World, don't follow the new one. Swap lists them so you can re-bake them.
- A cache can't be swapped to a version that's already in the scene. Import it to get a second copy instead.
- A cache from a referenced polish scene has to be swapped in that scene, not in the scene referencing it.
- A hidden copy of the new version is kept in the `anipol_swapTmp` namespace until the cache is swapped again or deleted, so the swap can be undone.

## Cameras

| Control | Description |
| --- | --- |
| Cameras | Required for Export Cameras. The cameras, or their parent groups, to cache. **Load** fills the field from the selection, or you can type their names. |
| Export Cameras | Exports the loaded cameras to the Path folder, after a confirmation if they're already there. Cameras that are parented, constrained, or driven by the rig are exported as world space copies, keyed on every frame of the Animation Range, with no namespace or parent groups. |
| Import Cameras | Imports the cached cameras. If cameras from an earlier Import Cameras are in the scene, you can replace them or add a second set. Replacing deletes those cameras, their keys, and their image planes. |

Cameras belong to the shot, so they don't need an asset. They're saved as `cameras.ma`, or as `cameras.mb` if the scene is a .mb with data from plugins that aren't loaded.

## Settings

These are in the Settings sub-toolbar of Cache Pipeline, not in the AnimPolish Settings window.

| Control | Description |
| --- | --- |
| Adjust Frame Range On Import | Matches the frame range to the cache when importing or swapping. With it off, the current frame and frame range are not changed. |
| Export Normals | Also writes `geometry_normals.abc`, with normals baked in, for renders or other software that reads the cache directly. AnimPolish doesn't need it. Exporting takes longer. |
| Import Normals (Accurate Shading) | Restores each mesh's saved hard edges on import or swap, so hard-surface parts shade like the original. Playback gets a little slower. With it off, every edge shades soft, which is usually preferable while polishing. |
| Use Subframes | Also exports subframes, for motion blur in renders. **Per Frame** sets how many go between each frame, from 1 to 9: 1 adds one halfway, and 3 adds one every quarter frame. Caches get bigger and take longer to export. |
| Shader Mode | Determines which shaders imported and swapped caches get. See [Shader Mode](#shader-mode). |
| Sort Lists | The order of both lists. **Date Created** sorts by version number in Exported Caches, and by import time in Caches In Scene. **Date Modified** sorts by the last export in Exported Caches, and by the last import, swap, or rename in Caches In Scene. **Alphabetical** sorts by the names shown. Dates are sorted oldest first. |
| List Height | The height of both lists. |
| Highlight Attached Caches | Shows attached caches in orange in both lists. An exported version counts as attached when a cache in the scene that uses it is attached. |
| Gray Out Muted Caches | Grays out muted caches in both lists. |

Cameras and Name are stored in the scene on an `anipol_cacheData` node in the `anipol_Grp` group, along with the Path and the current asset, so they're restored when the scene is opened. The scene's asset is only restored if the Path matches the scene's saved Path.

Export Normals and Use Subframes can be forced on for all users with **Cache Pipeline: Always Export Normals** and **Cache Pipeline: Always Export Subframes** in [Settings](AnimPolish-Settings-and-Menus).

## Shader Mode

Shader assignments are saved with every export, including per-face assignments, so any mode can be used on a later import.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray shader. |
| Random Colors (Lambert / Blinn) | Assigns random colors from [Shader Colors](AnimPolish-Shader-Colors), as Lambert or Blinn shaders. |
| Reassign Textures (Lambert / Blinn) | Creates a Lambert or Blinn for each material, with its color texture or flat color. UDIMs and image sequences are supported. Rig-driven colors use their current value. Materials with layered or procedural textures are left gray. |

## Extra Tips

- To update a cache to another version, use Swap. Maya can't repath an Alembic cache on its own.
- If the Path folder was moved, set the new Path and swap each cache to the same version to relink it.
- Caches are stored in seconds, so keep the anim and polish scenes at the same frame rate.
- Scenes in other units, such as meters or inches, are supported.
- Pause Viewport On Bakes in Settings also speeds up Alembic exports.
