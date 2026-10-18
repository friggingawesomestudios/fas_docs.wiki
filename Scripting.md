# Scripting

Everything in the UI calls plain Python functions, so Sticky Mods can be made and edited from scripts, shelf buttons and pipeline tools.

```python
import stickyMod.stickyMod_funcs as funcs
```

In AnimPolish, the same functions are in `animPolish.rivetStuff`:

```python
import animPolish.rivetStuff as funcs
```

## Two kinds of functions

- Functions ending in `_sel` work on the current selection, like the buttons do. Each one is a single undo step and prints the same messages and warnings as the UI.
- The others take node names directly and don't open their own undo chunk. Wrap them in `funcs.UndoChunk()` if you want one undo for the whole script.

Most functions take the Sticky Mod's handle (IE: `arm_1_MOD`). Use `funcs.getHandle(node)` to get the handle from its offset, rivet or shapes. The exceptions are `addGeo`, `removeGeo` and `setWeights`, which take the softMod deformer. Use `funcs.findDeformer(handle)` to get it.

## Creating

### `run_sel(...)`

Creates a Sticky Mod on the selected vertices or curve point, exactly like the Create button, including multi-vertex mode. Returns `[deformer, handle]`, or `None` if the selection isn't valid.

| Argument | Default | What it is |
| --- | --- | --- |
| `falloff` | `1` | Falloff Radius. |
| `color` | `22` | Ctrl Color. An int is a Maya color index, a list of 3 floats is RGB. |
| `sphVis` | `True` | Offset Ctrl on or off. |
| `smooth` | `3` | Smooth Map passes, for multi-vertex mode. |
| `lra` | `True` | Local Rotation Axis on or off. |
| `mode` | `1` | Ctrl Style. 1 Display Handle, 2 Nurbs Box, 3 Nurbs Sphere, 4 Nurbs Diamond. |
| `scale` | `1` | Ctrl Scale. |
| `naming` | `None` | Naming settings, see below. `None` uses the defaults. |
| `layer` | `True` | Create Layer. |
| `oldTech` | `False` | Build with Sticky Mod 1 Tech. |

```python
import maya.cmds as cmds
import stickyMod.stickyMod_funcs as funcs

cmds.select('body_GEO.vtx[1520]')
dfrm, hdl = funcs.run_sel(falloff=2, lra=False, mode=3)
```

### `run_vtx(vtx, surf, ...)` and `run_cp(cp, surf, ...)`

Create a Sticky Mod on one vertex or one curve point without touching the selection. `surf` is the mesh or curve shape. They take the same arguments as `run_sel`, minus `smooth`, and return `[deformer, handle]`.

```python
with funcs.UndoChunk():
	for vid in [120, 455, 980]:
		vtx = f'body_GEO.vtx[{vid}]'
		shape = cmds.ls(vtx, o=True)[0]
		dfrm, hdl = funcs.run_vtx(vtx, shape, falloff=1.5, color=[0.183, 0.596, 0.765])
```

### Naming settings

`naming` is a dict with any of these keys. Missing keys use the defaults.

```python
naming = {
	'name': 'cheekPuff',    # Custom Name. Empty uses the mesh name
	'suffix': '_MOD',
	'strip': 1,             # Underscore Stripping. 0 is Custom Stripping
	'replace': '_GEO _Geo', # Custom Replace, only used when strip is 0
	}
dfrm, hdl = funcs.run_vtx('face_GEO.vtx[88]', 'face_GEOShape', naming=naming)
# cheekPuff_1_MOD
```

## Weights

### `setWeights(deformer, shape, vids, smooth=3)`

Floods the listed vertex ids to 1 and the rest to 0, then smooths the map. This is what multi-vertex mode does. It writes the weights directly, so the selection and current tool are left alone.

To make a multi-vertex Sticky Mod by script, also set the radius and hide the offset like the UI does:

```python
vids = [300, 301, 302, 340, 341, 342]
dfrm, hdl = funcs.run_vtx('body_GEO.vtx[341]', 'body_GEOShape')
funcs.setWeights(dfrm, 'body_GEOShape', vids, smooth=5)
cmds.setAttr(f'{hdl}.falloffRadius', funcs.MULTI_RADIUS)
cmds.setAttr(f'{hdl}.offsetCtrl', 0)
```

Copy treats any Sticky Mod with a Falloff Radius of `MULTI_RADIUS` (5000) or more as multi-vertex.

## Editing

