
The node setup behind a Sticky Mod, for TDs, pipeline work, and debugging. Only stock Maya nodes are used, with no plugins.

## Hierarchy

```
stickyMods_Grp
    arm_Stky_Grp                 one group per name and Suffix
        arm_1_Stky_Riv           rivet, follows deformation of the vertex
            arm_1_Stky_Off       offset, with the three falloff circles
                arm_1_Stky_Scl   undoes the offset's scale
                    arm_1_Stky   the Sticky Mod (softMod handle)
```

- The **rivet** is driven through its `offsetParentMatrix`, and its transforms are locked.
- The **offset** sets the falloff center, and its Scale Y sets the falloff size along with Falloff Radius. Scale X and Z follow Scale Y and are locked, and Scale Y can't go below 0.01. Visibility is locked.
- The **scale group** (`arm_1_Stky_Scl`) gets 1 / the offset's scale through a `multiplyDivide` (`arm_1_Stky_Scl_Div`), so the Sticky Mod, its Nurbs Curve, and its keys are never scaled. Its transforms are locked. It's marked with a hidden `stickyModScale` attr.
- The **Sticky Mod** is the softMod handle. Its softModHandle shape is hidden, and it has one Nurbs Curve shape (`arm_1_Stky_CrvShape`).

If Create Layer is enabled, `stickyMods_Grp` is added to `stickyMods_Lay`.

## Deformer

Each Sticky Mod is one `softMod` deformer (`arm_1_Stky_Dfrm`) on the whole mesh. There's no component tag or membership limit, so the Falloff Radius and painted weights can reach any part of the mesh at any time.

- `falloffAroundSelection` is disabled, so the falloff comes from `falloffCenter`, which follows the offset's world position.
- The handle's `parentInverseMatrix` is connected to the deformer's `bindPreMatrix`, so only the handle's local transforms deform the mesh. The rivet and offset can move it without deforming anything.
- Each mesh's `worldMatrix` is connected to the deformer's `geomMatrix`.
- Envelope, Falloff Mode, and Falloff Curve on the handle are connected to the deformer. Falloff Radius goes through a `multiplyDivide` (`arm_1_Stky_falloff_Mult`) that multiplies it by the offset's Scale Y.

## Rivet (Sticky Mod 2 Tech)

The rivet reads the mesh as it comes into the softMod (the deformer's `input[0].inputGeometry`), so it follows every deformer before the Sticky Mod in the deformation order, and doesn't follow its own deformation.

```
curveFromMeshEdge x2   two edges connected to the vertex
    pointOnCurveInfo   at the vertex's end of each edge
        composeMatrix  position
        aimMatrix      X along the first edge, Z along the second, so Y is the surface normal
            blendMatrix    Follow Rotation
                arm_1_Stky_Riv.offsetParentMatrix
```

- The second edge is whichever one is closest to perpendicular to the first. If Y points into the mesh, Z is flipped.
- It only uses edges, so it works with or without UVs, on rigged meshes and caches.
- The `blendMatrix` stores the matrix from creation in its `inputMatrix`, and Follow Rotation is connected to the target's `rotateWeight`. At 0, the position still follows deformation, but the rotation is held at what it was on creation, so blending it doesn't cause flipping.
- Curve Sticky Mods use one `pointOnCurveInfo` into a `composeMatrix`, for position only.

The offset's `worldMatrix` goes through a `decomposeMatrix` into the deformer's `falloffCenter`.

## Sticky Mod 1 Tech

The node setup from Sticky Mod 1, available with **Convert SM2 To SM1**, or for new Sticky Mods with Use Sticky Mod 1 Tech in Settings:

- One `curveFromMeshEdge` and `pointOnCurveInfo` drive the rivet's `translate`.
- A `normalConstraint` orients the rivet to the surface, with X along the edge. Its rotation goes through a `pairBlend` for Follow Rotation.
- The falloff center comes from a hidden `_Inf` transform, point constrained to the offset.

Sticky Mods converted to Sticky Mod 1 Tech get a `stickyModTech` attr, and can be converted back at any time.

## Aim Offset At Selection

The first time a Sticky Mod is aimed, these nodes are added:

```
arm_1_Stky_Aim        aimMatrix, from the rivet's worldMatrix, aims Z at the target with Y up in world space
arm_1_Stky_Aim_Mult   multMatrix, puts it back in the rivet's space
arm_1_Stky_Aim_Blend  blendMatrix, weight driven by the Aim attr
    arm_1_Stky_Off.offsetParentMatrix
```

The offset's translate and rotate still work on top of the aim.

## Drive Offset Rotation With Selected

Makes an orientConstraint called `arm_1_Stky_Off_Ori_Cnst` under the offset, driving its rotate. Keys on the offset's rotate get disconnected and linked to the constraint's `stickyOld_rx/ry/rz` attrs, and the rotation it had is kept in `stickyOldValue_rx/ry/rz`, so Restore Default Offset Rotation Driver can put them back.

## Display

- Visualization Mode (Handle or Nurbs Curve) is connected to the Nurbs Curve's visibility, and through a `reverse` node (`arm_1_Stky_Hdl_Rev`) to the handle's `displayHandle`.
- The curve's shape is set by Create and Update Selected, which swaps in a new curve shape with the same name and connections. Nothing live drives it, and no history is left on it.
- Sticky Mods from earlier Sticky Mod 2 builds, with a shape per style, get brought up to date by Update Selected, Rename, and Convert.
- The offset circles are `makeNurbCircle` nodes with their radius driven by Falloff Radius, at 0.75 of the falloff. The offset's scale scales them too, so they always match the falloff on the deformer.
- All associated nodes have `isHistoricallyInteresting` set to 0, so they don't clutter the channel box's inputs.

## Hidden Attributes

These are on the handle, but not in the channel box. Sticky Mod's tools rely on them, so don't delete them.

| Attr | Type | Description |
| --- | --- | --- |
| `stickyModVersion` | long | Marks a Sticky Mod made in Sticky Mod 2. Currently 2. Sticky Mods are found by this attr, not by name. |
| `stickyModTech` | long | Only exists if it uses Sticky Mod 1 Tech. |
| `stickyVertex` | long | The vertex the rivet is on. Used by Mirror, Attach, and Convert. Not on curve Sticky Mods. |
| `stickyNodes` | message, multi | All associated nodes. Delete, Rename, and Convert use this. |
| `curveStyle` | enum | Cube, Sphere, Diamond, Locator, Square, Arrow, Dumbbell, or Half Dumbbell. The shape of the Nurbs Curve. Used by Mirror and Copy. |
| `curveScale` | float | The Nurbs Scale of the Nurbs Curve. Used by Mirror and Copy. |

## Sticky Mod 1

Sticky Mods made in Sticky Mod 1 don't have a `stickyModVersion` attr, and are found by their `_MOD` suffix. Sticky Mod 2 can list, select, delete, orient, and recolor them, and aim them once. Attach, Copy, Mirror, and Convert only work on Sticky Mods made in Sticky Mod 2.
