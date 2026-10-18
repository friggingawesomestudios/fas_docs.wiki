# How It Works

This page covers the node setup behind a Sticky Mod, for TDs, pipeline work and debugging. Everything is built from stock Maya nodes, with no plugins.

## Hierarchy

```
stickyMods_GRP
    arm_MOD_GRP                 one group per base name and suffix
        arm_1_MOD_RIV           rivet, follows the vertex
            arm_1_MOD_OFF       offset, the three falloff circles
                arm_1_MOD       the Sticky Mod (softMod handle)
```

- The **rivet** has its transforms locked. It's driven through its `offsetParentMatrix`.
- The **offset** sets the falloff center. Its scale and visibility are locked.
- The **Sticky Mod** is the softMod handle. Its own softModHandle shape is hidden, and it has extra Nurbs Curve shapes for each Ctrl Style.

`stickyMods_GRP` goes in `stickyMods_LAY` if Create Layer is on.

## The deformer

Each Sticky Mod is one `softMod` deformer (`arm_1_MOD_DFRM`) on the whole mesh. There's no component tag or membership limit, so Falloff Radius and painted weights can reach any part of the mesh at any time.

- `falloffAroundSelection` is off, so the falloff comes from `falloffCenter`, which follows the offset's world position.
- The handle's `parentInverseMatrix` goes into the deformer's `bindPreMatrix`, so only the handle's own local transforms deform the mesh. The rivet and offset can move it around without deforming anything.
- The mesh's `worldMatrix` goes into `geomMatrix`, for each mesh the deformer is on.
- Envelope, Falloff Radius, Falloff Mode and Falloff Curve on the handle are wired into the deformer.

## The rivet (Sticky Mod 2 Tech)

The rivet reads the mesh **as it comes into the softMod** (the deformer's `input[0].inputGeometry`), so it follows every deformer before the Sticky Mod in the chain, and doesn't see its own deformation.

```
two curveFromMeshEdge  (two edges coming out of the vertex)
    pointOnCurveInfo   (at the end of each edge on the vertex)
        composeMatrix  (position)
        aimMatrix      (X down the first edge, Z along the second, so Y is the surface normal)
            blendMatrix    (Follow Rotation)
                arm_1_MOD_RIV.offsetParentMatrix
```

- The second edge is whichever one is closest to square with the first. If Y comes out pointing into the mesh, Z gets flipped.
- It only uses mesh edges, so it works with or without UVs, on rigged meshes and caches.
- The `blendMatrix` holds the matrix from creation time in `inputMatrix`, and Follow Rotation is the target's `rotateWeight`. At 0, it keeps the position but holds the rotation it was created with, so blending it only turns a little and never flips to the world.
- Curve Sticky Mods use one `pointOnCurveInfo` into a `composeMatrix`, for position only.

The falloff center is the offset's `worldMatrix` through a `decomposeMatrix` into the deformer's `falloffCenter`.

## Sticky Mod 1 Tech

The older Sticky Mod 1 node setup, still available through **Convert Selected To SM1 Tech**:

- One `curveFromMeshEdge` and `pointOnCurveInfo` drive the rivet's `translate`.
- A `normalConstraint` turns the rivet with the surface, with X along the edge. Its rotation goes through a `pairBlend` for Follow Rotation.
- The falloff center comes from a hidden `_INF` transform with a `pointConstraint` to the offset.

Sticky Mods converted to SM1 Tech get a `stickyModTech` attribute, and can be converted back at any time.

## Aim Offset At

The first time a Sticky Mod is aimed, three nodes get added:

```
arm_1_MOD_AIM        aimMatrix: rivet worldMatrix in, aims Z at the target, Y up in world space
arm_1_MOD_AIM_MULT   multMatrix: back into the rivet's space
arm_1_MOD_AIM_BLEND  blendMatrix: weight driven by the Aim attribute
    arm_1_MOD_OFF.offsetParentMatrix
```

The offset's own translate and rotate still work on top of the aim.

## Display

- Visualization Mode drives one `condition` node per ctrl style, which turns on the handle's `displayHandle` or the matching Nurbs Curve shape.
- The offset circles are `makeNurbCircle` nodes with their radius driven by Falloff Radius.
- Helper nodes have `isHistoricallyInteresting` set to 0, so they stay out of the channel box history.

## Bookkeeping attributes

These are on the handle but hidden from the channel box. Sticky Mod's own tools rely on them, so don't delete them.

| Attribute | Type | Used for |
| --- | --- | --- |
| `stickyModVersion` | long | Marks a Sticky Mod 2 handle. Currently 2. Sticky Mods are found by this, not by name. |
| `stickyModTech` | long | Only there if it uses Sticky Mod 1 Tech. |
| `stickyVertex` | long | The vertex the rivet is on. Used by Mirror, Attach and Convert. Not on curve Sticky Mods. |
| `stickyNodes` | message, multi | Every helper node the Sticky Mod owns. Delete, Rename and Convert go through this. |
| `curveScale` | float | The Ctrl Scale it was made with. Used by Mirror and Copy. |

## Sticky Mod 1 handles

Sticky Mods made in Sticky Mod 1.x have no `stickyModVersion` attribute and are found by their `_MOD` ending. Sticky Mod 2 can list, select, delete, orient and recolor them, and aim them once. Attach, Copy, Mirror and Convert need Sticky Mods made in Sticky Mod 2.
