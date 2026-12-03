<!-- contents -->
**Contents**

- [Sculpting](#sculpting)
- [Applying](#applying)
- [Editing](#editing)
- [Blend Sculpt](#blend-sculpt)
- [Silhouette Lattice](#silhouette-lattice)
- [Finding Sculpts](#finding-sculpts)
- [Examples](#examples)
<!-- /contents -->

```python
import animPolish2.sculptPose as sculptPose
```

Sculpt meshes end in `_Scu` and have an `origGeo` attribute with the mesh they came from. Sculpt attributes are described in [API](AnimPolish-API#attribute-names). With Show Space In Attr on, sculpt Nice names end in ` | Local` or ` | World`. Strip that with `re.sub(sculptPose.SPACE_TAG, '', nice)` before splitting a Nice name on ` | `. No function reads the space from the name.

Every `_sel` function below is a single undo. `curve` is one of `'Linear'`, `'Spline'`, `'Ease In/Out'`, or `'Stepped'`. `ihi` is Hide Data, and `local` is Local space, which needs Maya 2025+.

The [Higher Deformation Warning](AnimPolish-Sculpt#higher-deformation-warning) doesn't show in batch mode, such as mayapy. There, new standard sculpts start a new blendShape on top, new P2P sculpts move their level to the top of the stack, and edits extract the higher deformation.

## Sculpting

| Function | Description |
| --- | --- |
| `sculpt_sel(vis=True, shade=True)` | Starts a sculpt on each selected mesh, the same as the Sculpt button. `vis` hides the originals. `shade` is a color name from Shader Colors, like `'teal'`, or `False` to keep the mesh's shader. |
| `sculptFromZero_sel(vis=True, shade=True, lv=1, mode=1)` | Sculpt From Zero. `mode` is 1 for All Sculpts, 2 for Standard, 3 for P2P, or 4 for Current P2P Lv, which uses `lv`. |
| `start_sculpts(geos, vis=True, shade=True, edit=None, without=None)` | Starts sculpts on a list of meshes, selects the sculpt meshes, and returns them, as one undo. |
| `sculpt(geo, vis=True, shade=True, edit=None, without=None)` | Makes the sculpt mesh for one mesh and returns it. `without` is a list of deformers to leave out, and `edit` is a sculpt attribute to edit. Not an undo chunk on its own. |
| `abortSculpt()` | Deletes the selected sculpt meshes, or all of them if nothing is selected, after a confirm if there's more than one. |
| `wip_sculpts()` | Every sculpt mesh in progress. |
| `selectSculpts()` | Selects them. |

## Applying

| Function | Description |
| --- | --- |
| `apply_sel(ihi=True, prefix='Sculpt', blend_in=0, hold=0, blend_out=0, curve='Linear', local=False, target=None)` | Applies the selected sculpt meshes as standard sculpts, or every sculpt in progress if nothing is selected. With `blend_in` or `blend_out` above 0, they're keyed around the current frame. `target` is the Blend Shape menu's choice: a sculpt blendShape's name, `sculptPose.NEW_PICK` for Create New, or `None` for each mesh's top one. |
| `apply_p2p_sel(lv=1, ihi=True, curve='Linear', local=False, name=None)` | Applies them as P2P sculpts on level `lv`, and re-keys the level. `name` is the Name field, and only names a level that doesn't exist yet. |
| `applyEdit_sel(ihi=True, local=False)` | Apply Edit, on the selected edit sculpt meshes, or all of them if nothing is selected. |
| `apply(scu, mode='standard', lv=1, ihi=True, prefix='Sculpt', curve='Linear', local=False, num=None, top=False, target=None)` | Applies one sculpt mesh. `mode` is `'standard'` or `'p2p'`. `num` is the number in the attribute name, used if it's free, so sculpts applied together on multiple meshes match. `top` is the Higher Deformation Warning's choice when the blendShape has deformation above it: `'extract'`, `'new'` (standard only), or `'move'`. `target` is the same as in `apply_sel`. Returns `(geo, attr)`, or `None`. Not an undo chunk on its own, and doesn't key standard sculpts. |
| `newStandard_sel(ihi=True)` | New Sculpt Deformer. Starts a new standard sculpt blendShape on top of each selected mesh, named like `body_GEO_sculpt_1_Bs`, and returns them. New standard sculpts go in it from then on. |
| `key_sculpt(geo, a, fr, blend_in=0, hold=0, blend_out=0, curve='Linear')` | Keys a standard sculpt to 1 on frame `fr`, blending in and out. |
| `createP2PZero_sel(lv, curve='Linear')` | Create P2P Zero on the selected meshes. |
| `createP2PHold_sel(lv=1, ihi=True, curve='Linear')` | Create P2P Hold on the selected meshes. |
| `editSculpt_sel(vis=True, shade=True)` | Edit Sculpt, for the one sculpt selected in the channel box. |

```python
import maya.cmds as cmds
import animPolish2.sculptPose as sculptPose

scu = sculptPose.start_sculpts(['body_GEO'])[0]
# ... sculpt body_GEO_1_Scu ...
cmds.select(scu)
sculptPose.apply_sel(blend_in=4, hold=2, blend_out=4, curve='Ease In/Out')
```

## Editing

| Function | Description |
| --- | --- |
| `delete_sel(curve='Linear')` | Deletes the sculpts selected in the channel box from each selected mesh that has them, after asking when it's more than one mesh. A selected P2P envelope deletes its whole level. Levels that still have sculpts are re-keyed with `curve`. |
| `delete(geo, a)` | Deletes one sculpt attribute with its target and keys. |
| `update_curves_sel(curve='Linear')` | The Key Curves Update button. Gives the sculpts selected in the channel box new key tangents, or every keyed sculpt on the selected meshes if none are selected there. |
| `update_keys_sel(blend_in=0, hold=0, blend_out=0, curve='Linear')` | The update icon at the end of the Blend In / Hold / Blend Out row. Re-keys the standard sculpts selected in the channel box around the frame each one is fully on. P2P sculpts are skipped, since they're keyed by their level. |
| `rename_sel(prefix)` | Gives the standard sculpts selected in the channel box a new prefix, like `'Sculpt \| Fr 12 1'` to `'Smile \| Fr 12 1'`. Only the Nice name changes. |
| `rename_level_sel(lv, name)` | Rename, next to the P2P Name field. Renames P2P level `lv` on the selected meshes, or takes its name off with `''`. Returns the meshes it renamed. |
| `rename_level(geo, lv, name)` | The same for one mesh: The level's envelope, sculpt attributes, Nice names, and blendShapes. Returns `False` if a blendShape is referenced. |
| `rename_standard(geo, bs, name)` | Renames a standard sculpt blendShape. Returns the new name, or `None` if it's referenced. |
| `sync_sel()` | Update Sculpt Names From Current Frames, on the selected meshes, or on every mesh with sculpts if nothing is selected. |
| `setSpace_sel(local)` | Set To Local (`True`) or Set To World (`False`) on the sculpts selected in the channel box. A selected P2P envelope sets its whole level, and with no channels selected it sets every sculpt on the selected meshes, both after asking. Each sculpt is converted on its own frame, so it looks the same there. |
| `set_space(geo, a, local)` | The same for one sculpt. Run it on the sculpt's frame. Returns `True` if anything changed, or `None` if the mesh is collapsed flat under the sculpt and it stays World. |
| `spaceName_sel(show=None)` | What toggling Show Space In Attr runs. Adds ` \| Local` or ` \| World` to the end of the sculpt names selected in the channel box, or takes it off with `show=False`. A selected P2P envelope stands for its whole level, and with no channels selected it does every sculpt on the selected meshes. `None` reads the checkbox. Returns how many it renamed. |
| `space_name(geo, a, local, show=None)` | The same for one sculpt, with `local` as its space. Returns `True` if the name changed. |
| `mirror_sel(direction='+X to -X', ihi=True)` | Mirrors the sculpts selected in the channel box. Directions are in `sculptPose.MIRRORS`. |
| `restack_sel()` | Move Sculpts To Top of Deformer Stack, on the selected meshes. |
| `jump_sel()` | Jump To Frame. Goes to the frame the sculpt selected in the channel box is keyed fully on, or the frame in its name if it isn't keyed. A mesh with only one sculpt doesn't need it selected. |
| `restack(geo)` | Moves one mesh's sculpt blendShapes back to the top of the stack, in the same order. |
| `move_to_top(geo, bs)` | Moves one sculpt blendShape to the top of the stack. Local sculpts it moves past can shift. |
| `sortCB(geos=None)` | Sorts the sculpt attributes in the channel box, on `geos` or the selected meshes. |
| `export_sel(path)` | Saves the sculpts selected in the channel box, or all of them on the one selected mesh, to a .json file. |
| `import_sel(path, at_current=False, ihi=True, curve='Linear')` | Loads a file onto the selected meshes. |

## Blend Sculpt

| Function | Description |
| --- | --- |
| `engage_sel(mode, direction='+X to -X', sculpt=None, smeared='Last Frame', frame=None, smoothness=1.0, style='Replace', existing=None)` | Engage Blend on the selected sculpt meshes. `mode` is the Blend To choice, one of `sculptPose.BLEND_MODES`, `direction` is for Mirror In-Progress Sculpt, `sculpt` is the attribute for Custom Sculpt, and `smeared` (one of `sculptPose.SMEARED`), `frame` (for `'Custom'`), and `smoothness` (Directional Shaping Smoothness) are for Smeared. `style` is the Blend Style, one of `sculptPose.BLEND_STYLES`, for Previous/Next Sculpt and Custom Sculpt. Blends already on them are committed or aborted first, by `existing` (`'Commit'` or `'Abort'`), or it asks. Returns how many engaged. |
| `set_blend(nodes, value)` | The Blend slider. Sets the blends, from `blend_nodes()` or `blends_on()`, to `value`: 0 to 1, or -1 (previous) to 1 (next) for Previous/Next Sculpt. Values past that range work too. |
| `blend_value(bs)` | A blend's Blend slider value. |
| `update_blends(nodes, mode, direction='+X to -X', sculpt=None, smeared='Last Frame', frame=None, smoothness=1.0, style='Replace')` | Update Blend. Remakes the blends with a new Blend To or Blend Style, preserving their value and painted weights. |
| `commit_sel()` | Commit Blend, on the blends of the selected sculpt meshes, or every blend if nothing is selected, after asking if there's more than one. |
| `abort_sel()` | Abort Blend, on the blends of the selected sculpt meshes, or every blend if nothing is selected. |
| `blend_nodes()` | The temporary blendShapes of every engaged blend. |
| `blends_on(meshes)` | The temporary blendShapes of the blends on these sculpt meshes. |
| `sel_blends()` | The blends on the selected sculpt meshes, or every blend if nothing is selected. |
| `blend_mesh(node)` | The sculpt mesh a blend is on, given its temporary blendShape. |
| `blend_mode(bs)`, `blend_style(bs)`, `blend_opts(bs)` | The Blend To a blend was made with, its Blend Style (`None` for modes without one), and a dict of the mode's own UI parameters, like Mirror's direction. |

Each sculpt mesh with a blend gets a locked `blend_sculpt` attribute that only shows the Blend slider's value. Set the blend with `set_blend`, not with that attribute.

## Silhouette Lattice

```python
import animPolish2.sculptLattice as sculptLattice
```

| Function | Description |
| --- | --- |
| `engage_sel(density=4, pad=6, falloff=0.5, space='Camera', camera='Active Viewport', ctrls=True, existing=None, deformed=None)` | Engage Lattice on the selected meshes or curves, or on every sculpt in progress if nothing is selected. With verts selected, it only covers those and fades out around them. `space` is `'Camera'`, `'World'`, or `'Object'`, `pad` is Padding %, and `ctrls` is Create Controls. `existing` (`'Add'`, `'Commit'`, or `'Abort'`) handles lattices already on them, and `deformed=True` goes ahead on meshes with other deformers, or it asks. Returns the lattice group. |
| `update_sel(density=4, pad=6, falloff=0.5, space=None, camera='Active Viewport', ctrls=None)` | Update Lattice. Gives the selected lattices, or the ones on the selected meshes, or all of them if nothing is selected, a new Density, Padding %, and Falloff while preserving their shape. `space` moves them to another Space, and `ctrls` adds (`True`) or removes (`False`) their controls. `None` leaves either as it is. Returns how many it updated. |
| `commit_sel()` | Commit Lattice. Bakes the lattices into the selected meshes, or into every mesh with one if nothing is selected. Meshes with other deformers, and curves with other history, are skipped. Sculpt meshes can always be committed. Returns how many it committed. |
| `abort_sel()` | Abort Lattice. Removes the lattices without keeping what they did. |

## Finding Sculpts

| Function | Returns |
| --- | --- |
| `is_sculpt(a)` | `True` if the attribute name is a sculpt. |
| `sculpt_attrs(geo, lv=None, p2p=None)` | The mesh's sculpt attributes. `p2p=True` for only P2P, `False` for only standard, and `lv` for one level. |
| `attr_frame(a)` | The frame in a sculpt attribute's name. |
| `attr_level(a)` | The P2P level, or `None` for a standard sculpt. |
| `attr_level_name(a)` | The level name in a P2P sculpt or envelope attribute, or `''` if it has none. |
| `level_env(geo, lv)` | The mesh's envelope attribute for a P2P level, whatever its name, or `None`. |
| `level_name(geo, lv)` | The name of a P2P level on the mesh, or `''`. |
| `is_local_sculpt(geo, a)` | `True` if the sculpt is Local. |
| `local_sculpts()` | `(geo, attr)` for every Local sculpt in the scene. |
| `is_wip(node)` | `True` if the node is a sculpt mesh in progress. |
| `sculpt_nodes(geo, which=None)` | The mesh's sculpt blendShapes. `which` is `'standard'` or `'p2p_lv1'`. |
| `standard_nodes(geo)` | The mesh's standard sculpt blendShapes, with the top of the stack first. |
| `higher_deformation(geo, bs)` | `True` if something above the blendShape changes how its sculpts come out: another deformer, or a sculpt blendShape with Local sculpts. |
| `targets_of(geo, a)` | The `(blendShape, index)` of the targets the attribute drives. |
| `deltas_of(geo, a)` | The sculpt's deltas on this frame, as `{vertex id: (x, y, z)}`. |
| `buried(geo)` | `True` if other deformers sit above the mesh's sculpts. |

## Examples

Turns every sculpt on a mesh off:

```python
geo = 'body_GEO'
for a in sculptPose.sculpt_attrs(geo):
	cmds.setAttr(f'{geo}.{a}', 0)
```

Applies a standard sculpt on every selected mesh and keys it over 6 frames:

```python
cmds.select(['body_GEO', 'shirt_GEO'])
sculptPose.sculpt_sel()
# ... sculpt ...
sculptPose.selectSculpts()
sculptPose.apply_sel(blend_in=3, blend_out=3)
```
