
```python
import animPolish.caching as caching
```

`directory` is the polish Directory, IE: `'D:/shots/sh010/polish'`, and `asset` is an asset's name in it. `path` is a version folder, IE: `'D:/shots/sh010/polish/hero/001_polish'`. `geos` and `cams` are strings holding a list of node names, IE: `"['|char_GRP|body_GEO', '|char_GRP|shirt_GEO']"`. Shader modes are in `caching.SHADER_MODES`.

| Function | Description |
| --- | --- |
| `list_assets(directory)` | The assets in the Directory, plus `'(Unsorted)'` when it has versions from before assets. |
| `add_asset(directory, asset)` | Makes a new asset folder with its `asset.json`. |
| `asset_folder(directory, asset)` | Where an asset's versions are. |
| `asset_roots(directory, asset)` | What Export Cache writes for an asset, as `(roots, problem)`. The rig's saved Geo/Grp when it's in the scene, or else the children of the scene's cache of that asset. `problem` is a message when it can't tell. |
| `asset_caches(directory, asset)` | The asset's `_ApCache` groups in the scene. |
| `exp_geos(path, geos, normals=False, subframes=False, asset=None)` | Exports `geometry.abc` of the geo (and everything under it) into the version folder over the Animation Range, with the hard edges, shaders, and info files beside it. `normals=True` also writes `geometry_normals.abc` with normals baked in. `asset` tags the meshes with the asset's name. Returns `True` when it worked. |
| `exp_cams(path, cams)` | Exports `cameras.ma` into the Directory. |
| `imp_geos(path, shaders='None', color_mode='blinn', normals=False, asset=None)` | Import Cache from a version. `normals=True` puts the saved hard edges back on. Reads the Adjust Frame Range On Import checkbox, so it needs AnimPolish open. `color_mode` is `'lambert'` or `'blinn'`, for Auto-Assign Random Colors. |
| `imp_cams(path)` | Imports `cameras.ma` from the Directory. |
| `swap(grp, path, fit_range=True, shaders='None', color_mode='blinn', normals=False, asset=None)` | Swap Version. Moves the `_ApCache` to the version at `path`, and returns the renamed group. |
| `attach(fallback=None)` | Attach To Anim, for the selected `_ApCache` nodes, or the groups in `fallback` (every cache in the scene if it's `None`) when nothing is selected. |
| `delete()` | Delete From Scene, for the selected `_ApCache` nodes. |
| `scene_caches()` | The `_ApCache` nodes in the scene, in any namespace. |
| `node_base(asset, version)` | The name a version's nodes start with. IE: `'hero'` and `'002_polish_hands'` give `hero_hands_002`. |
| `read_info(path)` | The info saved with a version: date, scene, range, normals, meshes, and Maya version. |

```python
import animPolish.caching as caching

directory = 'D:/shots/sh010/polish'
roots, problem = caching.asset_roots(directory, 'hero')
if not problem:
	caching.exp_geos(caching.asset_folder(directory, 'hero') + '/004_polish', str(roots), asset='hero')
```
