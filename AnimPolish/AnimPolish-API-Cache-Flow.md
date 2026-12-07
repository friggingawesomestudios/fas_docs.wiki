<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Arguments](#arguments)
  - [Functions](#functions)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to export, import, swap, and attach [Cache Flow](AnimPolish-Cache-Flow) caches, and to manage Asset and version folders. Each step has its own module:

```python
import animPolish2.caching as caching          # Names, constants, and scene lookups
import animPolish2.cacheFiles as cacheFiles    # Asset and version folders on disk
import animPolish2.cacheExport as cacheExport
import animPolish2.cacheImport as cacheImport
import animPolish2.cacheSwap as cacheSwap
import animPolish2.cacheAttach as cacheAttach  # Attach and Delete under Caches In Scene
import animPolish2.cacheCams as cacheCams      # Export Cameras and Import Cameras
```

# Technical Documentation

## Arguments

- `directory` is the Cache Flow Path, like `'D:/shots/sh010/animPolish/apCaches'`, and `asset` is an Asset's name in it.
- `path` is a version folder, like `'D:/shots/sh010/animPolish/apCaches/hero/hero_001'`.
- `geos` and `cams` are strings holding a list of node names, like `"['|char_GRP|body_GEO', '|char_GRP|shirt_GEO']"`.
- `shaders` is one of the Shader Mode names in `caching.SHADER_MODES`.

## Functions

| Function | Description |
| --- | --- |
| `cacheFiles.list_assets(directory)` | The Assets in the Path folder. |
| `cacheFiles.add_asset(directory, asset)` | Makes a new Asset folder with its `asset.json`. Returns `True` if it worked. |
| `cacheFiles.asset_folder(directory, asset)` | Where an Asset's versions are. |
| `cacheFiles.read_asset(directory, asset)` and `cacheFiles.write_asset(directory, asset, data)` | Reads an Asset's `asset.json` as a dict, and saves one. `write_asset` returns `True` if it saved, and `False` if the file is read-only. |
| `caching.default_dir(folder)` | Where the caches go for a folder: `apCaches`, in an `animPolish` folder unless the path already has one. |
| `cacheExport.asset_roots(directory, asset, picked=())` | What Export writes for an Asset, as `(roots, problem)`: the saved Geo/Group, or else the scene's cache of that Asset. `picked` is the `_ApCache` groups to choose from when the scene has multiple, and `problem` is a message when it can't tell. |
| `caching.asset_caches(asset)` | The Asset's `_ApCache` groups in the scene. |
| `cacheFiles.stored_caches(path)` | The version folders in an Asset's folder. |
| `caching.version_name(asset, num, custom='')` | The name a new version gets. `'hero'` and `4` give `hero_004`, and with `'hands'` it's `hero_hands_004`. |
| `caching.version_num(version)` | A version's number. |
| `cacheExport.exp_geos(path, geos, normals=False, subframes=0, asset=None, new=False, custom='')` | Export. Writes `geometry.abc` of the meshes and Nurbs Curves in `geos` over the Animation Range, with their hard edges, shaders, and info beside it. With `new=True`, `path` is the Asset's folder and a New Version named with `custom` is made in it. Returns the version folder, or `None`. |
| `cacheCams.exp_cams(path, cams)` | Export Cameras, into the Path folder. |
| `cacheImport.imp_geos(path, shaders='None', normals=False, asset=None, name=None)` | Import. Returns the new `_ApCache` group. `name` names a second copy of a version already in the scene, and it reads the Adjust Frame Range On Import checkbox, so the UI needs to be open. |
| `cacheCams.imp_cams(path)` | Import Cameras, from the Path folder. Returns `False` if there aren't any. |
| `cacheCams.scene_cams()` and `cacheCams.drop_cams(tops)` | The top nodes brought in by Import Cameras, and a function that deletes them with their keys and image planes. |
| `cacheSwap.swap(grp, path, fit_range=True, shaders='None', normals=False, asset=None, chunk='anipol_swapCache')` | Swap. Moves the `_ApCache` group to the version at `path` and returns the renamed group. It opens its own undo chunk named `chunk`, so don't call it inside another one. |
| `cacheAttach.attach(fallback=None, replace=False, chars=None)` | Attach, on `chars` (a list of `_ApCache` groups), or the selected `_ApCache` nodes in the scene. With nothing selected, it runs on `fallback`, or every cache in the scene if that's `None`. `replace=True` replaces the Attach blend shapes already on the same meshes. |
| `cacheAttach.orig_meshes(grps)` | The rig meshes these `_ApCache` groups' meshes go onto, as `(found, missing)`. Missing ones aren't in the scene or have multiple matches. |
| `cacheAttach.delete(chars=None)` | Delete under Caches In Scene, on `chars`, or the selected `_ApCache` nodes in the scene. |
| `caching.clear_leftovers()` | Removes the hidden raw import an undone Import or Swap leaves behind, since alembic imports can't be undone. |
| `cacheFiles.delete_version(path)` | Delete under Exported Caches. Permanently deletes a version folder, and refuses one the current scene reads or one with read-only or in-use files. Returns `True` when it's deleted. |
| `cacheFiles.rename_version(path, version2)` | Rename under Exported Caches, to a full version name like `hero_fix_002`, along with the current scene's caches of it. Can't be undone. Returns the new path, or `None`. |
| `cacheFiles.rename_asset(directory, asset, asset2)` | Rename in the Edit Assets window. The old name is preserved in `asset.json` under `old_names`, so geo tagged with it still counts. Returns `True` if it worked. |
| `cacheFiles.delete_asset(directory, asset)` | Delete in the Edit Assets window. Permanently deletes an Asset's folder and every version in it. Returns `True` when it's deleted. |
| `caching.scene_caches()` | The `_ApCache` nodes in the scene, in any namespace. |
| `caching.grp_abc(grp)` | The AlembicNode a cache group plays. |
| `cacheFiles.read_info(folder)` | The info saved with a version: date, source scene, frame range, frame rate, normals, meshes, and Maya version. |

The UI's Caches In Scene buttons pass the list selection as `chars`, so calling `attach()` or `delete()` without it uses the scene selection instead.

## Example

```python
import animPolish2.cacheFiles as cacheFiles
import animPolish2.cacheExport as cacheExport

directory = 'D:/shots/sh010/animPolish/apCaches'
roots, problem = cacheExport.asset_roots(directory, 'hero')
if not problem:
	path = cacheExport.exp_geos(cacheFiles.asset_folder(directory, 'hero'), str(roots), asset='hero', new=True)
```
