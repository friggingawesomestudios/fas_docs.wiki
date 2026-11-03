
```python
import animPolish.caching as caching
```

`path` is a version folder, IE: `'D:/shots/sh010/polish/001_polish'`. `geos` and `cams` are strings holding a list of node names, the way the fields store them, IE: `"['|char_GRP|body_GEO', '|char_GRP|shirt_GEO']"`. Shader modes are in `caching.SHADER_MODES`.

| Function | Description |
| --- | --- |
| `exp_geos(path, geos, normals=False)` | Exports `geometry.abc` of the geo (and everything under it) into the version folder over the Animation Range, with the hard edges, shaders, and info files beside it. Makes the folder if needed. |
| `exp_cams(path, cams)` | Exports `cameras.ma` into the Directory. |
| `imp_geos(path, shaders='None', color_mode='blinn')` | Import Cache from a version. Reads the Adjust Frame Range On Import checkbox, so it needs AnimPolish open. `color_mode` is `'lambert'` or `'blinn'`, for Auto-Assign Random Colors. |
| `imp_cams(path)` | Imports `cameras.ma` from the Directory. |
| `swap(grp, path, fit_range=True, shaders='None', color_mode='blinn')` | Swap Version. Moves the `_ApCache` to the version at `path`, and returns the renamed group. |
| `attach()` | Attach To Anim, for the selected `_ApCache` nodes, or all of them. |
| `delete()` | Delete From Scene, for the selected `_ApCache` nodes. |
| `scene_caches()` | The `_ApCache` nodes in the scene, in any namespace. |
| `cache_name(version)` | The name a version's nodes start with. IE: `002_polish_hands` gives `hands_002`. |
| `read_info(path)` | The info saved with a version: date, scene, range, normals, meshes, and Maya version. |

```python
import animPolish.caching as caching

caching.exp_geos('D:/shots/sh010/polish/003_polish', "['|char_GRP']", normals=True)
```
