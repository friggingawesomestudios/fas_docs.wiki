
## Creating a Sticky Mod

1. Select a vertex and press **Create Sticky Mod**.
2. Move, rotate, and scale the Sticky Mod to deform the area. Falloff Radius in the channel box grows or shrinks the affected area, and so does scaling the offset (the three circles). The two multiply together, and the circles grow with both. Falloff Radius Total shows the result.
3. Move the offset Control (the three circles) to determine what area of the mesh the Sticky Mod affects. The falloff is centered on the offset, not the vertex. Scaling the offset only changes the falloff, not the Sticky Mod or its keys.

The Sticky Mod and its offset can be keyed like any other Control. Since the rivet follows deformation, keys are relative to the surface.

### Sliding

Slide the offset around while the Sticky Mod is deformed for a sliding bulge/divot effect, such as for a finger sliding across skin. Don't pull the offset too far from the mesh, or it won't know where to deform, especially if other areas of the same mesh are nearby.

## Multiple Vertices

If you select multiple vertices:

- The Sticky Mod is created on the final selected vertex.
- All selected vertices have their weights flooded to 1, and all others 0.
- The weights are smoothed according to the Smooth Map value.
- Falloff Radius is set to 5000, and the offset is hidden, since those features aren't very useful when relying on a painted map.

These can be adjusted after creation. The weights can also be painted at any time: select the Sticky Mod or its mesh, press **Paint Deformer Weights**, and pick the Sticky Mod from the list, which opens Maya's Paint Attributes Tool on its softMod deformer.

## Paint Deformer Weights

Paint Deformer Weights always opens a list of the deformers on the selected mesh, even if there's only one, and paints the one you pick. With more than one mesh selected, each mesh's deformers are listed under its name. It opens even with nothing selected or nothing to paint, so the options are always there. With Sticky Mods selected, it lists just those, even on different meshes. With no mesh selected, it lists the deformers on the mesh of the selected deformer, or the one picked in the channel box. Sticky Mods are always listed. Right-click the button for the same list as a menu.

The **Paint Options** at the bottom of the list, and in the Weights menu, are all off by default. Changing one saves it and closes the list.

| Option | Description |
| --- | --- |
| Include Referenced Deformers | Lists deformers from a referenced file, such as the rig's own. Once anything is added on top of a referenced mesh, Maya can't paint them anymore, so they're greyed out. |
| Include Pre-Skin Deformers | Lists deformers below the skinCluster in the deformer stack, such as a rig's corrective blend shapes. |
| Include Other AnimPolish Deformers | Lists deformers that AnimPolish made, such as sculpts and smears. |
| Include Non-AnimPolish Deformers | Lists deformers that AnimPolish and Sticky Mod didn't make, such as clusters and delta mushes. |
| Categorize | Groups the list by deformer type, such as Blend Shape, Cluster, and Soft Mod. Each group follows the Sort order. |
| Sort | **Deformation Order** goes from the top of the deformer stack down, like INPUTS in the channel box. **Alphabetical** goes by name. |

To know which vertex was selected last, Sticky Mod enables Maya's Track Selection Order, and leaves it enabled. If symmetry is enabled, only the vertices you selected are used, not the ones on the opposite side.

## Nurbs Curves

Also works on a single point on a Nurbs Curve (IE: `curve1.u[2.5]`), such as for hair. Since a curve has no surface to get a rotation from, curve Sticky Mods only follow the point's position. They don't have a Follow Rotation attribute, and can't be mirrored.

## Channel Box Attributes

Every Sticky Mod has these in the channel box. They can be changed or keyed after creation.

| Attribute | Description |
| --- | --- |
| Envelope | Blends the deformation on and off. |
| Falloff Radius | Size of the affected area, in scene units. The offset circles scale with it. Scaling the offset multiplies it. |
| Falloff Radius Total (xOffScl) | Locked. Shows the falloff the softMod really gets: Falloff Radius times the offset's scale. |
| Follow Rotation | Blends between turning with the surface (1) and holding the rotation it was created with (0). Vertex Sticky Mods only. |
| Falloff Mode | Volume measures the falloff through space. Surface measures it along the mesh, so it doesn't affect nearby areas that aren't connected, such as the opposite lip. |
| Falloff Curve | None, Linear, Smooth, or Spline. Default is Smooth. |
| Offset Sphere | Shows or hides the offset circles. Called Offset Ctrl in older Sticky Mods, and renamed when they're updated. |
| Local Rotation Axis | Shows the Sticky Mod's local axes. |
| Visualization Mode | Displays the Sticky Mod as a Handle or a Nurbs Curve. The curve's shape and size come from Mod Style and Nurbs Scale, and can be changed with Update Selected. |
| Aim | Only added after using Aim Offset At Selection. Blends the aim on and off. See [Utilities](Sticky-Mod-Utilities). |

## Add Geo and Remove Geo

A Sticky Mod can deform multiple meshes, such as a shirt over a body. Select one or more Sticky Mods and the meshes, then press **Add Geo** or **Remove Geo**.

The rivet stays on the mesh the Sticky Mod was created on, so that mesh can't be removed. Use Delete instead.

## Common Buttons

The pill of round buttons at the top of the window. Buttons with a small arrow have a right-click menu. Settings can move them into a Common menu, hide them, or hide any one of them. See [Settings and Menus](Sticky-Mod-Settings-and-Menus#common-buttons).

| Button | Description |
| --- | --- |
| Paint Deformer Weights | See [Paint Deformer Weights](#paint-deformer-weights). Right-click for the deformers on the selected mesh and Paint Options. |
| Delete Sticky Mod/s | Deletes the selected Sticky Mods and all associated nodes. |
| Toggle Mute Sticky Mod/s | Mutes the selected Sticky Mods, or all Sticky Mods on the selected meshes, or all Sticky Mods in the scene if nothing is selected. Click again to unmute them. Right-click to mute or unmute without toggling. |
| Toggle Show/Hide Data | Hides the softMod and helper nodes of the selected Sticky Mods, or the ones on the selected meshes, from the channel box and outliner. With nothing selected, every Sticky Mod in the scene. If they're all hidden already, shows them again. Right-click to show or hide without toggling. |
| Select Deformer/s From Attribute | Selects the deformer of the attribute selected in the channel box, or of the selected Sticky Mod. |
| Select All Meshes With Sticky Mods | Selects every mesh with Sticky Mods on it. Right-click for **Select Sticky Mods On Selected Meshes**. |
| Settings | Opens the Settings window. |

## Delete

Select one or more Sticky Mods (or their offsets or rivets) and press the **Delete Sticky Mod/s** common button. This deletes the softMod deformer, the rivet, the offset, and all associated nodes. If the mesh's group, `stickyMods_Grp` or `stickyMods_Lay` are left empty, they're deleted too. Referenced Sticky Mods can't be deleted.

Use this instead of Maya's Delete key, so all associated nodes are cleaned up.
