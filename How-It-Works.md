
The node setup behind a Sticky Mod, for TDs, pipeline work and debugging. Only stock Maya nodes are used, with no plugins.

## Hierarchy

```
stickyMods_GRP
    arm_MOD_GRP                 one group per name and Suffix
        arm_1_MOD_RIV           rivet, follows deformation of the vertex
            arm_1_MOD_OFF       offset, with the three falloff circles
                arm_1_MOD       the Sticky Mod (softMod handle)
```

- The **rivet** is driven through its `offsetParentMatrix`, and its transforms are locked.
- The **offset** sets the falloff center. Its scale and visibility are locked.
- The **Sticky Mod** is the softMod handle. Its softModHandle shape is hidden, and it has a Nurbs Curve shape for each Nurbs Ctrl Style.

If Create Layer is enabled, `stickyMods_GRP` is added to `stickyMods_LAY`.

## Deformer

Each Sticky Mod is one `softMod` deformer (`arm_1_MOD_DFRM`) on the whole mesh. There's no component tag or membership limit, so the Falloff Radius and painted weights can reach any part of the mesh at any time.

- `falloffAroundSelection` is disabled, so the falloff comes from `falloffCenter`, which follows the offset's world position.
- The handle's `parentInverseMatrix` is connected to the deformer's `bindPreMatrix`, so only the handle's local transforms deform the mesh. The rivet and offset can move it without deforming anything.
- Each mesh's `worldMatrix` is connected to the deformer's `geomMatrix`.
- Envelope, Falloff Radius, Falloff Mode and Falloff Curve on the handle are connected to the deformer.

## Rivet (Sticky Mod 2 Tech)

The rivet reads the mesh as it comes into the softMod (the deformer's `input[0].inputGeometry`), so it follows every deformer before the Sticky Mod in the deformation order, and doesn't follow its own deformation.

```
curveFromMeshEdge x2   two edges connected to the vertex
    pointOnCurveInfo   at the vertex's end of each edge
        composeMatrix  position
        aimMatrix      X along the first edge, Z along the second, so Y is the surface normal
            blendMatrix    Follow Rotation
                arm_1_MOD_RIV.offsetParentMatrix
```

- The second edge is whichever one is closest to perpendicular to the first. If Y points into the mesh, Z is flipped.
- It only uses edges, so it works with or without UVs, on rigged meshes and caches.
- The `blendMatrix` stores the matrix from creation in its `inputMatrix`, and Follow Rotation is connected to the target's `rotateWeight`. At 0, the position still follows deformation, but the rotation is held at what it was on creation, so blending it doesn't cause flipping.
- Curve Sticky Mods use one `pointOnCurveInfo` into a `composeMatrix`, for position only.

The offset's `worldMatrix` goes through a `decomposeMatrix` into the deformer's `falloffCenter`.

## Sticky Mod 1 Tech

The node setup from Sticky Mod 1, available with **Convert Selected To SM1 Tech**:

- One `curveFromMeshEdge` and `pointOnCurveInfo` drive the rivet's `translate`.
- A `normalConstraint` orients the rivet to the surface, with X along the edge. Its rotation goes through a `pairBlend` for Follow Rotation.
- The falloff center comes from a hidden `_INF` transform, point constrained to the offset.

Sticky Mods converted to Sticky Mod 1 Tech get a `stickyModTech` attr, and can be converted back at any time.

## Aim Offset At

The first time a Sticky Mod is aimed, these nodes are added:

```
arm_1_MOD_AIM        aimMatrix, from the rivet's worldMatrix, aims Z at the target with Y up in world space
arm_1_MOD_AIM_MULT   multMatrix, puts it back in the rivet's space
arm_1_MOD_AIM_BLEND  blendMatrix, weight driven by the Aim attr
    arm_1_MOD_OFF.offsetParentMatrix
```

The offset's translate and rotate still work on top of the aim.

## Display

- Visualization Mode drives one `condition` node per Ctrl Style, which turns on the handle's `displayHandle` or the matching Nurbs Curve shape.
- The offset circles are `makeNurbCircle` nodes with their radius driven by Falloff Radius.
- All associated nodes have `isHistoricallyInteresting` set to 0, so they don't clutter the channel box's inputs.

## Hidden Attributes

These are on the handle, but not in the channel box. Sticky Mod's tools rely on them, so don't delete them.

| Attr | Type | Description |
| --- | --- | --- |
| `stickyModVersion` | long | Marks a Sticky Mod made in Sticky Mod 2. Currently 2. Sticky Mods are found by this attr, not by name. |
| `stickyModTech` | long | Only exists if it uses Sticky Mod 1 Tech. |
| `stickyVertex` | long | The vertex the rivet is on. Used by Mirror, Attach and Convert. Not on curve Sticky Mods. |
| `stickyNodes` | message, multi | All associated nodes. Delete, Rename and Convert use this. |
| `curveScale` | float | The Ctrl Scale it was created with. Used by Mirror and Copy. |

## Sticky Mod 1

Sticky Mods made in Sticky Mod 1 don't have a `stickyModVersion` attr, and are found by their `_MOD` suffix. Sticky Mod 2 can list, select, delete, orient and recolor them, and aim them once. Attach, Copy, Mirror and Convert only work on Sticky Mods made in Sticky Mod 2.
