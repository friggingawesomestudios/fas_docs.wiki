<!-- contents -->
**Contents**

- [Creating a Sticky Mod](#creating-a-sticky-mod)
  - [Sliding](#sliding)
- [Multiple Vertices](#multiple-vertices)
- [Paint Deformer Weights](#paint-deformer-weights)
  - [Paint Deformer Weights Options](#paint-deformer-weights-options)
- [Nurbs Curves](#nurbs-curves)
- [Channel Box Attributes](#channel-box-attributes)
- [Add Geo and Remove Geo](#add-geo-and-remove-geo)
- [Common Buttons](#common-buttons)
- [Delete](#delete)
<!-- /contents -->

## Creating a Sticky Mod

1. Select a vertex and press **Create Sticky Mod**, which uses the parameters from the UI. See [Creation Options](Sticky-Mod-Creation-Options).
2. Move, rotate, and scale the Sticky Mod to deform the area. Falloff Radius grows or shrinks the affected area, and so does scaling the offset sphere (the three circles). The two multiply together, and the sphere grows with both, so it always shows how big the falloff is. Falloff Radius Total in the channel box shows the result.
3. Move the offset control to determine what area of the mesh the Sticky Mod affects. The falloff is centered on the offset, not the vertex. Scaling the offset only changes the falloff, not the Sticky Mod or its keys.

The Sticky Mod and its offset can be keyed like any other control. Since the rivet follows deformation, keys are relative to the surface.

### Sliding

Slide the offset around while the Sticky Mod is deformed for a sliding bulge/divot effect, such as for a finger sliding across skin. Don't pull the offset too far from the mesh, or it won't know where to deform, especially if other areas of the same mesh are nearby.

## Multiple Vertices

If you select multiple vertices:

- The Sticky Mod is created on the final selected vertex.
- All selected vertices have their weights flooded to 1, and all others 0.
- The weights are smoothed according to the Smooth Map value.
- Falloff Radius is set to 5000, and the offset sphere is hidden, since those features aren't very useful when relying on a painted map.

These can be adjusted after creation. The weights can also be painted at any time: Select the Sticky Mod or its mesh, press the Common Button **Paint Deformer Weights**, and select the Sticky Mod from the list. This opens Maya's Paint Attributes Tool on its softMod deformer.

To know which vertex was selected last, Sticky Mod turns on Maya's Track Selection Order, and leaves it on. If symmetry is on, only the vertices you selected are used, not the ones on the opposite side.

## Paint Deformer Weights

The Common Button **Paint Deformer Weights** lists the paintable deformers on the selected meshes, channel box attributes, or Sticky Mods, and paints the one you select from the list. Right-click it for the same list as a menu.

- With multiple meshes selected, each mesh's deformers are listed under its name.
- With Sticky Mods selected, only those are listed, even if they're on different meshes.
- With a deformer selected in the scene or the channel box instead of a mesh, the deformers on its mesh are listed.
- Sticky Mods are always listed, and the list shows how many deformers the Paint Deformer Weights Options hid.
- Deformers that Maya can't paint are greyed out. If Sticky Mod can reorder them so Maya can paint them, the list has a **Fix Stack So Maya Can Paint Them** item.

### Paint Deformer Weights Options

At the bottom of the list, and in the Weights menu. They determine which deformers Paint Deformer Weights lists, and in what order. Changing one saves it.

| Option | Description |
| --- | --- |
| Native Map List | Lists the maps the way Maya's own paint menu does, grouped by node type and named like ‘cluster1-weights’. Turns off Sticky Mod's names and grouping, along with the other options. With Sticky Mods selected, it lists their meshes. |
| Include Referenced Deformers | Lists deformers from referenced meshes, such as skin clusters on a rig. Once anything is added on top of a referenced mesh, Maya can't paint them anymore, so they're greyed out. |
| Include Pre-Skin Deformers | Lists deformers below the skinCluster in the deformer stack, such as a rig's corrective blend shapes. |
| Include Other AnimPolish Deformers | Lists deformers that AnimPolish made, such as Sculpts and Smears. |
| Include Non-AnimPolish Deformers | Lists deformers that AnimPolish and Sticky Mod didn't make, such as clusters and delta mushes. |
| Categorize | Groups the list by deformer type, such as Blend Shape, Cluster, and Soft Mod. Each group follows the Sort order. |
| Sort | The order of the deformers in the list. **Deformation Order** goes from the top of the deformer stack down, like INPUTS in the channel box. **Alphabetical** goes by name. |

## Nurbs Curves

A Sticky Mod can also be created on a single point on a Nurbs Curve, like ‘curve1.u[2.5]’, such as for hair. Since a curve has no surface to get a rotation from, curve Sticky Mods only follow the point's position. They don't have a Follow Rotation attribute, and can't be mirrored.

## Channel Box Attributes

Every Sticky Mod has these in the channel box. They can be changed or keyed after creation.

| Attribute | Description |
| --- | --- |
| Envelope | Blends the deformation on and off. |
| Falloff Radius | Size of the affected area, in scene units. The offset sphere scales with it. Scaling the offset multiplies it. |
| Falloff Radius Total (xOffScl) | Locked. Shows the falloff the softMod really gets: Falloff Radius times the offset's scale. |
| Follow Rotation | Blends between turning with the surface (1) and holding the rotation it was created with (0). Vertex Sticky Mods only. |
| Falloff Mode | Volume measures the falloff through space. Surface measures it along the mesh, so it doesn't affect nearby areas that aren't connected, such as the opposite lip. |
| Falloff Curve | ‘None’, ‘Linear’, ‘Smooth’, or ‘Spline’. Default is ‘Smooth’. |
| Offset Sphere | Shows or hides the offset sphere. Older Sticky Mods call it Offset Ctrl until Update Selected or Rename Selected renames it. |
| Local Rotation Axis | Shows or hides the Sticky Mod's local axes. |
| Visualization Mode | Displays the Sticky Mod as a Handle or a Nurbs Curve. The curve's shape and size come from Mod Style and Nurbs Scale, and can be changed with Update Selected. |
| Aim | Only added after using Aim Offset At Selection. Blends the aim on and off. See [Utilities](Sticky-Mod-Utilities#aim-offset-at-selection). |

## Add Geo and Remove Geo

A Sticky Mod can deform multiple meshes, such as a shirt over a body. Select one or more Sticky Mods and the meshes, then press **Add Geo** to add the selected meshes to the selected Sticky Mods, or **Remove Geo** to remove them.

The rivet stays on the mesh the Sticky Mod was created on, so that mesh can't be removed. Delete the Sticky Mod instead.

## Common Buttons

The round buttons in the pill at the top of the UI. Right-click a button for more options, where it has them. In Settings, they can be moved into a Common menu, hidden all together, or hidden one at a time. See [Settings and Menus](Sticky-Mod-Settings-and-Menus#common-buttons).

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, channel box attributes, or Sticky Mods. See [Paint Deformer Weights](#paint-deformer-weights). Right-click for the list as a menu, and the Paint Deformer Weights Options. |
| Delete Sticky Mod/s | Deletes the selected Sticky Mods and all associated nodes. See [Delete](#delete). |
| Toggle Mute Sticky Mod/s | Mutes or unmutes the selected Sticky Mods, or the ones on the selected meshes. With nothing selected, it runs on every Sticky Mod in the scene. Right-click to **Mute** or **Unmute** without toggling. |
| Toggle Show/Hide Data | Shows or hides the softMod and helper nodes of the selected Sticky Mods, or the ones on the selected meshes. With nothing selected, it runs on every Sticky Mod in the scene. Right-click to **Show Data** or **Hide Data** without toggling. |
| Select Deformer/s From Attribute | Selects the deformer node of the attribute selected in the channel box, or of the selected Sticky Mods. |
| Select All Meshes With Sticky Mods | Selects all meshes with Sticky Mods on them. Right-click for **Select Sticky Mods On Selected Meshes**. |
| Settings | Opens the Sticky Mod Settings window. |

## Delete

Select one or more Sticky Mods (or their offsets or rivets) and press the Common Button **Delete Sticky Mod/s**. This deletes the softMod deformer, the rivet, the offset, and all associated nodes. If the mesh's group, `stickyMods_Grp`, or `stickyMods_Lay` is left empty, it's deleted too. Referenced Sticky Mods can't be deleted.

Use this instead of Maya's Delete key, so all associated nodes are cleaned up. In AnimPolish, use the Common Button **Delete AnimPolish Systems**.
