<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Path and Assets](#path-and-assets)
    - [Edit Assets Window](#edit-assets-window)
  - [Export & Import](#export--import)
    - [Overwriting a Version](#overwriting-a-version)
    - [What Gets Exported](#what-gets-exported)
    - [Attach](#attach)
    - [Swap](#swap)
  - [Cameras](#cameras)
  - [Settings](#settings)
    - [Shader Mode](#shader-mode)
<!-- /contents -->

# Overview

Export alembic caches and import into their own lightweight scenes, for a fast polish workflow. Then blend them back into the original meshes/curves, or just ship the final caches if your pipeline supports it.

## Basic Use

1. In your anim scene, set the **Path**, add an Asset (a group of meshes to cache together) with **Edit Assets**, and press **Export**.
2. In a new scene, make sure the **Path** is still accurate (see the **Recent Paths** button if needed), select that version in **Exported Caches**, and press **Import**.
3. Polish to your liking, then press **Export** to save it as a new version.
4. Back in the anim scene, import the polished version and press **Attach** to apply it onto your original meshes as world space blend shapes.

## Extra Tips

- **Export Cameras** and **Import Cameras** bring the shot cameras along to your cached work scenes.
- To redo a version, select it in **Exported Caches** and export again to overwrite it.
- **Swap** changes a cache to another version of the same Asset, and keeps everything built on top of it, such as sculpts.
- Keep the anim and polish scenes at the same frame rate.

# Technical Documentation

**API:** [Cache Flow API](AnimPolish-API-Cache-Flow)

Caches hold meshes and Nurbs Curves, and exports use the Animation Range, not the time slider range. Scenes in other units, such as meters or inches, are supported.

## Path and Assets

| Control | Description |
| --- | --- |
| Path | The folder where caches are stored. Each Asset gets its own folder inside it. It needs a full path without spaces, accents, or `;`, and environment variables like ‘$JOB’ or ‘%SHOW%’ are preserved as typed. |
| Default (icon next to Path) | Sets the Path to an ‘apCaches’ folder in the Scene Data Path from [Settings](AnimPolish-Settings). By default, it will live next to this Maya scene, so save the scene first. **Reset To Default** in the Path field's right-click menu does the same. |
| Browse (icon next to Path) | Selects a folder for the Path with your default OS file browser. A folder that already holds caches or cameras is used as is. Otherwise, an ‘apCaches’ folder inside it is used. |
| Recent Paths (icon next to Path) | The last 10 Paths you used, newest first. Missing folders are greyed out. **Clear Recent Paths** empties the menu. |
| Asset | The Asset, or combination of meshes, to cache together. Each Asset is a folder in the Path with its own versions. An Asset that isn't in the Path folder shows as ‘(Missing)’. |
| Edit Assets | Opens the Edit Assets window. |
| Refresh Data | Reloads the fields from the current scene, and rescans the Assets and both lists. |

A filled Path is never changed automatically. When it's empty, opening a scene fills it with that scene's saved Path, if that folder exists. The Path, Asset, Name, and Cameras are stored on `anipol_Grp|anipol_cacheData` in the scene.

### Edit Assets Window

| Control | Description |
| --- | --- |
| Asset | The same menu as Asset in Cache Flow. |
| Add (icon next to Asset) | Adds a new Asset to the Path. Names can only have letters, numbers, and underscores, and can't start with a number. |
| Rename (icon next to Asset) | Renames the current Asset and its versions, along with this scene's caches of them, so ‘hero_001’ becomes ‘villain_001’. This can't be undone, and other scenes using them will lose them. |
| Delete (icon next to Asset) | Deletes the current Asset and all of its versions. This can't be undone, and other scenes using them will lose them. An Asset the current scene is reading can't be deleted. |
| Geo/Group | The geometry, or parent groups, that the current Asset caches. Only needs to be set once with **Load**. For different geo, add a new Asset, since Swap, Attach, and overwriting need matching meshes. |
| Select | Selects the geo the current Asset caches, even under a different namespace. |

Each Asset folder has an `asset.json` that stores its Geo/Group. Export finds that geo again under a different namespace or parent group, but skips a copy that belongs to another Asset. In a polish scene, Export writes the Asset's cache instead, so Geo/Group isn't needed there. With multiple caches of the Asset in the scene, select the one to export in Caches In Scene.

## Export & Import

| Control | Description |
| --- | --- |
| Name | Added to the name of a New Version on export, so ‘hands’ on the Asset ‘hero’ makes ‘hero_hands_002’. Without a Name, it's ‘hero_002’. |
| Export | Exports an alembic cache of the current Asset. If an existing cache is selected in Exported Caches, it overwrites it (see [Overwriting a Version](#overwriting-a-version)). New Version always uses a number the Asset has never had. |
| Exported Caches | The exported versions of the current Asset, plus New Version. Hover over the list to see the selected version's export info: name, Date, Frames, Meshes, Maya Version, and Source Scene. |
| Import | Imports the cached geo from the version selected in Exported Caches, as a group named like ‘hero_001_ApCache’ inside `anipol_caches_Grp`. If that version is already in the scene, you name the new copy. |
| Rename (under Exported Caches) | Renames the version selected in Exported Caches. Only the Name part changes, and this scene's caches of it are renamed too. This can't be undone, and other scenes using it will lose it. |
| Delete (under Exported Caches) | Deletes the version selected in Exported Caches and all of its files. This can't be undone. A version the current scene is reading can't be deleted. |
| Caches In Scene | The current Asset's caches in this scene. Selecting one selects its ‘_ApCache’ node. Hover over the list to see the selected cache's export info. |
| Attach | Blends the caches selected in Caches In Scene onto their original geo/curves with blend shapes. If none are selected, it runs on all of the current Asset's caches. See [Attach](#attach). |
| Swap | Swaps the cache selected in Caches In Scene to the version selected in Exported Caches. See [Swap](#swap). |
| Rename (under Caches In Scene) | Renames the cache selected in Caches In Scene, along with its `_Abc` node. The version it reads keeps its name. |
| Delete (under Caches In Scene) | Deletes the caches selected in Caches In Scene, along with the blend shapes Attach made from them and the AnimPolish deformers on their meshes. Glues from other caches onto these meshes are removed too. A cache from a referenced polish scene only gets detached. It can be undone until the next Import or Swap. |

The Caches In Scene buttons act on what's selected in the list, not the scene selection. Right-click a row in either list for more options:

- **Exported Caches:** **Explore Folder**, **Select In Caches In Scene List**, and **Open Source Scene**.
- **Caches In Scene:** **Select Cache Meshes**, **Select Original Meshes**, **Select Blend Shape Nodes**, **Select In Exported Caches List**, and **Open Source Scene**.

**Open Source Scene** opens the Maya scene that version was exported from, after asking to save the current one.

### Overwriting a Version

Overwriting only works if the new cache matches the old one, since scenes reading a version are connected to its meshes in order:

- The same meshes and curves, in the same order, with the same vertex numbering.
- The same frame rate, and a frame range that covers the old one.
- The version isn't being read by the current scene, and its files aren't read-only.
- Maya's PyAlembic module is available, to check the meshes.

Otherwise, export a New Version.

### What Gets Exported

- The original hierarchy, so every version of an Asset lines up.
- Each mesh's hard edges and shader assignments, saved next to `geometry.abc`. Curves have neither.
- Meshes hidden for the whole frame range are skipped. Meshes hidden by LOD Visibility or a drawing override are still exported, since rigs use those to switch between proxy and render geo.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, such as from [Whiplash](AnimPolish-Whiplash). Bake that motion to the channels before exporting.
- If nothing moves over the frame range, the version can't be imported or swapped to as a cache, but other programs can still read it.

### Attach

Attach finds the original geo by its path on export, even under a different namespace, so run it in the anim scene with the rigs loaded. Blend shapes are named like `body_GEO_polished_1_Bs`, attached groups are hidden, and each group gets an `envelope` attribute that blends the whole version on and off. Meshes whose vertex count or order changed since the export, such as after a rig update, are skipped and listed.

If some original meshes are already attached, you choose once for all of them: **Replace Blend Shapes** deletes the old ones, and **Add New Blend Shapes** stacks the new ones on top.

### Swap

- Both versions need to be from the same Asset, with the same vertex count and order on each mesh or curve. A version that's already in the scene can't be swapped to.
- Meshes only in the new version are added. Meshes missing from it keep playing the old cache.
- A mesh that's in a different group in the new version stays in its old group, so its motion could be off. Swap lists these meshes.
- Tools baked from the old version, such as Repel, Smear, Subdue, Whiplash, or Glue To World, don't follow the new one. Swap lists them so you can re-bake or remake them.
- A cache from a referenced polish scene has to be swapped in that scene.
- A hidden copy of the new version stays in the `anipol_swapTmp` namespace, so the swap can be undone.

## Cameras

| Control | Description |
| --- | --- |
| Cameras | The cameras, or their parent groups, that get cached. **Load** loads the selected cameras or parent groups into the field. |
| Export Cameras | Exports the loaded cameras. Cameras driven by a rig, parent, or constraint are baked to world space first, as copies keyed on every frame with no namespace or parent groups. |
| Import Cameras | Imports the cameras exported to the Path. If cameras from an earlier import are in the scene, you can replace them (deleting them, their keys, and their image planes) or add a second set. |

Cameras belong to the shot, not an Asset, so they're saved in the Path folder as `cameras.ma`, or `cameras.mb` when the scene has data from plugins that aren't loaded.

## Settings

These are in the Settings sub-toolbar of Cache Flow, not the Settings window.

| Control | Description |
| --- | --- |
| Adjust Frame Range On Import | Matches the frame range to the alembic cache when importing or swapping. |
| Export Normals | Also exports `geometry_normals.abc` with normals baked in, for renders or other software that read the cache directly. AnimPolish doesn't use it. Exporting takes longer. |
| Import Normals (Accurate Shading) | Restores each mesh's hard edges on import, for accurate shading. Playback gets a little slower. |
| Use Subframes | Also exports subframes, for motion blur in renders. **Per Frame** sets how many go between each frame, from 1 to 9. Caches get bigger and take longer to export. |
| Shader Mode | What shaders imported and swapped caches get. See [Shader Mode](#shader-mode). |
| Sort Lists | How the Exported Caches and Caches In Scene lists are sorted: ‘Alphabetical’, ‘Date Created’, or ‘Date Modified’. |
| List Height | How tall the Exported Caches and Caches In Scene lists are. |
| Highlight Attached Caches | Shows attached caches in orange in both lists. |
| Gray Out Muted Caches | Grays out muted caches in both lists. |

Export Normals and Use Subframes can be forced on for all users with **Cache Flow: Always Export Normals** and **Cache Flow: Always Export Subframes** in [Settings](AnimPolish-Settings).

### Shader Mode

Shader assignments are saved with every export, so any mode can be used on a later import.

| Mode | Description |
| --- | --- |
| None | Leaves the default gray. |
| Random Colors (Lambert / Blinn) | A random color material for each mesh, from [Shader Roulette](AnimPolish-Shader-Roulette). |
| Reassign Textures (Lambert / Blinn) | A simple material for each original material, with its color texture or flat color. UDIMs and image sequences are supported. Layered or procedural textures are left gray. |
