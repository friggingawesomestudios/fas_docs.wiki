<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Shader Roulette](#shader-roulette)
  - [Show/Hide Data](#showhide-data)
  - [Rivet + Bake](#rivet--bake)
  - [Cameras, Smooth Preview, and Intersecting Vertices](#cameras-smooth-preview-and-intersecting-vertices)
  - [Attrs Menu](#attrs-menu)
  - [Duplicate Deformer/s](#duplicate-deformers)
  - [Settings](#settings)
    - [Settings Overrides Window](#settings-overrides-window)
  - [Help Windows](#help-windows)
  - [Updates](#updates)
<!-- /contents -->

# Overview

Python functions behind the extra general use tools in the Utilities menu, the Attrs menu, Shader Roulette, the Common Button, **Duplicate Deformer/s**, the Settings window, and the Help windows. Each one has its own module in the `animPolish2` package, imported in its section below.

# Technical Documentation

## Shader Roulette

Assign matte (Lambert) or shiny (Blinn) color materials to meshes, to easily spot clipping.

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
| `run(pairs, hide=True)` | The same for a list of `(mesh, attr)` pairs, as one undo. |
| `apply(pairs, hide=True)` | Like `run`, without the undo chunk or message. Returns how many nodes it changed. |
| `mesh_pairs(geos)` | Every `(mesh, attr)` pair on the meshes that Hide Data works on. |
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

## Attrs Menu

```python
import animPolish2.copyPasteAttrs as copyPasteAttrs
```

The functions behind the [Attrs menu](AnimPolish-Attrs-Menu), which copies, pastes, blends, zeroes, and does math on attribute values. If attributes are selected in the channel box, only those are used.

- `path` is a folder for the file, instead of the User Data Folder. Copy saves to `user_copyPasteAttrs.json`, and Multi-Object Copy to `user_copyPasteAttrsMulti.json`.
- With Auto Key on, attributes that already have keys get keyed. Each function that changes values is a single undo.
- Attributes that tie a node to a cache, a tool, or a vertex, listed in `copyPasteAttrs.SKIP`, are never copied or pasted.

| Function | Description |
| --- | --- |
| `copy(path='', k=False)` | Copy, from the one selected object. With no attributes selected in the channel box, it copies every attribute, or only the keyable ones with `k`, which is Copy Keyable. |
| `copied(path='')` | The copied attribute values, as `{attr: value}`, or `None` if nothing was copied. |
| `paste(path='', op=None)` | Paste onto the selected objects. `op` is `'add'`, `'subtract'`, or `'multiply'` for Paste Add, Paste Subtract, and Paste Multiply. |
| `tweenWindow()` | Opens the Paste Tween window. |
| `multiCopy(path='')` | Multi-Object Copy. |
| `multiPaste(path='')` | Multi-Object Paste, matched by the current Multi-Object Paste Mode. |
| `multiMode()` | The current Multi-Object Paste Mode, `'By Names'` or `'By Selection Order'`, from `copyPasteAttrs.MULTI_MODES`. |
| `setMultiMode(mode)` | Sets the Multi-Object Paste Mode, stored in Maya's prefs. |
| `zero()` | Zero. Sets the selected channels, or every keyable attribute if none are selected, back to their default values. |
| `invert()` | Invert. Flips the sign of the selected channels. Needs attributes selected in the channel box. |
| `roundAttrs()` | Round. Rounds the selected channels to whole numbers. Needs attributes selected in the channel box. |
| `average()` | Average. Each selected channel gets its average across the selected objects, or with one object selected, its selected channels are averaged together. Needs attributes selected in the channel box. |
| `mathWindow()` | Opens the Attribute Math Tools window. |

## Duplicate Deformer/s

```python
import animPolish2.duplicateDeformer as duplicateDeformer
```

| Function | Description |
| --- | --- |
| `run_sel(naming=None, layer=True, falloff=4)` | Duplicate Deformer/s on the deformers selected in the channel box, or the selected Sticky Mods, Flutter controls, and Maya deformers, as one undo. `naming`, `layer`, and `falloff` are the Sticky Mod parameters used for Sticky Mod copies. Returns what it made, as `(kind, result)` pairs. |
| `picked()` | What `run_sel` would duplicate, as `(kind, node, attr)` items. |
| `dup_whiplash(x, a, dst=None)` | Copies one Whiplash onto the transform `dst`, or onto `x` again, baked fresh, so a copy on the same transform jiggles on top of the first one. |
| `dup_sculpt(geo, a)`, `dup_glue(geo, a)`, `dup_smear(geo, a)`, and so on | Copies one tool's deformer on its mesh, with its parameters and maps. There's one for each tool: `dup_sculpt`, `dup_iron`, `dup_inflate`, `dup_glue`, `dup_subdue`, `dup_repel`, `dup_smear`, `dup_jiggle` (Blubber), `dup_sticky(hdl)`, `dup_flutter(prefix)`, and `dup_native(dfrm)` for Maya deformers. Copies go on top of the stack. |

## Settings

```python
import animPolish2.settings as settings
```

| Function | Description |
| --- | --- |
| `get(key)` | A setting's current value, like `settings.get('uiScale')`. The keys are in `settings.DEFAULTS`, and `settings.OVERRIDE_NAMES` has each one's name in `settings_overrides.json`. |
| `window(keep_place=False)` | Opens the Settings window. `keep_place` rebuilds an open window in the same spot. |
| `setUiScale(value)` | Sets UI Scale % and rebuilds the UI, like the UI Scale submenu in the General menu. The value is kept between 75 and 150. |
| `dataFolder()` | The User Data Folder. |
| `sceneFolder(tokens=None, template=None)` | The open scene's own folder in the Scene Data Path, or `None` if the scene isn't saved. `template` is a Scene Data Path to use instead of the saved one. |
| `sceneDataFolder(tool, make=True)` | A tool's folder inside `sceneFolder()`, like `'smear'`, made if needed with `make`. |
| `openDataFolder()`, `openSceneDataFolder()`, and `openSceneFolder()` | Explore User Data Folder, Explore Scene Data Folder, and Explore Scene Folder, with your default OS file browser. |
| `reloadScene()` | Reload Current Scene, in the General menu. Opens the current scene file again. If it has unsaved changes, you can Save, Save As, Don't Save, or Cancel first. |
| `adjustOverrides()` | Adjust Settings Overrides JSON Visually. Opens the Settings Overrides window. |
| `openOverrides()` and `resetOverrides()` | Open Settings Overrides JSON, and Reset Settings Overrides, which sets every value in `settings_overrides.json` back to null. |
| `nativeButtonText(name)` | Applies Accurate Text Colors (Native) to the window `name`, when it's on and the UI Drawing Style is Maya Classic or Safe Mode. The windows besides the main UI run it once per build. |
| `pauseViewport()` and `resumeViewport()` | Pauses the viewport the way the bakes do, if Pause Viewport On Bakes is on, and turns it back on. |

### Settings Overrides Window

```python
import animPolish2.overridesEditor as overridesEditor
```

| Function | Description |
| --- | --- |
| `window(keep_place=False)` | Opens the Settings Overrides window. `keep_place` keeps the Filter text and scroll spot of an open one. |
| `toggleRecommended()` | Filter For Common Studio Settings. Filters the list to only show the settings commonly locked for a group of users (`overridesEditor.RECOMMENDED`), or shows all of them again. |
| `clearFilter()` | Clears the Filter field and turns off the Recommended filter. |
| `refresh()` | Refresh Values From Current UI State. |
| `updateMainUi()` | Update Main UI From Overrides UI. |
| `commit()` | Commit. Saves the locked settings to `settings_overrides.json`, and the rest as null. |

## Help Windows

```python
import animPolish2.quickTips as quickTips
```

| Function | Description |
| --- | --- |
| `window()` | Opens the Getting Started window. |
| `tipWindow(text=None)` | Opens the Random Tip window, with a random tip, or with `text`. |
| `quickHelp(frame)` | Opens a tool's Quick Help window, given its toolbar's control name, like `quickTips.quickHelp('anipol_smear_fl')`. |
| `walkthroughVideo()` | Opens the Walkthrough Video in your web browser. |

## Updates

```python
import animPolish2.updates as updates
updates.check(manual=True)   # Check For Updates, with a window either way
```