| Function | What it does |
| --- | --- |
| `addGeo(deformer, geo)` | Adds a mesh to the Sticky Mod. Returns `True` if it was added. |
| `removeGeo(deformer, geo)` | Removes a mesh. The mesh it was created on can't be removed. |
| `delete(handle)` | Deletes the Sticky Mod and all associated nodes, and cleans up empty groups and the layer. |
| `attach(handle, point)` | Moves the rivet to another vertex or curve point on the same mesh. |
| `copy(handle, point, naming=None, layer=True, falloff=1)` | Copies the Sticky Mod to a vertex or curve point on any mesh. Returns the new handle. `falloff` is only used for multi-vertex Sticky Mods. |
| `mirror(handle, naming=None, layer=True, axis='x')` | Mirrors across the rest shape's `'x'`, `'y'` or `'z'`. Returns the new handle, or `None` if it couldn't. |
| `aimAtObj(obj, handle)` | Aims the offset at `obj`, with a live, keyable Aim blend. |
| `oriToWorld(handle)` | Sets the offset's world rotation to 0. |
| `rename(handle, naming=None)` | Renames the Sticky Mod and all associated nodes. Returns the new long name. |
| `convert(handle, oldTech=False)` | Rebuilds the rivet with Sticky Mod 2 Tech, or Sticky Mod 1 Tech with `oldTech=True`. |
| `setCtrlColor(handle, color)` | Sets the ctrl color. Index or RGB, like `run_sel`. |
| `ctrlColor(handle)` | Gets the ctrl color, as an index or RGB. |

## Finding Sticky Mods

| Function | Returns |
| --- | --- |
| `allHandles()` | Every Sticky Mod in the scene, including in namespaces, as long names. |
| `selHandles()` | The selected Sticky Mods. Works with their offsets, rivets and shapes selected too. |
| `getHandle(node)` | The handle for a handle, its shapes, offset or rivet, or `None`. |
| `isHandle(node)` | `True` if the node is a Sticky Mod handle. |
| `findDeformer(handle)` | The softMod deformer. |
| `isV2(handle)` | `True` if it was made in Sticky Mod 2. |
| `isOldTech(handle)` | `True` if it uses Sticky Mod 1 Tech. |

To get the meshes a Sticky Mod deforms:

```python
dfrm = funcs.findDeformer(hdl)
shapes = cmds.softMod(dfrm, q=True, g=True)
```

## Rivets

### `rivet_sel(loc=False, oldTech=False)`

Makes a rivet on the selected vertex, like Create Rivet. `loc=True` makes it a locator, otherwise it's an empty transform. Returns the rivet. Delete it with `deleteRivet(riv)` so its helper nodes go too.

### `rivetMatrix(vtx, geom, name)`

Builds just the rivet network and returns `(matrixPlug, nodes)`. `geom` is the mesh plug to follow, in world space. Connect the plug into anything's `offsetParentMatrix` to pin it to the vertex.

```python
plug, nodes = funcs.rivetMatrix('body_GEO.vtx[5021]', 'body_GEOShape.worldMesh[0]', 'necklace_RIV')
cmds.connectAttr(plug, 'necklace_CTRL_grp.offsetParentMatrix')
```

The target's own transforms then work as an offset from the vertex, so zero them if you want it right on the surface. The nodes aren't tracked by Sticky Mod, so keep the `nodes` list if you need to clean them up later.

## Batch examples

Turn off every Sticky Mod in the scene for a playblast:

```python
for hdl in funcs.allHandles():
	cmds.setAttr(f'{hdl}.envelope', 0)
```

Set every Sticky Mod on one mesh to Surface falloff:

```python
cmds.select('body_GEO')
for hdl in funcs.selectAll_sel():
	cmds.setAttr(f'{hdl}.falloffMode_keyable', 1)
```

Mirror every Sticky Mod on the left side of a character across X:

```python
with funcs.UndoChunk():
	for hdl in funcs.allHandles():
		if cmds.xform(hdl, q=True, ws=True, t=True)[0] > 0:
			funcs.mirror(hdl, axis='x')
```

## Calling the UI's buttons

The functions in `stickyMod.ui` read the current UI options, so they only work while the Sticky Mod window is open. They're handy for hotkeys:

```python
import stickyMod.ui as ui
ui.sm_create()   # Create, with the current options
ui.sm_mirror()   # Mirror, with the current axis
ui.sm_copy()     # Copy To New Vertex
```

These are standalone only. AnimPolish has its own UI functions.
