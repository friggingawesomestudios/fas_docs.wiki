<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Selection and Undo](#selection-and-undo)
  - [Creating](#creating)
    - [`run_sel(...)`](#run_sel)
    - [`run_vtx(vtx, surf, ...)` and `run_cp(cp, surf, ...)`](#run_vtxvtx-surf--and-run_cpcp-surf-)
    - [Naming Parameters](#naming-parameters)
  - [Weights](#weights)
    - [`setWeights(sm_dfrm, shape, vids, smooth=3)`](#setweightssm_dfrm-shape-vids-smooth3)
  - [Editing](#editing)
  - [Selection Functions](#selection-functions)
  - [Finding Sticky Mods](#finding-sticky-mods)
  - [Rivets](#rivets)
    - [`rivet_sel(loc=False, oldTech=False)`](#rivet_sellocfalse-oldtechfalse)
    - [`rivetMatrix(vtx, geom, name)`](#rivetmatrixvtx-geom-name)
  - [Examples](#examples)
  - [UI Functions](#ui-functions)
<!-- /contents -->

# Overview

Python functions to create and edit Sticky Mods, soft mods that follow along with the surface, for quick fixes on animated meshes, from scripts, shelf buttons, and pipeline tools. Import the module with `import stickyMod.stickyMod_funcs as funcs`, or `import animPolish2.rivetStuff as funcs` in AnimPolish, which has the same functions.

# Technical Documentation

## Selection and Undo

- Functions ending in `_sel` use the current selection, the same as the buttons. Each one is a single undo, and prints the same messages and warnings as the UI.
- All other functions take node names, and don't open their own undo chunk. Wrap them in `funcs.UndoChunk()` to make the whole script a single undo.

Most functions take the Sticky Mod's handle, like `arm_1_Stky`, as `sm` or `hdl`. `funcs.getHandle(node)` gets the handle from its offset, rivet, or shapes. `addGeo`, `removeGeo`, and `setWeights` take the softMod deformer instead, which `funcs.findDeformer(hdl)` gets.

## Creating

### `run_sel(...)`

Creates a Sticky Mod on the selected vertices or curve point, the same as the Create button, including when multiple vertices are selected. Returns `[deformer, handle]`, or `None` if the selection isn't valid.

| Argument | Default | Description |
| --- | --- | --- |
| `falloff` | `4` | Falloff Radius. |
| `color` | `22` | Mod Color. An int is a Maya color index, and a list of 3 floats is RGB. |
| `offsetColor` | `29` | Offset Color, set the same way as `color`. |
| `sphVis` | `True` | Show Offset Sphere. |
| `smooth` | `3` | Smooth Map, if multiple vertices are selected. |
| `lra` | `True` | Show Axis, the Local Rotation Axis. |
| `mode` | `1` | Mod Style. 1 is Display Handle, then 2 to 9 are Nurbs Cube, Sphere, Diamond, Locator, Square, Arrow, Dumbbell, and Half Dumbbell. |
| `scale` | `1` | Nurbs Scale. |
| `naming` | `None` | Naming parameters, see below. If `None`, the defaults are used. |
| `layer` | `True` | Create Layer. |
| `oldTech` | `False` | Creates it with Sticky Mod 1 Tech, like Use Sticky Mod 1 Tech in Settings. |
| `hideData` | `True` | Hide Data. Only in `run_sel`. |

```python
import maya.cmds as cmds
import stickyMod.stickyMod_funcs as funcs

cmds.select('body_GEO.vtx[1520]')
dfrm, hdl = funcs.run_sel(falloff=2, lra=False, mode=3)
```

### `run_vtx(vtx, surf, ...)` and `run_cp(cp, surf, ...)`

Creates a Sticky Mod on one vertex or one curve point, without using the selection. `surf` is the mesh or curve shape. They take the same arguments as `run_sel`, except `smooth` and `hideData`, and return `[deformer, handle]`. The data nodes are left showing, so use `funcs.showData([handle])` to hide them.

```python
with funcs.UndoChunk():
	for vid in [120, 455, 980]:
		vtx = f'body_GEO.vtx[{vid}]'
		shape = cmds.ls(vtx, o=True)[0]
		dfrm, hdl = funcs.run_vtx(vtx, shape, falloff=1.5, color=[0.183, 0.596, 0.765])
```

### Naming Parameters

`naming` is a dict with any of these keys. Missing keys use the defaults.

```python
naming = {
	'name': 'cheekPuff',    # Custom Name. If empty, the mesh name is used
	'suffix': '_Stky',
	'strip': 1,             # Underscore Stripping. 0 is Custom Stripping
	'replace': '_GEO _Geo', # Custom Stripping field, only used if strip is 0
	}
dfrm, hdl = funcs.run_vtx('face_GEO.vtx[88]', 'face_GEOShape', naming=naming)
# cheekPuff_1_Stky
```

## Weights

### `setWeights(sm_dfrm, shape, vids, smooth=3)`

Floods the weights of the listed vertex ids to 1, and all others to 0, then smooths the map `smooth` times, like Create does when multiple vertices are selected. The selection and current tool aren't changed.

To match what Create does with multiple vertices, also set the Falloff Radius and hide the offset:

```python
vids = [300, 301, 302, 340, 341, 342]
dfrm, hdl = funcs.run_vtx('body_GEO.vtx[341]', 'body_GEOShape')
funcs.setWeights(dfrm, 'body_GEOShape', vids, smooth=5)
cmds.setAttr(f'{hdl}.falloffRadius', funcs.MULTI_RADIUS)
cmds.setAttr(f'{hdl}.offsetSphere', 0)
```

Copy treats a Sticky Mod with a Falloff Radius of `MULTI_RADIUS` (5000) or higher as a multi-vertex Sticky Mod. Unless it has a painted map and is copied to the same mesh, the copy gets the `falloff` value instead.

## Editing

| Function | Description |
| --- | --- |
| `addGeo(sm, geo)` | Adds a mesh to the Sticky Mod. `sm` is its softMod deformer here. Returns `True` if it was added. |
| `removeGeo(sm, geo)` | Removes a mesh from the Sticky Mod. `sm` is its softMod deformer here. The mesh it was created on can't be removed. Returns `True` if it was removed. |
| `delete(sm)` | Deletes the Sticky Mod and all associated nodes, and deletes the groups and layer if they're left empty. |
| `attach(sm, point)` | Moves the rivet to another vertex or curve point on the same mesh. The offset, handle, keys, and weights are preserved. |
| `copy(sm, point, naming=None, layer=True, falloff=4)` | Copies the Sticky Mod, with its offset, handle pose, and keys, to a vertex or curve point on any mesh, and returns the new handle. A painted map only comes along on the same mesh, and `falloff` is only used for multi-vertex Sticky Mods. Only Sticky Mods made in Sticky Mod 2 can be copied. |
| `mirror(sm, naming=None, layer=True, axis='x')` | Mirrors across the undeformed mesh's `'x'`, `'y'`, or `'z'` axis. Only Sticky Mods made on a vertex can be mirrored. Returns the new handle, or `None` if it can't be mirrored. |
| `aimAtObj(obj, sm)` | Aims the offset at `obj`, with a keyable Aim attr. |
| `oriToWorld(sm)` | Orients the offset to the world. |
| `rename(sm, naming=None)` | Renames the Sticky Mod and all associated nodes, and returns the new long name. |
| `convert(sm, oldTech=False)` | Rebuilds the rivet with Sticky Mod 2 Tech, or Sticky Mod 1 Tech if `oldTech=True`. |
| `setCtrlColor(hdl, color)` | Sets the Control's color, as an index or RGB, the same as `run_sel`. |
| `ctrlColor(hdl)` | Returns the Control's color, as an index or RGB. |
| `showData(handles, hide=True)` | Hides or shows the data nodes of a list of Sticky Mods in the channel box. |

## Selection Functions

The buttons and menu items that work on the selection call these. Each one is a single undo.

| Function | Description |
| --- | --- |
| `addGeo_sel()` and `removeGeo_sel()` | Add Geo and Remove Geo. Adds or removes the selected meshes on the selected Sticky Mods. |
| `attach_sel()` | Attach To New Vertex, with 1 Sticky Mod and 1 vertex or curve point selected. |
| `copy_sel(naming=None, layer=True, falloff=4, hideData=True)` | Copy To New Vertex. Copies 1 selected Sticky Mod to each selected vertex or curve point. |
| `mirror_sel(naming=None, layer=True, axis='x', hideData=True)` | Mirror, on the selected Sticky Mods. |
| `rename_sel(naming=None)` | Rename Selected. |
| `update_sel(color=22, offsetColor=29, sphVis=True, lra=False, mode=1, scale=1, layer=True, hideData=True)` | Update Selected. Gives the selected Sticky Mods these control parameters. Falloff and weights are left alone. Returns how many it updated. |
| `delete_sel()` | Deletes the selected Sticky Mods. |
| `convert_sel(oldTech=False)` | Convert SM1 To SM2, or Convert SM2 To SM1 with `oldTech=True`. |
| `oriToWorld_sel()`, `oriToObj_sel()`, and `resetOri_sel()` | Orient Offset To World, Orient Offset To Selected (the last selected object), and Restore Default Offset Orient. |
| `driveRot_sel()` and `breakRot_sel()` | Drive Offset Rotation With Selected (the last selected object), and Break Offset Rotation, which disconnects whatever drives the offset's rotation besides keys. |
| `aimAtObj_sel()` and `addCamera_sel()` | Aim Offset At Selection, at the last selected object, and Add Camera To Selection, which adds the active camera to the end of the selection for it. |
| `showData_sel(hide=None)` | Shows or hides the data of the selected Sticky Mods, or the ones on the selected meshes, or every Sticky Mod if nothing is selected. `None` hides them if any are shown, and shows them if they're all hidden. |
| `selectMeshes_sel()` | Select Driven Meshes. Selects and returns the meshes the selected Sticky Mods deform. |
| `move_sel(handles, how)` | Moves the Sticky Mods one spot up or down the deformer stacks of their meshes, or to the top. `how` is `'up'`, `'down'`, or `'top'`. Returns the meshes they're on. |
| `toggleVis()` | Toggle Vis For All. Shows or hides every Sticky Mod, using their layers and groups. |

## Finding Sticky Mods

| Function | Returns |
| --- | --- |
| `allHandles()` | Every Sticky Mod in the scene, including in namespaces, as long names. |
| `selHandles()` | The selected Sticky Mods. Also works if their offsets, rivets, or shapes are selected. |
| `selectAll_sel()` | Selects and returns the Sticky Mods on the selected meshes, or every one in the scene if no meshes are selected. |
| `getHandle(node)` | The handle from the handle, its shapes, offset, or rivet, or `None`. |
| `isHandle(node)` | `True` if the node is a Sticky Mod handle. |
| `findDeformer(hdl)` | The softMod deformer. |
| `isV2(hdl)` | `True` if it was made in Sticky Mod 2. |
| `isOldTech(hdl)` | `True` if it uses Sticky Mod 1 Tech. |
| `isMuted(hdl)` | `True` if its softMod is muted. |
| `isActive(hdl)` | `True` if it's keyed and above 0 on the current frame. |
| `dataHidden(hdl)` | `True` if its softMod is hidden from the channel box. |
| `listRows(text='')` | The Sticky Mod list's rows, as `(label, mesh, handle)`: each mesh, then its Sticky Mods in deformer order. `text` is the Filter. |

To get the meshes a Sticky Mod deforms:

```python
dfrm = funcs.findDeformer(hdl)
shapes = cmds.softMod(dfrm, q=True, g=True)
```

## Rivets

### `rivet_sel(loc=False, oldTech=False)`

Create Rivet, on the selected vertex. `loc=True` makes a locator instead of an empty transform. Returns the rivet. Delete it with `deleteRivet(riv)`, so all associated nodes are deleted too.

### `rivetMatrix(vtx, geom, name)`

Only creates the rivet nodes, and returns `(matrixPlug, nodes)`. `geom` is the mesh plug to follow, in world space. Connect the plug to any object's `offsetParentMatrix` to have it follow deformation of the vertex.

```python
plug, nodes = funcs.rivetMatrix('body_GEO.vtx[5021]', 'body_GEOShape.worldMesh[0]', 'necklace_RIV')
cmds.connectAttr(plug, 'necklace_CTRL_grp.offsetParentMatrix')
```

The object's transforms then act as an offset from the vertex, so zero them to put it on the surface. Sticky Mod doesn't track these nodes, so keep the `nodes` list to delete them later.

## Examples

Disables every Sticky Mod in the scene, such as for a playblast:

```python
for hdl in funcs.allHandles():
	cmds.setAttr(f'{hdl}.envelope', 0)
```

Sets every Sticky Mod on one mesh to Surface falloff:

```python
cmds.select('body_GEO')
for hdl in funcs.selectAll_sel():
	cmds.setAttr(f'{hdl}.falloffMode_keyable', 1)
```

Mirrors every Sticky Mod on the character's left side across X:

```python
with funcs.UndoChunk():
	for hdl in funcs.allHandles():
		if cmds.xform(hdl, q=True, ws=True, t=True)[0] > 0:
			funcs.mirror(hdl, axis='x')
```

## UI Functions

The functions in `stickyMod.ui` use the current UI parameters, so they only work while Sticky Mod is open. They can be used for hotkeys:

```python
import stickyMod.ui as ui
ui.sm_create()   # Create Sticky Mod, with the current UI parameters
ui.sm_mirror()   # Mirror, with the current axis
ui.sm_copy()     # Copy To New Vertex
```

The others are `sm_rivet()` (Create Rivet), `sm_update()` (Update Selected), `sm_rename()` (Rename Selected), `sm_delete()`, `sm_mute(mute=None)` (Mute or Unmute), `sm_data(hide=None)` (Show Data or Hide Data), and `sm_selectAllMeshes()`. The list's buttons call `list_refresh()` (Refresh List) and `list_jump()` (Jump To Selected).
