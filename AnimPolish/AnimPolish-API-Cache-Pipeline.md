
Each step of the Cache Pipeline has its own module:

```python
import animPolish2.caching as caching          # Names, constants, and scene lookups
import animPolish2.cacheFiles as cacheFiles    # Asset and version folders on disk
import animPolish2.cacheExport as cacheExport
import animPolish2.cacheImport as cacheImport
import animPolish2.cacheSwap as cacheSwap
import animPolish2.cacheAttach as cacheAttach  # Attach and Delete From Scene
import animPolish2.cacheCams as cacheCams      # Export and Import Cameras
```

`directory` is the Cache Pipeline Directory, IE: `'D:/shots/sh010/animPolish/apCaches'`, and `asset` is an asset's name in it. `path` is a version folder, IE: `'D:/shots/sh010/animPolish/apCaches/hero/hero_001'`. `geos` and `cams` are strings holding a list of node names, IE: `"['|char_GRP|body_GEO', '|char_GRP|shirt_GEO']"`. Shader modes are in `caching.SHADER_MODES`.

| Function | Description |
| --- | --- |
| `cacheFiles.list_assets(directory)` | The assets in the Directory, plus `'(Unsorted)'` when it has loose versions outside any asset. |
| `cacheFiles.add_asset(directory, asset)` | Makes a new asset folder with its `asset.json`. Returns `True` if it worked, or warns. |
| `cacheFiles.asset_folder(directory, asset)` | Where an asset's versions are. |
| `cacheExport.asset_roots(directory, asset)` | What Export writes for an asset, as `(roots, problem)`. The rig's saved Geo/Group when it's in the scene, or else the children of the scene's cache of that asset. `problem` is a message when it can't tell. |
| `caching.asset_caches(directory, asset)` | The asset's `_ApCache` groups in the scene. |
| `cacheFiles.stored_caches(path)` | The version folders in an asset's folder. |
| `caching.version_name(asset, num, custom='')` | The name a new version gets. IE: `'hero'` and `4` give `hero_004`, and with `'hands'` it's `hero_hands_004`. |
| `caching.version_num(version)` | A version's number. |
| `cacheExport.exp_geos(path, geos, normals=False, subframes=False, asset=None, new=False, custom='')` | Exports `geometry.abc` of the geo (and everything under it) into the version folder over the Animation Range, with the hard edges, shaders, and info files beside it. `normals=True` also writes `geometry_normals.abc` with normals baked in. `asset` tags the meshes with the asset's name. With `new=True`, `path` is the asset's folder, and the next version number the asset has never had gets made in it, named with `custom`. Returns the version folder when it worked, or `None`. |
| `cacheCams.exp_cams(path, cams)` | Exports `cameras.ma` (or `cameras.mb`, see the Cameras section of [Cache Pipeline](AnimPolish-Cache-Pipeline)) into the Directory. |
| `cacheImport.imp_geos(path, shaders='None', color_mode='blinn', normals=False, asset=None)` | Import, from a version, and returns its `_ApCache` group. `normals=True` puts the saved hard edges back on. Reads the Adjust Frame Range On Import checkbox, so it needs AnimPolish open. `color_mode` is `'lambert'` or `'blinn'`, for Auto-Assign Random Colors. |
| `cacheCams.imp_cams(path)` | Imports the cameras from the Directory. Returns `False` if there aren't any. |
| `cacheSwap.swap(grp, path, fit_range=True, shaders='None', color_mode='blinn', normals=False, asset=None)` | Swap. Moves the `_ApCache` to the version at `path`, and returns the renamed group. It makes its own undo chunk, so a failed swap can take itself back, so don't call it inside one of your own. |
| `cacheAttach.attach(fallback=None)` | Attach, for the selected `_ApCache` nodes, or the groups in `fallback` (every cache in the scene if it's `None`) when nothing is selected. |
| `cacheAttach.delete()` | Delete under Caches In Scene, for the selected `_ApCache` nodes. |
| `caching.clear_leftovers()` | Removes what an undone Import or Swap left behind. Alembic imports can't be undone, so undo leaves the raw import, hidden. Import Cache, Swap Version, and Delete Cache Data run this first. |
| `cacheFiles.delete_version(path)` | Delete under Exported Caches. Permanently deletes a version folder and everything in it. Refuses a version this scene is reading, one with read-only files, or one with files open elsewhere. Returns `True` when it's gone. |
| `cacheFiles.rename_version(path, version2)` | Rename Cache. Renames a version folder to `version2` (a full version name, like `hero_fix_002`), and renames the caches in this scene that read it, rebuilding their AlembicNodes on the new folder. Refuses a taken name, a version a referenced scene reads, or one with files open elsewhere. Clears the undo queue when this scene reads it. Returns the new path, or `None`. |
| `cacheFiles.rename_asset(directory, asset, asset2)` | Rename in the Edit Assets window. Renames the asset's folder and the versions named after it, and this scene's caches of them. The old name is kept in `asset.json` under `old_names`, so geo tagged with it still counts. Returns `True` if it worked. |
| `caching.scene_caches()` | The `_ApCache` nodes in the scene, in any namespace. |
| `caching.grp_abc(grp)` | The AlembicNode a cache group plays. |
| `cacheFiles.read_info(path)` | The info saved with a version: date, scene, range, frame rate, normals, meshes, and Maya version. |

```python
import animPolish2.cacheFiles as cacheFiles
import animPolish2.cacheExport as cacheExport

directory = 'D:/shots/sh010/animPolish/apCaches'
roots, problem = cacheExport.asset_roots(directory, 'hero')
if not problem:
	path = cacheExport.exp_geos(cacheFiles.asset_folder(directory, 'hero'), str(roots), asset='hero', new=True)
```
