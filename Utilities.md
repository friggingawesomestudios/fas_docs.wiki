# Utilities

Tools for existing Sticky Mods. Most of them work with the Sticky Mod itself, its offset or its rivet selected.

## Aim Offset At

Orients the offset of the selected Sticky Mods at an object, and keeps it pointed there as the object moves. The offset's Z axis aims at the object, with Y up in world space.

- Type an object into the field, or use **Load Selected** (the first selected object that isn't a Sticky Mod) or **Load Active Camera** (the camera of the viewport with focus), such as for keeping a Sticky Mod oriented to camera.
- If the field is empty, select one object and one Sticky Mod instead.

The first time a Sticky Mod is aimed, it gets an **Aim** attribute (0 to 1) that blends the aim on and off. Key it to switch the aim off and on over the shot. Aiming again at a different object reuses the same nodes and just swaps the target. The falloff center stays where it was, and the offset's rotation is cleared so it points straight at the object.

A Sticky Mod can't be aimed at anything inside its own hierarchy, since that would make a cycle. Sticky Mod 1 handles are aimed once, with no live aim.

## Orient Offset To World

Sets the world rotation of the selected Sticky Mods' offsets to 0, 0, 0.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_LAY` if it exists, otherwise `stickyMods_GRP`.

## Select All Sticky Mods

Selects all Sticky Mods on the selected meshes, or every Sticky Mod in the scene if no meshes are selected.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo.

## Attach To New Vertex

Moves a Sticky Mod's rivet to another vertex or curve point on the same mesh. Its offset, pose, keys and weights stay the same. Select 1 Sticky Mod and 1 vertex.

Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Makes a copy of a Sticky Mod on each selected vertex or curve point, with the same settings, color, offset, pose and keys. The vertices can be on any mesh. Select 1 Sticky Mod and the vertices to copy it to.

Multi-vertex Sticky Mods get the Falloff Radius from the UI instead, since their painted map belongs to where it was painted and can't move with them.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the pose, keys and painted weights mirrored.

- **Across Undeformed Axis** picks which axis of the mesh's rest shape to mirror across (X, Y or Z). Since it works on the rest shape, the pose on the current frame doesn't matter. Most characters are symmetrical across X.
- The opposite vertex is the closest one to the mirrored rest position. Painted weights are mirrored by closest point.
- On a cache (IE: Alembic), there's no real rest shape, so it uses the mesh's shape on the current frame. Do it on a frame where the mesh is symmetrical.
- Sticky Mods sitting on the center line have nothing to mirror to and are skipped.

Works reliably on symmetrical, skinned meshes. Otherwise, results vary. Only works on vertex Sticky Mods made in Sticky Mod 2.

## Create Rivet

Pins a locator to the selected vertex that follows deformation. It uses the same rivet as Sticky Mods, without a softMod. Select 1 vertex.

## List

Every Sticky Mod in the scene, with the mesh it's on. Sticky Mods from 1.x are marked `(Sticky Mod 1)`.

- Click to select, Shift or Ctrl click to pick multiple.
- Double-click to frame them in the viewport.
- **Filter** only shows Sticky Mods whose name or mesh has that text in it.
- The list refreshes when the section opens and after most actions. Use **Refresh List** after changing the scene by other means.

## Converting between Sticky Mod 1 Tech and Sticky Mod 2 Tech

**General > Convert Selected To SM1 Tech** and **Convert Selected To SM2 Tech** rebuild the rivet and falloff center nodes of the selected Sticky Mods with the other node setup. The Sticky Mod, its offset, keys, weights and aim are kept, and nothing moves. See [How It Works](How-It-Works) for the difference between the two.
