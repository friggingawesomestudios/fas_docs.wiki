<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Hierarchy](#hierarchy)
  - [Deformer](#deformer)
  - [Rivet (Sticky Mod 2 Tech)](#rivet-sticky-mod-2-tech)
  - [Sticky Mod 1 Tech](#sticky-mod-1-tech)
  - [Aim Offset At Selection](#aim-offset-at-selection)
  - [Drive Offset Rotation With Selected](#drive-offset-rotation-with-selected)
  - [Display](#display)
  - [Hidden Attributes](#hidden-attributes)
  - [Sticky Mod 1](#sticky-mod-1)
<!-- /contents -->

# Overview

A Sticky Mod is a soft mod that follows along with the surface, built from stock Maya nodes with no plugins. This page covers the node setup behind it, for TDs, pipeline work, and debugging.

# Technical Documentation

**API:** [Sticky Mod API](Sticky-Mod-API)

## Hierarchy

```
stickyMods_Grp
    arm_Stky_Grp                 one group per name and Suffix
        arm_1_Stky_Riv           rivet, follows deformation of the vertex
            arm_1_Stky_Off       offset, with the three falloff circles
                arm_1_Stky       the Sticky Mod (softMod handle)
```

- The **rivet** is driven through its `offsetParentMatrix`, and its transforms are locked.
- The **offset** sets the falloff center, and its Scale Y sets the falloff size along with Falloff Radius. Scale X and Z follow Scale Y and are locked, and Visibility is locked.
- The **Sticky Mod** is the softMod handle. Its softModHandle shape is hidden, and it has one Nurbs Curve shape (`arm_1_Stky_CrvShape`).
- The handle's `offsetParentMatrix` gets 1 / the offset's scale, through a `multiplyDivide` (`arm_1_Stky_Scl_Div`) into a `composeMatrix` (`arm_1_Stky_Scl_Cmp`), so the Sticky Mod and its keys are never scaled by the offset.

Sticky Mods from earlier Sticky Mod 2 builds had a scale group (`_Scl`) between the offset and the handle. Update Selected, Rename Selected, and Convert remove it, and preserve the handle's values and keys.

## Deformer

Each Sticky Mod is one `softMod` deformer (`arm_1_Stky_Dfrm`) on the whole mesh, with no component tag or membership limit, so the Falloff Radius and painted weights can reach any part of the mesh.

- `falloffAroundSelection` is disabled, so the falloff comes from `falloffCenter`, which follows the offset's world position through a `decomposeMatrix`.
- The `bindPreMatrix` is the offset's `worldInverseMatrix` times its scale, through a `composeMatrix` (`arm_1_Stky_Bind_Cmp`) and a `multMatrix` (`arm_1_Stky_Bind_Mult`). So only the handle's local transforms deform the mesh, and the rivet and offset can move without deforming anything.
- Each mesh's `worldMatrix` is connected to the deformer's `geomMatrix`.
- Envelope, Falloff Mode, and Falloff Curve on the handle are connected to the deformer. Falloff Radius goes through a `multiplyDivide` (`arm_1_Stky_falloff_Mult`) that multiplies it by the offset's Scale Y, which also drives the locked Falloff Radius Total attribute.

## Rivet (Sticky Mod 2 Tech)

The rivet reads the mesh as it comes into the softMod (the deformer's `input[0].inputGeometry`), so it follows every deformer before the Sticky Mod in the deformation order, and not its own deformation.

```
curveFromMeshEdge             one per edge used, around the vertex
    pointOnCurveInfo          the vertex, and the far end of each edge
        plusMinusAverage x2   the X span and the Z span
        composeMatrix         position, at the vertex
            aimMatrix         X along the X span, Z along the Z span, so Y is the surface normal
                blendMatrix   Follow Rotation
                    arm_1_Stky_Riv.offsetParentMatrix
```

- The X span runs between the neighbor vertices on either side, along the edges closest to world X, pointing toward +X. The Z span does the same along the edges closest to square with those. Spanning both sides keeps every rivet on a flat patch facing the same way.
- If Y points into the mesh, Z is flipped. Which way is out comes from the volume of the piece of mesh the vertex is on, so meshes with reversed faces still get Y pointing out.
- It only uses edges, so it works with or without UVs, on rigged meshes and caches.
- The `blendMatrix` stores the matrix from creation in its `inputMatrix`, and Follow Rotation drives the target's `rotateWeight`. At 0, the position still follows deformation, but the rotation is held at what it was on creation.
- Curve Sticky Mods use one `pointOnCurveInfo` into a `composeMatrix`, for position only.

## Sticky Mod 1 Tech

The Sticky Mod 1 node setup, used by **Convert SM2 To SM1**, and by new Sticky Mods with Use Sticky Mod 1 Tech on in Settings:

- One `curveFromMeshEdge` and `pointOnCurveInfo` drive the rivet's `translate`.
- A `normalConstraint` orients the rivet to the surface, with X along the edge. Its rotation goes through a `pairBlend` for Follow Rotation.
- The falloff center comes from a hidden `_Inf` transform, point constrained to the offset.

These Sticky Mods get a `stickyModTech` attribute, and can be converted back at any time.

## Aim Offset At Selection

The first time a Sticky Mod is aimed, these nodes are added:

```
arm_1_Stky_Aim        aimMatrix, from the rivet's worldMatrix, aims Z at the target with Y up in world space
arm_1_Stky_Aim_Mult   multMatrix, puts it back in the rivet's space
arm_1_Stky_Aim_Blend  blendMatrix, weight driven by the Aim attribute
    arm_1_Stky_Off.offsetParentMatrix
```

The offset's translate and rotate still work on top of the aim.

## Drive Offset Rotation With Selected

Makes an orientConstraint called `arm_1_Stky_Off_Ori_Cnst` under the offset, driving its rotate, and marks it with a `stickyDriveRot` attribute. If the offset's rotate is keyed, Maya puts a `pairBlend` between the keys and the offset. Break Offset Rotation hooks the keys back up to the offset, and deletes the constraint and `pairBlend`.

## Display

- Visualization Mode (Handle or Nurbs Curve) drives the Nurbs Curve's visibility, and through a `reverse` node (`arm_1_Stky_Hdl_Rev`) the handle's `displayHandle`.
- Create and Update Selected set the curve's shape by swapping in a new curve shape with the same name and connections. Nothing live drives it, and no history is left on it.
- The offset circles are three circle shapes on the offset (`arm_1_Stky_Off_XYShape`, `_XZShape`, and `_YZShape`), from `makeNurbCircle` nodes with their radius driven by Falloff Radius. With the offset's scale, they always match the falloff on the deformer. Offset Sphere drives their visibility.
- All associated nodes have `isHistoricallyInteresting` set to 0, so they don't clutter the channel box's inputs.

## Hidden Attributes

These are on the handle, but not in the channel box. Sticky Mod's tools rely on them, so don't delete them.

| Attribute | Type | Description |
| --- | --- | --- |
| `stickyModVersion` | long | Marks a Sticky Mod made in Sticky Mod 2. Currently 2. Sticky Mods are found by this attribute, not by name. |
| `stickyModTech` | long | Only exists if it uses Sticky Mod 1 Tech. |
| `stickyVertex` | long | The vertex the rivet is on. Used by Mirror, Attach, and Convert. Not on curve Sticky Mods. |
| `stickyNodes` | message, multi | All associated nodes. Delete, Rename Selected, and Convert use this. |
| `curveStyle` | enum | Cube, Sphere, Diamond, Locator, Square, Arrow, Dumbbell, or Half Dumbbell. The shape of the Nurbs Curve. Used by Mirror and Copy. |
| `curveScale` | float | The Nurbs Scale of the Nurbs Curve. Used by Mirror and Copy. |

## Sticky Mod 1

Sticky Mods made in Sticky Mod 1 don't have a `stickyModVersion` attribute, and are found by their `_MOD` suffix. Sticky Mod 2 can list, select, delete, orient, and recolor them, and aim them once. They're marked ‘(SM1)’ in the Sticky Mod List. Attach, Copy, Mirror, and Convert only work on Sticky Mods made in Sticky Mod 2.
