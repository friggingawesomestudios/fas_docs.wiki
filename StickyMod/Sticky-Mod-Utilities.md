
Tools for existing Sticky Mods. Most of them work with the Sticky Mod, its offset, or its rivet selected.

In AnimPolish, these are in the Sticky Mod Utilities menu, on the wrench icon of the Sticky Mod toolbar or its right-click menu. See [Toolbars](AnimPolish-Basic-Use#toolbars).

## Orient Offset To World

Orients the offsets of the selected Sticky Mods to the world, setting their world rotation to 0, 0, 0. Keyed offsets get a key.

## Orient Offset To Selected

Orients the offsets of the selected Sticky Mods to match the last selected object. It's a one-time snap, so they don't follow the object after. Keyed offsets get a key.

## Restore Default Offset Orient

Sets the offset rotation of the selected Sticky Mods back to 0, the way they were oriented on creation. Keyed offsets get a key.

The three orient buttons skip any offset whose rotation is driven by a constraint or a direct connection. Use Break Offset Rotation first.

## Drive Offset Rotation With Selected

Orient constrains the offsets of the selected Sticky Mods to the last selected object, with Maintain Offset on, so they rotate with it. Select the Sticky Mods first, then the object. Keys on the offset rotation are preserved, but have no effect until Break Offset Rotation is used.

## Break Offset Rotation

Disconnects whatever drives the offset rotation of the selected Sticky Mods, such as a constraint or a direct connection. Offsets without keys hold their current rotation, and keyed ones go back to their keys. A constraint left driving nothing is deleted, including the one from Drive Offset Rotation With Selected.

## Aim Offset At Selection

Aims the offsets of the selected Sticky Mods at the last selected object, and keeps them aimed at it as it moves. Select the Sticky Mods first, then the object. The offset's Z axis aims at the object, with Y up in world space.

- **Add Camera To Selection** adds the camera of the active viewport to the end of the selection, such as for keeping a Sticky Mod oriented to camera.

The first time a Sticky Mod is aimed, it gets an **Aim** attribute (0 to 1) in the channel box that blends the aim on and off, and can be keyed. Aiming it at a different object reuses the same nodes and swaps the target. The falloff center stays in place, and the offset's rotation is zeroed so it points directly at the object.

A Sticky Mod can't be aimed at anything inside its own hierarchy, since that would create a cycle. Sticky Mods made in Sticky Mod 1 are aimed once, without a live aim.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the Sticky Mod's position and painted weights mirrored, and its rotations and settings copied as they are. Values are taken from the current frame, and the new Sticky Mod has no keys.

- **Across Undeformed Axis** determines which axis of the undeformed mesh Mirror flips across (X, Y, or Z), so the pose on the current frame doesn't matter. Most characters are symmetrical across X.
- The opposite vertex is the one closest to the mirrored position on the undeformed mesh. Painted weights are mirrored by closest point.
- Caches (IE: Alembic) don't have an undeformed mesh, so Mirror uses the mesh's shape on the current frame instead. Use it on a frame where the mesh is symmetrical.

Works reliably on symmetrical, skinned meshes. Otherwise, results vary. Only works on Sticky Mods made on a vertex in Sticky Mod 2.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_Lay` if it exists, otherwise `stickyMods_Grp`.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo. To go the other way, right-click the Select All Meshes With Sticky Mods common button and select **Select Sticky Mods On Selected Meshes**.

## Attach To New Vertex

Moves a Sticky Mod's rivet to another vertex (or curve point) on the same mesh. Its offset, pose, keys, and weights are preserved. Select 1 Sticky Mod and 1 vertex.

Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Makes a copy of a Sticky Mod on each selected vertex (or curve point), with the same settings, color, offset, pose, and keys. The vertices can be on any mesh. Select 1 Sticky Mod and the vertices to copy it to.

Painted weights are copied when the new vertex is on the same mesh. On a different mesh, the copy uses the Falloff Radius field instead, since the map only fits the mesh it was painted on.

## Create Rivet

Creates a locator on the selected vertex that follows deformation, using the same rivet as Sticky Mods, without a softMod. Select 1 vertex.

## List

Lists every Sticky Mod in the scene under the mesh it's on. Meshes are in alphabetical order, and each mesh's Sticky Mods are in deformation order, the same order as Maya's List All Inputs window. A Sticky Mod on multiple meshes is listed under each. Namespaces are only shown when two names would look the same without them. Sticky Mods made in Sticky Mod 1 are marked `(SM1)`.

- Click a Sticky Mod to select it, or click a mesh to select the mesh. Shift-click or Ctrl-click to select multiple.
- Double-click a mesh to select every Sticky Mod under it in the list. Double-click a Sticky Mod to frame it in the viewport.
- **Jump To Selected** refreshes the list, then highlights the rows of the meshes and Sticky Mods selected in the scene, and scrolls to the first one.
- Muted Sticky Mods are shown in gray. Turn off **Gray Out Muted Sticky Mods** to show them like the rest.
- **List Height** determines how tall the list is. Short is half of Medium, and Tall is half again.
- **Filter** only shows Sticky Mods whose name contains this text. If a mesh name contains it, every Sticky Mod on that mesh is shown. The button next to it clears the field.
- The list updates when the section is opened and after most actions. Use **Refresh List** after changing the scene in other ways.

### Deformer Order

The buttons under the list reorder the Sticky Mods selected in the list in their mesh's deformer stack. With nothing selected in the list, the Sticky Mods selected in the scene are moved instead.

- The **up and down arrows** move them one spot, up toward the top of the stack (evaluated later) or down.
- **Move To Top** moves them above everything else on the mesh, so they're evaluated last. Multiple Sticky Mods keep their order.
- **Launch Maya's List All Inputs Window** opens Maya's List of input operations window for the first mesh selected in the list, where deformers can also be dragged into a new order. Deformers with their data hidden aren't shown in it.
- Referenced deformers, such as a rig's skinCluster, can't be moved, and nothing can be moved below them.

New deformers are added to the top of the stack, so anything added to a mesh after its Sticky Mods (such as a delta mush or your own sculpts) deforms the mesh after the Sticky Mods do. The Sticky Mods then sit off the surface by however much the new deformer moved it. Move To Top moves the Sticky Mods back to the top and reconnects their rivets, so they sit on the surface and follow along with everything below them.

## Convert SM2 To SM1 and Convert SM1 To SM2

In the General menu. Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 or Sticky Mod 2 node setup. The Sticky Mod, its offset, keys, weights, and aim are preserved, and nothing moves. To build new Sticky Mods with the Sticky Mod 1 setup from the start, enable **Use Sticky Mod 1 Tech** in Settings. See [How It Works](Sticky-Mod-How-It-Works) for the difference between the two.
