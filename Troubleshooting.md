# Troubleshooting

## The Sticky Mod doesn't follow a deformer

The rivet follows the mesh as it comes into the softMod, so it only sees deformers **before** the Sticky Mod in the deformation chain. A deformer added to the mesh after the Sticky Mod, or moved above it, won't carry the Sticky Mod along. Use the mesh's **Inputs > All Inputs** list to reorder the deformers, or make the Sticky Mod after the other deformers are in place.

## Nothing happens when I move it

- Check the Envelope and Falloff Radius in the channel box.
- In multi-vertex mode, the painted map does the work. If no weights are above 0, nothing moves.
- If the offset is far from the mesh, the falloff can miss the surface. Move the offset back onto the mesh.

## It deforms the wrong area

The falloff is centered on the offset, not on the vertex. Move the offset, or lower Falloff Radius. If it's leaking across a gap (IE: from the upper lip to the lower lip), set Falloff Mode to Surface, or switch to multi-vertex mode and paint the weights.

## I can't see it

Turn on Nurbs Curves and Handles in the viewport's Show menu, or enable Force Display before creating. Also check `stickyMods_LAY` and Toggle Vis For All.

## Mirror put it in the wrong spot

Mirror goes by the mesh's rest shape, across the axis picked in Across Undeformed Axis. Check that the axis matches the character's symmetry, and that the mesh is symmetrical in its rest shape. On a cache, it uses the current frame instead, so pick a frame where the mesh is symmetrical. Asymmetrical or unskinned meshes may not mirror cleanly.

## Attach, Copy, Mirror or Convert says it was made in Sticky Mod 1

Those tools need the node setup from Sticky Mod 2. Sticky Mod 1 handles still work, and can be deleted, aimed, oriented and recolored, but not rebuilt. Recreate it in Sticky Mod 2 if you need those tools.

## Can't rename, attach or convert a referenced Sticky Mod

Those tools change node names and connections, which can't be done on referenced nodes. Do it in the scene the Sticky Mod was made in.

## The UI looks broken

Turn on **Native Maya Styling** in Settings. If the window is the wrong size or stuck, use **General > Reset UI**.

## Still stuck

Send a bug report through **Help > Contact**, with your Maya version and the warning from the Script Editor.
