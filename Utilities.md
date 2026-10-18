
Tools for existing Sticky Mods. Most of them work with the Sticky Mod, its offset or its rivet selected.

## Aim Offset At

Orients the offsets of the selected Sticky Mods at the object in the Aim At field, and keeps them pointed at it as it moves. The offset's Z axis aims at the object, with Y up in world space.

- **Load Selected** loads the first selected object that isn't a Sticky Mod into the Aim At field.
- **Load Active Camera** loads the camera of the active viewport into the Aim At field, such as for keeping a Sticky Mod oriented to camera.
- If the field is empty, Aim Offset At uses the selection instead, which needs to be one object and one Sticky Mod.

The first time a Sticky Mod is aimed, it gets an **Aim** attr (0 to 1) in the channel box that blends the aim on and off. Key it to turn the aim off and on. Aiming it at a different object reuses the same nodes and swaps the target. The falloff center stays in place, and the offset's rotation is zeroed so it points directly at the object.

A Sticky Mod can't be aimed at anything inside its own hierarchy, since that would create a cycle. Sticky Mods made in Sticky Mod 1 are aimed once, without a live aim.

## Orient Offset To World

Orients the offsets of the selected Sticky Mods to the world, setting their world rotation to 0, 0, 0.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_LAY` if it exists, otherwise `stickyMods_GRP`.

## Select All Sticky Mods

Selects all Sticky Mods on the selected meshes, or all Sticky Mods in the scene if no meshes are selected.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo.

## Attach To New Vertex

Moves a Sticky Mod's rivet to another vertex (or curve point) on the same mesh. Its offset, pose, keys and weights stay the same. Select 1 Sticky Mod and 1 vertex.

Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Makes a copy of a Sticky Mod on each selected vertex (or curve point), with the same settings, color, offset, pose and keys. The vertices can be on any mesh. Select 1 Sticky Mod and the vertices to copy it to.

Multi-vertex Sticky Mods get the Falloff Radius field instead, since their painted map can't move with them.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the Sticky Mod's pose, keys and painted weights mirrored.

- **Across Undeformed Axis** sets which axis of the undeformed mesh Mirror flips across (X, Y or Z), so the pose on the current frame doesn't matter. Most characters are symmetrical across X.
- The opposite vertex is the one closest to the mirrored position on the undeformed mesh. Painted weights are mirrored by closest point.
- Caches (IE: Alembic) don't have an undeformed mesh, so Mirror uses the mesh's shape on the current frame instead. Use it on a frame where the mesh is symmetrical.
- If a Sticky Mod is on the middle of the mesh, there's nothing to mirror to, so it's skipped.

Works reliably on symmetrical, skinned meshes. Otherwise, results vary. Only works on Sticky Mods made on a vertex in Sticky Mod 2.

## Create Rivet

Pins a locator to the selected vertex that follows deformation, using the same rivet as Sticky Mods, without a softMod. Select 1 vertex.

## List

Every Sticky Mod in the scene, with the mesh it's on. Sticky Mods made in Sticky Mod 1 are marked `(Sticky Mod 1)`.

- Click to select Sticky Mods. Shift or Ctrl click to select multiple.
- Double-click to frame them in the viewport.
- **Filter** only shows Sticky Mods whose name or mesh has this text in it.
- The list updates when the section is opened and after most actions. Use **Refresh List** after changing the scene in other ways.

## Convert Selected To SM1 Tech and SM2 Tech

In the General menu. Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 or Sticky Mod 2 node setup. The Sticky Mod, its offset, keys, weights and aim are kept, and nothing moves. See [How It Works](How-It-Works) for the difference between the two.
