<!-- contents -->
**Contents**

- [Doesn't Follow a Deformer](#doesnt-follow-a-deformer)
- [No Deformation](#no-deformation)
- [Deforms the Wrong Area](#deforms-the-wrong-area)
- [Not Visible](#not-visible)
- [Mirror Is Off](#mirror-is-off)
- [Made in Sticky Mod 1](#made-in-sticky-mod-1)
- [Referenced Sticky Mods](#referenced-sticky-mods)
- [UI Issues](#ui-issues)
- [Bug Reports](#bug-reports)
<!-- /contents -->

## Doesn't Follow a Deformer

The rivet reads the mesh as it comes into the softMod, so it only follows deformers before the Sticky Mod in the deformation order. A deformer added after the Sticky Mod, or reordered above it, won't move the Sticky Mod, so it sits off the surface. Select the Sticky Mods in the Sticky Mod List and press **Move To Top**. See [Deformer Order](Sticky-Mod-Utilities#deformer-order).

## No Deformation

- Check Envelope and Falloff Radius in the channel box.
- Check that it isn't muted. Muted Sticky Mods are gray in the Sticky Mod List, and the Common Button **Toggle Mute Sticky Mod/s** unmutes them.
- If it was created on multiple vertices, the painted map determines the deformation. If all weights are 0, nothing deforms.
- If the offset is too far from the mesh, the falloff may not reach it. Move the offset back to the mesh.

## Deforms the Wrong Area

The falloff is centered on the offset, not the vertex. Move the offset, or lower the Falloff Radius or the offset's scale. If it's affecting nearby areas that aren't connected, such as the opposite lip, set Falloff Mode to Surface, or select multiple vertices on creation and paint the weights.

## Not Visible

Turn on Nurbs Curves and Handles in the viewport's Show menu, or turn on Force Display before creating. Also check `stickyMods_Lay` and Toggle Vis For All.

## Mirror Is Off

Mirror uses the undeformed mesh, across the axis set in Across Undeformed Axis. Check that the axis matches the character's symmetry, and that the undeformed mesh is symmetrical. On a cache, it uses the current frame instead, so use it on a frame where the mesh is symmetrical. Works reliably on symmetrical, skinned meshes. Otherwise, results vary.

## Made in Sticky Mod 1

Attach To New Vertex, Copy To New Vertex, Mirror, and Convert only work on Sticky Mods made in Sticky Mod 2. Sticky Mods made in Sticky Mod 1 can still be deleted, aimed, oriented, and recolored. Recreate it in Sticky Mod 2 to use those tools.

## Referenced Sticky Mods

Delete, Rename Selected, Attach To New Vertex, and Convert change or remove nodes and connections, which Maya doesn't allow on referenced nodes. Use them in the scene the Sticky Mod was created in. Move To Top can't move referenced Sticky Mods either.

## UI Issues

Turn on **Native Maya Styling** in Settings. If the UI is the wrong size, use **General > Reset UI State**.

## Bug Reports

Use **Help > Contact**, and include your Maya version and the warning from the Script Editor.
