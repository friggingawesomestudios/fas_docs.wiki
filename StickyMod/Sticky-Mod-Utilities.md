
Tools for existing Sticky Mods. Most of them work with the Sticky Mod, its offset, or its rivet selected.

## Aim Offset At Selection

Aims the offsets of the selected Sticky Mods at the last selected object, and keeps them pointed at it as it moves. Select the Sticky Mods first, then the object. The offset's Z axis aims at the object, with Y up in world space.

- **Add Camera To Selection** adds the camera of the active viewport to the end of the selection, such as for keeping a Sticky Mod oriented to camera.

The first time a Sticky Mod is aimed, it gets an **Aim** attr (0 to 1) in the channel box that blends the aim on and off. Key it to turn the aim off and on. Aiming it at a different object reuses the same nodes and swaps the target. The falloff center stays in place, and the offset's rotation is zeroed so it points directly at the object.

A Sticky Mod can't be aimed at anything inside its own hierarchy, since that would create a cycle. Sticky Mods made in Sticky Mod 1 are aimed once, without a live aim.

## Orient Offset To World

Orients the offsets of the selected Sticky Mods to the world, setting their world rotation to 0, 0, 0.

## Orient Offset To Selected

Orients the offsets of the selected Sticky Mods to match the last selected object. It's a one-time snap, so they don't follow the object after. Keyed offsets get a key.

## Restore Default Offset Orient

Sets the offset rotation of the selected Sticky Mods back to 0, the way they were oriented when made. Keyed offsets get a key.

## Drive Offset Rotation With Selected

Orient constrains the offsets of the selected Sticky Mods to the last selected object, with Maintain Offset on, so they turn with it. Select the Sticky Mods first, then the object. Keys on the offset rotation get set aside on the constraint, and come back with Restore Default Offset Rotation Driver. While the constraint is on, the orient buttons above leave that offset alone.

## Restore Default Offset Rotation Driver

Deletes the orient constraint made by Drive Offset Rotation With Selected on the selected Sticky Mods, and brings back the offset rotation keys, or the rotation it had before.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the Sticky Mod's position and painted weights mirrored, and its rotations and settings copied as they are. Values are taken from the current frame, and the new Sticky Mod has no keys.

- **Across Undeformed Axis** sets which axis of the undeformed mesh Mirror flips across (X, Y, or Z), so the pose on the current frame doesn't matter. Most characters are symmetrical across X.
- The opposite vertex is the one closest to the mirrored position on the undeformed mesh. Painted weights are mirrored by closest point.
- Caches (IE: Alembic) don't have an undeformed mesh, so Mirror uses the mesh's shape on the current frame instead. Use it on a frame where the mesh is symmetrical.

Works reliably on symmetrical, skinned meshes. Otherwise, results vary. Only works on Sticky Mods made on a vertex in Sticky Mod 2.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_Lay` if it exists, otherwise `stickyMods_Grp`.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo. To go the other way, right-click the Select All Meshes With Sticky Mods common button and pick **Select Sticky Mods On Selected Meshes**.

## Attach To New Vertex

Moves a Sticky Mod's rivet to another vertex (or curve point) on the same mesh. Its offset, pose, keys, and weights stay the same. Select 1 Sticky Mod and 1 vertex.

Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Makes a copy of a Sticky Mod on each selected vertex (or curve point), with the same settings, color, offset, pose, and keys. The vertices can be on any mesh. Select 1 Sticky Mod and the vertices to copy it to.

Painted weights come along when the new vertex is on the same mesh. On another mesh the copy gets the Falloff Radius field instead, since the map only fits the mesh it was painted on.

## Break Offset Rotation

Disconnects whatever drives the offset rotation of the selected Sticky Mods, such as a constraint or a direct connection, so the offsets keep their current rotation. Keys on the offset rotation stay. A constraint left driving nothing gets deleted, including the one from Drive Offset Rotation With Selected, along with the keys it set aside.

## Create Rivet

Pins a locator to the selected vertex that follows deformation, using the same rivet as Sticky Mods, without a softMod. Select 1 vertex.

## List

Every Sticky Mod in the scene, listed under the mesh it's on. Meshes are in alphabetical order, and each mesh's Sticky Mods are in deformation order, the same order as Maya's List All Inputs window. A Sticky Mod on more than one mesh is listed under each. Namespaces only show when two names would look the same without them. Sticky Mods made in Sticky Mod 1 are marked `(SM1)`.

- Click a Sticky Mod to select its handle, or click a mesh to select the mesh. Shift or Ctrl click to select multiple.
- Double-click a mesh to pick every Sticky Mod under it. Double-click a Sticky Mod to frame it in the viewport.
- Muted Sticky Mods show in gray. In the standalone, **Gray Out Muted Sticky Mods** turns that off. In AnimPolish, **Highlight Active On Current Frame** also shows Sticky Mods in yellow when their Envelope is keyed and above 0 on the current frame.
- **List Height** sets how tall the list is. Short is half of Medium, and Tall is half again.
- **Filter** only shows Sticky Mods whose name has this text in it. If a mesh name has it, every Sticky Mod on that mesh is shown.
- The list updates when the section is opened and after most actions. Use **Refresh List** after changing the scene in other ways.

### Deformer Order

The buttons under the list reorder the picked Sticky Mods in their mesh's deformer stack. With nothing picked in the list, the Sticky Mods selected in the scene move instead.

- The **up and down arrows** move them one spot, up toward the top of the stack (evaluated later) or down.
- **Move To Top** puts them above everything else on the mesh, so they're evaluated last. Multiple Sticky Mods keep their order.
- **Launch Maya's List All Inputs Window** opens Maya's List of input operations window for the first picked mesh, where deformers can also be dragged into a new order. Deformers with their data hidden don't show in it.

New deformers go on top of the stack, so anything added to a mesh after its Sticky Mods (AnimPolish polish like Iron, Smear, or Sculpt, or your own deformers) changes the mesh after the Sticky Mods do. The handles then sit off the surface by however much the new deformer moved it. Move To Top puts the Sticky Mods back on top and hooks their rivets up again, so the handles sit on the surface and ride on everything below them. Nodes that follow their deformer's spot in the stack, like Iron's smoothing, come along too. One undo puts it all back.

## Convert SM2 To SM1 and Convert SM1 To SM2

In the General menu. Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 or Sticky Mod 2 node setup. Use Sticky Mod 1 Tech in Settings builds new ones with the Sticky Mod 1 setup from the start. The Sticky Mod, its offset, keys, weights, and aim are kept, and nothing moves. See [How It Works](Sticky-Mod-How-It-Works) for the difference between the two.
