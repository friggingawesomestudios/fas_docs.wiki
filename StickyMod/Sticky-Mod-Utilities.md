<!-- contents -->
**Contents**

- [Orient Offset To World](#orient-offset-to-world)
- [Orient Offset To Selected](#orient-offset-to-selected)
- [Restore Default Offset Orient](#restore-default-offset-orient)
- [Drive Offset Rotation With Selected](#drive-offset-rotation-with-selected)
- [Break Offset Rotation](#break-offset-rotation)
- [Aim Offset At Selection](#aim-offset-at-selection)
- [Mirror](#mirror)
- [Toggle Vis For All](#toggle-vis-for-all)
- [Select Driven Meshes](#select-driven-meshes)
- [Attach To New Vertex](#attach-to-new-vertex)
- [Copy To New Vertex](#copy-to-new-vertex)
- [Create Rivet](#create-rivet)
- [Sticky Mod List](#sticky-mod-list)
  - [Deformer Order](#deformer-order)
- [Convert SM2 To SM1 and Convert SM1 To SM2](#convert-sm2-to-sm1-and-convert-sm1-to-sm2)
<!-- /contents -->

Tools for existing Sticky Mods, such as aiming, orienting, mirroring, and toggling their visibility, plus Create Rivet. Most of them work with the Sticky Mod, its offset, or its rivet selected.

In the standalone tool, these are in the **Utilities** section. In AnimPolish, they're in the Sticky Mod Utilities menu, on the wrench button of the Sticky Mod toolbar or its right-click menu. See [Toolbars](AnimPolish-Basic-Use#toolbars).

## Orient Offset To World

Orients the offsets of the selected Sticky Mods to the world, setting their world rotation to 0, 0, 0. Keyed offsets get a key.

## Orient Offset To Selected

Orients the offsets of the selected Sticky Mods to match the last selected object. It's a one-time snap, so they don't follow the object after. Keyed offsets get a key.

## Restore Default Offset Orient

Sets the offset rotation of the selected Sticky Mods back to 0, the way they were oriented on creation. Keyed offsets get a key.

The three orient tools skip any offset whose rotation is driven by a constraint or a direct connection. Use Break Offset Rotation first.

## Drive Offset Rotation With Selected

Orient constrains the offsets of the selected Sticky Mods to the last selected object, with Maintain Offset on, so they rotate with it. Select the Sticky Mods first, then the object. Keys on the offset rotation are preserved, but have no effect until Break Offset Rotation is used.

## Break Offset Rotation

Disconnects whatever drives the offset rotation of the selected Sticky Mods, such as a constraint or a direct connection. Offsets without keys hold their current rotation, and keyed ones go back to their keys. A constraint left driving nothing is deleted, including the one from Drive Offset Rotation With Selected.

## Aim Offset At Selection

Aims the offsets of the selected Sticky Mods at the last selected object, and keeps them aiming as it moves. Select the Sticky Mods first, then the object. The offset's Z axis aims at the object, with Y up in world space.

- **Add Camera To Selection** adds the camera of the active viewport to the end of the selection, so Aim Offset At Selection can aim at it, such as for keeping a Sticky Mod oriented to camera.

The first time a Sticky Mod is aimed, it gets an **Aim** attribute (0 to 1) in the channel box. Key it to blend the aim off and on. Aiming it at a different object reuses the same nodes and swaps the target. The falloff center stays in place, and the offset's rotation is zeroed so it points directly at the object.

A Sticky Mod can't be aimed at anything inside its own hierarchy, since that would create a cycle. Sticky Mods made in Sticky Mod 1 are aimed once, without a live aim.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the Sticky Mod's position and painted weights mirrored. Its rotations and other attribute values are copied as they are, from the current frame, and nothing is keyed.

- **Across Undeformed Axis** determines which axis of the undeformed mesh Mirror flips across (X, Y, or Z), so the pose on the current frame doesn't matter. Most characters are symmetrical across X. In AnimPolish, it's the **Mirror Across Undeformed Axis** submenu instead.
- The opposite vertex is the one closest to the mirrored position on the undeformed mesh. Painted weights are mirrored by closest point.
- Caches, like Alembic, don't have an undeformed mesh, so Mirror uses the mesh's shape on the current frame instead. Use it on a frame where the mesh is symmetrical.
- The new Sticky Mod is named with the Naming parameters, and follows Create Layer and Hide Data.

Works reliably on symmetrical, skinned meshes. Otherwise, results vary. Only works on Sticky Mods made on a vertex in Sticky Mod 2.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_Lay` if it exists, otherwise `stickyMods_Grp`.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo. To go the other way, right-click the Common Button **Select All Meshes With Sticky Mods** and select **Select Sticky Mods On Selected Meshes**.

## Attach To New Vertex

Moves the selected Sticky Mod's rivet to the selected vertex (or curve point) on the same mesh. Its offset, pose, keys, and weights are preserved. Select 1 Sticky Mod and 1 vertex.

Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Copies the selected Sticky Mod to each selected vertex (or curve point), with its color, display, attribute values, offset, pose, and keys. The vertices can be on any mesh. Select 1 Sticky Mod and the vertices to copy it to.

Painted weights are only copied on the same mesh, since the map only fits the mesh it was painted on. A copy on a different mesh gets no map, and if the Sticky Mod was made on multiple vertices, it gets the Falloff Radius from the UI instead of 5000. The copies are named with the Naming parameters.

## Create Rivet

Pins a locator to the selected vertex that follows deformation, using the same rivet as Sticky Mods, without a softMod. Select 1 vertex. The locator is named `<mesh>_Riv`, and follows every deformer on the mesh.

## Sticky Mod List

The **List** section lists every Sticky Mod in the scene under its mesh, in deformation order. Meshes are in alphabetical order, and each mesh's Sticky Mods follow the same order as Maya's List All Inputs window. A Sticky Mod on multiple meshes is listed under each. Namespaces are only shown when two names would look the same without them. Sticky Mods made in Sticky Mod 1 are marked ‘(SM1)’.

| Control | Description |
| --- | --- |
| Refresh List | Updates the list. The list also updates when the section is opened and after most Sticky Mod actions. Use it after changing the scene in other ways. |
| Filter | Only shows Sticky Mods and meshes with this text in their name. If a mesh name contains it, every Sticky Mod on that mesh is shown. The button next to it clears the field. |
| List | Click a Sticky Mod or mesh to select it, and Shift-click or Ctrl-click to select multiple. Double-click a mesh to select all its Sticky Mods, or a Sticky Mod to frame it in the viewport. |
| Up and down arrows | Move the selected Sticky Mods one spot up or down their mesh's deformer stack. Up means they're evaluated later. See [Deformer Order](#deformer-order). |
| Move To Top | Moves the selected Sticky Mods to the top of their mesh's deformer stack, so they're evaluated last. Multiple Sticky Mods keep their order. |
| Jump To Selected | Refreshes the list, selects the rows of the meshes and Sticky Mods selected in the scene, and scrolls to the first one. |
| Launch Maya's List All Inputs Window | Opens Maya's List of input operations window for the first mesh selected in the list, where deformers can also be dragged into a new order. Deformers with their data hidden aren't shown in it. |
| Gray Out Muted Sticky Mods | Shows muted Sticky Mods in gray in the list. Standalone only. In AnimPolish, muted Sticky Mods are always gray. |
| Highlight Active On Current Frame | Shows a Sticky Mod in yellow when its Envelope is keyed and above 0 on the current frame. AnimPolish only. |
| List Height | How tall the Sticky Mod List is. ‘Short’ is half of ‘Medium’, and ‘Tall’ is half again. |

### Deformer Order

The arrows and Move To Top reorder the Sticky Mods selected in the list. With nothing selected in the list, the Sticky Mods selected in the scene are moved instead. Referenced deformers, such as a rig's skinCluster, can't be moved, and nothing can be moved below them.

New deformers are added to the top of the stack, so anything added to a mesh after its Sticky Mods (such as a delta mush or your own sculpts) deforms the mesh after the Sticky Mods do. The Sticky Mods then sit off the surface by however much the new deformer moved it. Move To Top moves the Sticky Mods back to the top and reconnects their rivets, so they sit on the surface and follow along with everything below them.

## Convert SM2 To SM1 and Convert SM1 To SM2

Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 or Sticky Mod 2 node setup. The Sticky Mod, its offset, keys, weights, and aim are preserved, and nothing moves. In the standalone tool, these are in the General menu. In AnimPolish, they're at the bottom of the Sticky Mod Utilities menu.

To build new Sticky Mods with the Sticky Mod 1 setup from the start, turn on **Use Sticky Mod 1 Tech** in Settings. See [How It Works](Sticky-Mod-How-It-Works) for the difference between the two.
