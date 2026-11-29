
The modules behind the Utilities menu, the Modify Attributes and Duplicate Deformer/s common buttons, Shader Colors, and Settings.

## Shader Colors

```python
import animPolish2.assignColors as assignColors
```

Color names are the first item of each entry in `assignColors.COLORS`: `red`, `orange`, `yellow`, `yellowGreen`, `green`, `teal`, `lightBlue`, `blue`, `purple`, `lightPink`, `hotPink`, `gray`, `black`, and `white`. `mode` is `'lambert'` or `'blinn'`.

| Function | Description |
| --- | --- |
| `assign_sel(color, mode)` | Assigns a color to the selected objects. |
| `assign(obj, color, mode)` | Assigns a color to an object, or a list of them. |
| `random_sel(mode)` | Random Colors on the selected objects. |
| `random(obj, mode)` | A random color on an object, or a list of them. |
| `reset_sel()` | Assigns `lambert1` back to the selected objects. |
| `createMat(name, color, mode=None)` | Makes the material if needed and returns its shading group. `color` is an sRGB list. |

## Show/Hide Data

```python
import animPolish2.hideData as hideData
```

| Function | Description |
| --- | --- |
| `run_sel(hide=True)` | Shows or hides the data nodes of the attributes selected in the channel box. |
| `run(pairs, hide=True)` | The same for a list of `(mesh, attr)` pairs. One undo. |
| `data(geo, a)` | The nodes an attribute hides from the channel box. |

Flutter systems use `flutter.set_hidden(prefix, hide)` instead. See [API: Flutter](AnimPolish-API-Flutter).

## Rivet + Bake

```python
import animPolish2.quickBake as quickBake
import animPolish2.rivetStuff as rivetStuff
```

| Function | Description |
| --- | --- |
| `quickBake.run_sel()` | Quick-Bake Selected. |
| `quickBake.run(objs)` | Bakes keys on the objects over the playback range, with the viewport paused. |
| `quickBake.rivet_sel()` | Rivet + Quick-Bake on the selected vertex. |
| `quickBake.plane_sel()` | Riveted Plane + Quick-Bake on the selected vertex. |
| `rivetStuff.rivet_sel(loc=False, oldTech=False)` | Rivet, on the selected vertex. `loc` makes it a locator instead of an empty transform. Returns the rivet. |
| `rivetStuff.deleteRivet(riv)` | Deletes a rivet with the nodes that drive it. |
| `rivetStuff.rivetMatrix(vtx, geom, name)` | Only the rivet nodes, for driving any object's `offsetParentMatrix`. See [Sticky Mod API](Sticky-Mod-API#rivets). |

## Cameras, Smooth Preview, and Intersecting Vertices

```python
import animPolish2.cycleCam as cycleCam
import animPolish2.smoothPreview as smoothPreview
import animPolish2.intersectingVerts as intersectingVerts
```

| Function | Description |
| --- | --- |
| `cycleCam.run(skipOrtho=False)` | Cycles the active viewport to the next camera. |
| `smoothPreview.run(div=2)` | Smooth Mesh Preview with `div` divisions on the selected objects and everything under them. |
| `intersectingVerts.run()` | Select Intersecting Vertices. Selects the vertices of the other selected meshes that are inside the first selected mesh. |

## Modify Attributes

```python
import animPolish2.copyPasteAttrs as copyPasteAttrs
```

Each one runs on the selection, and only uses the attributes selected in the channel box if any are. `path` is a folder for the file, instead of the User Data Folder. Copy saves to `user_copyPasteAttrs.json`, and Multi-Object Copy to `user_copyPasteAttrsMulti.json`. `invert()`, `roundAttrs()`, and `average()` need attributes selected in the channel box. With Auto Key on, attributes that already have keys get keyed.

| Function | Description |
| --- | --- |
| `copy(path='', k=False)` | Copy, from the one selected object. `k` is Copy Keyable. |
| `paste(path='', op=None)` | Paste onto the selected objects. `op` is `'add'`, `'subtract'`, or `'multiply'` for Paste Add, Paste Subtract, and Paste Multiply. |
| `tweenWindow()` | Opens the Paste Tween window. |
| `multiCopy(path='')` | Multi-Object Copy. |
| `multiPaste(path='')` | Multi-Object Paste, matched by the current Multi-Object Paste Mode. |
| `setMultiMode(mode)` | Sets the Multi-Object Paste Mode, `'By Names'` or `'By Selection Order'`. It's stored in Maya's prefs. |
| `zero()` | Zero on the selected objects. |
| `invert()` | Invert on the selected objects. |
| `roundAttrs()` | Round on the selected objects. |
| `average()` | Average on the selected objects: each selected channel gets its average across them. With one object selected, its selected channels are averaged together. |
| `mathWindow()` | Opens the Attribute Math Tools window. |

## Duplicate Deformer/s

```python
import animPolish2.duplicateDeformer as duplicateDeformer
```

| Function | Description |
| --- | --- |
| `run_sel(naming=None, layer=True, falloff=4)` | Duplicate Deformer/s on the deformers selected in the channel box, or the selected Sticky Mods, Flutter controls, and Maya deformers, as one undo. `naming`, `layer`, and `falloff` are the Sticky Mod options used for Sticky Mod copies. Returns what it made, as `(kind, result)` pairs. |
| `picked()` | What `run_sel` would duplicate, as `(kind, node, attr)` items. |

## Settings

```python
import animPolish2.settings as settings
```

| Function | Description |
| --- | --- |
| `get(key)` | A setting's current value, IE: `settings.get('uiScale')`. The keys are listed in `settings.DEFAULTS`, and `settings.OVERRIDE_NAMES` has each one's name in `settings_overrides.json`. |
| `window(keep_place=False)` | Opens the AnimPolish Settings window. `keep_place` rebuilds an open window in the same spot. |
| `setUiScale(value)` | Sets UI Scale % and rebuilds the UI, the same as the UI Scale submenu in the General menu. The value is kept between 75 and 150. |
| `dataFolder()` | The User Data Folder. |
| `sceneFolder()` | The open scene's own folder in the Scene Data Path, or `None` if the scene isn't saved. |
| `openDataFolder()` and `openSceneDataFolder()` | Explore User Data Folder and Explore Scene Data Folder. |
| `pauseViewport()` and `resumeViewport()` | Pauses the viewport the way the bakes do, if Pause Viewport On Bakes is on, and turns it back on. `resumeViewport()` always turns it back on. |

## Help Windows

```python
import animPolish2.quickTips as quickTips
```

| Function | Description |
| --- | --- |
| `window()` | Opens the Getting Started window. |
| `tipWindow(text=None)` | Opens the Random Tip window, with a random tip, or with `text`. |
| `quickHelp(frame)` | Opens a tool's Quick Help window, given its toolbar's control name, IE: `quickTips.quickHelp('anipol_smear_fl')`. |

## Updates

```python
import animPolish2.updates as updates
updates.check(manual=True)   # Check For Updates, with a window either way
```
