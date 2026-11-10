
The modules behind the Utilities menu, Shader Colors, and Settings.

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
| `data(geo, a)` | The nodes an attribute hides from the channel box, and the ones it hides from the outliner. |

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

## Cameras, Smooth Preview, and Attributes

```python
import animPolish2.cycleCam as cycleCam
import animPolish2.smoothPreview as smoothPreview
import animPolish2.copyPasteAttrs as copyPasteAttrs
```

| Function | Description |
| --- | --- |
| `cycleCam.run(skipOrtho=False)` | Cycles the active viewport to the next camera. |
| `smoothPreview.run(div=2)` | Smooth Mesh Preview with `div` divisions on the selected objects and everything under them. |
| `copyPasteAttrs.copy(path='', k=False)` | Copy Attrs from the one selected object. `k` copies only keyable attributes. `path` is a folder for the file, instead of the User Data Folder. The file is `user_copyPasteAttrs.json`. |
| `copyPasteAttrs.paste(path='')` | Paste Attrs onto the selected objects. |

## Settings

```python
import animPolish2.settings as settings
```

| Function | Description |
| --- | --- |
| `get(key)` | A setting's current value, IE: `settings.get('uiScale')`. The keys are listed in `settings.DEFAULTS`, and `settings.OVERRIDE_NAMES` has each one's name in `settings_overrides.json`. |
| `window()` | Opens the Settings window. |
| `dataFolder()` | The User Data Folder. |
| `pauseViewport()` and `resumeViewport()` | Pauses and resumes the viewport the way the bakes do, if Pause Viewport On Bakes is on. |

## Updates

```python
import animPolish2.updates as updates
updates.check(manual=True)   # Check For Updates, with a window either way
```
