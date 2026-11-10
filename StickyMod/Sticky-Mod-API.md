
Every button in the UI calls a Python function, so Sticky Mods can be created and edited from scripts, shelf buttons, and pipeline tools.

```python
import stickyMod.stickyMod_funcs as funcs
```

## Selection and Undo

- Functions ending in `_sel` use the current selection, the same as the buttons. Each one is a single undo, and prints the same messages and warnings as the UI.
- All other functions take node names, and don't open their own undo chunk. Wrap them in `funcs.UndoChunk()` to make the whole script a single undo.

Most functions take the Sticky Mod's handle, IE: `arm_1_Stky`. `funcs.getHandle(node)` gets the handle from its offset, rivet, or shapes. `addGeo`, `removeGeo`, and `setWeights` take the softMod deformer instead, which `funcs.findDeformer(handle)` gets.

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
| `lra` | `True` | Local Rotation Axis. |
| `mode` | `1` | Mod Style. 1 is Display Handle, then 2 to 9 are Nurbs Cube, Sphere, Diamond, Locator, Square, Arrow, Dumbbell, and Half Dumbbell. |
| `scale` | `1` | Nurbs Scale. |
| `naming` | `None` | Naming settings, see below. If `None`, the defaults are used. |
| `layer` | `True` | Create Layer. |
| `oldTech` | `False` | Creates it with Sticky Mod 1 Tech. |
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

### Naming Settings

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

### `setWeights(deformer, shape, vids, smooth=3)`

Floods the weights of the listed vertex ids to 1, and all others to 0, then smooths the map `smooth` times. This is what Create does when multiple vertices are selected. The weights are set directly, so the selection and current tool aren't changed.

To match what Create does with multiple vertices, also set the Falloff Radius and hide the offset:

```python
vids = [300, 301, 302, 340, 341, 342]
dfrm, hdl = funcs.run_vtx('body_GEO.vtx[341]', 'body_GEOShape')
funcs.setWeights(dfrm, 'body_GEOShape', vids, smooth=5)
cmds.setAttr(f'{hdl}.falloffRadius', funcs.MULTI_RADIUS)
cmds.setAttr(f'{hdl}.offsetSphere', 0)
```

Copy treats any Sticky Mod with a Falloff Radius of `MULTI_RADIUS` (5000) or higher as a multi-vertex Sticky Mod. Unless its painted map comes along to the same mesh, the copy gets the `falloff` value instead.

## Editing

| Function | Description |
| --- | --- |
| `addGeo(deformer, geo)` | Adds a mesh to the Sticky Mod. Returns `True` if it was added. |
| `removeGeo(deformer, geo)` | Removes a mesh from the Sticky Mod. The mesh it was created on can't be removed. |
| `delete(handle)` | Deletes the Sticky Mod and all associated nodes, and deletes the groups and layer if they're left empty. |
| `attach(handle, point)` | Moves the rivet to another vertex or curve point on the same mesh. |
| `copy(handle, point, naming=None, layer=True, falloff=4)` | Copies the Sticky Mod to a vertex or curve point on any mesh, and returns the new handle. `falloff` is only used for multi-vertex Sticky Mods. |
| `mirror(handle, naming=None, layer=True, axis='x')` | Mirrors across the undeformed mesh's `'x'`, `'y'`, or `'z'` axis. Returns the new handle, or `None` if it can't be mirrored. |
| `aimAtObj(obj, handle)` | Aims the offset at `obj`, with a keyable Aim attr. |
| `oriToWorld(handle)` | Orients the offset to the world. |
| `rename(handle, naming=None)` | Renames the Sticky Mod and all associated nodes, and returns the new long name. |
| `convert(handle, oldTech=False)` | Rebuilds the rivet with Sticky Mod 2 Tech, or Sticky Mod 1 Tech if `oldTech=True`. |
| `setCtrlColor(handle, color)` | Sets the Control's color, as an index or RGB, the same as `run_sel`. |
| `ctrlColor(handle)` | Returns the Control's color, as an index or RGB. |

## Finding Sticky Mods

| Function | Returns |
| --- | --- |
| `allHandles()` | Every Sticky Mod in the scene, including in namespaces, as long names. |
| `selHandles()` | The selected Sticky Mods. Also works if their offsets, rivets, or shapes are selected. |
| `selectAll_sel()` | Selects and returns the Sticky Mods on the selected meshes, or every one in the scene if no meshes are selected. |
| `getHandle(node)` | The handle from the handle, its shapes, offset, or rivet, or `None`. |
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

Creates a rivet on the selected vertex, the same as Create Rivet. If `loc=True`, it's a locator, otherwise it's an empty transform. Returns the rivet. Delete it with `deleteRivet(riv)`, so all associated nodes are deleted too.

### `rivetMatrix(vtx, geom, name)`

Only creates the rivet nodes, and returns `(matrixPlug, nodes)`. `geom` is the mesh plug to follow, in world space. Connect the plug to any object's `offsetParentMatrix` to have it follow deformation of the vertex.

```python
plug, nodes = funcs.rivetMatrix('body_GEO.vtx[5021]', 'body_GEOShape.worldMesh[0]', 'necklace_RIV')
cmds.connectAttr(plug, 'necklace_CTRL_grp.offsetParentMatrix')
```

The object's transforms then act as an offset from the vertex, so zero them to put it directly on the surface. These nodes aren't tracked by Sticky Mod, so keep the `nodes` list if they need to be deleted later.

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

The functions in `stickyMod.ui` use the current options in the UI, so they only work while Sticky Mod is open. They can be used for hotkeys:

```python
import stickyMod.ui as ui
ui.sm_create()   # Create, with the current options
ui.sm_mirror()   # Mirror, with the current axis
ui.sm_copy()     # Copy To New Vertex
```
