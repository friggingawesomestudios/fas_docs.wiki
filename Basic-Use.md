# Basic Use

## Creating a Sticky Mod

1. Select a vertex on a mesh and press **Create**.
2. Move, rotate and scale the Sticky Mod to deform the area. Falloff Radius in the channel box grows or shrinks the affected area.
3. Move the offset control (the three circles) to set what area of the mesh the Sticky Mod affects. The falloff is centered on the offset, not on the vertex.

Key the Sticky Mod and its offset like any other control. Everything rides on the rivet, so your keys are relative to the surface and stay on it as the character moves.

### Sliding effects

Animate the offset while the Sticky Mod is deformed to slide the bulge or divot across the surface, such as for a finger sliding across skin. Don't pull the offset too far from the mesh, or the falloff won't know where to deform, especially if other areas of the same mesh are nearby.

## Multi-vertex mode

If you select multiple vertices before pressing Create:

- The Sticky Mod is created on the **final selected vertex**.
- All selected vertices get their weights flooded to 1, and all others 0.
- The weights are smoothed the number of times set in **Smooth Map**.
- Falloff Radius is set to 5000, so the painted map does the work instead of the radius.
- The offset control is hidden, since sliding it isn't very useful when relying on a painted map.

All of these can be changed after creation. The weights can be painted with Maya's Paint Attributes Tool on the softMod deformer at any time.

Sticky Mod turns on Maya's Track Selection Order so it knows which vertex was picked last, and leaves it on. With symmetry on, only the vertices you actually clicked are used, not their mirrored partners.

## Nurbs Curves

Select a single point on a Nurbs Curve (IE: `curve1.u[2.5]`) and press Create, such as for hair. Curve Sticky Mods follow the point's position only, since a curve has no surface to get a rotation from. They don't get a Follow Rotation attribute, and they can't be mirrored.

## Channel box attributes

These are on every Sticky Mod and can be changed or keyed after creation.

| Attribute | What it does |
| --- | --- |
| Envelope | Blends the whole deformation on and off. |
| Falloff Radius | Size of the affected area, in scene units. The offset circles grow with it. |
| Follow Rotation | 1 turns with the surface, 0 holds the rotation it was created with. Vertex Sticky Mods only. |
| Falloff Mode | Volume measures falloff in a straight line through space. Surface measures it along the mesh, so it won't leak across gaps, such as between lips. |
| Falloff Curve | None, Linear, Smooth or Spline. Default is Smooth. |
| Offset Ctrl | Shows or hides the offset circles. |
| Local Rotation Axis | Shows the Sticky Mod's local axes. |
| Visualization Mode | Shows the Sticky Mod as a Display Handle, Nurbs Box, Nurbs Sphere or Nurbs Diamond. |
| Aim | Only added after using Aim Offset At. Blends the aim on and off. See [Utilities](Utilities). |

## Adding and removing meshes

One Sticky Mod can deform multiple meshes, such as a shirt over a body.

- **Add Geo**: select one or more Sticky Mods and the meshes to add, then press Add Geo.
- **Remove Geo**: same selection, then press Remove Geo.

The rivet always stays on the mesh the Sticky Mod was created on, so that one can't be removed. Use Delete instead.

## Deleting

Select Sticky Mods (or their offsets or rivets) and press **Delete**. This removes the softMod deformer, the rivet, the offset and all associated nodes, then deletes the mesh group, `stickyMods_GRP` and `stickyMods_LAY` if they're left empty.

Use this instead of Maya's own Delete key, so the helper nodes and empty groups get cleaned up too.
