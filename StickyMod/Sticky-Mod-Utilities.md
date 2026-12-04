<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Orient Offset To World](#orient-offset-to-world)
  - [Orient Offset To Selected](#orient-offset-to-selected)
  - [Restore Default Offset Orient](#restore-default-offset-orient)
  - [Drive Offset Rotation With Selected](#drive-offset-rotation-with-selected)
  - [Break Offset Rotation](#break-offset-rotation)
  - [Aim Offset At Selection](#aim-offset-at-selection)
  - [Mirror](#mirror)
  - [Toggle Vis For All](#toggle-vis-for-all)
  - [Select Driven Meshes](#select-driven-meshes)
  - [Attach To New Vertex](#attach-to-new-vertex)
  - [Copy To New Vertex](#copy-to-new-vertex)
  - [Create Rivet](#create-rivet)
  - [Sticky Mod List](#sticky-mod-list)
    - [Deformer Order](#deformer-order)
  - [Convert SM2 To SM1 and Convert SM1 To SM2](#convert-sm2-to-sm1-and-convert-sm1-to-sm2)
<!-- /contents -->

# Overview

Tools for existing Sticky Mods, such as aiming, orienting, mirroring, and toggling their visibility, plus Create Rivet. Most of them work with the Sticky Mod, its offset, or its rivet selected.

In the standalone tool, these are in the **Utilities** section, and the Sticky Mod List is in the **List** section. In AnimPolish, the tools are in the Sticky Mod Utilities menu, on the wrench button of the Sticky Mod toolbar or its right-click menu. See [Toolbars](AnimPolish-Basic-Use#toolbars).

# Technical Documentation

**API:** [Sticky Mod API](Sticky-Mod-API)

## Orient Offset To World

Orients the offsets of the selected Sticky Mods to the world, setting their world rotation to 0, 0, 0. Keyed offsets get a key.

## Orient Offset To Selected

Orients the offsets of the selected Sticky Mods to match the last selected object. It's a one-time snap, so they don't follow the object after. Keyed offsets get a key.

## Restore Default Offset Orient

Sets the offset rotation of the selected Sticky Mods back to 0, the way they were oriented on creation. Keyed offsets get a key.

The three orient tools skip any offset whose rotation is driven by a constraint or a direct connection. Use Break Offset Rotation first.

## Drive Offset Rotation With Selected

Orient constrains the offsets of the selected Sticky Mods to the last selected object, with Maintain Offset on. Keys on the offset rotation are preserved, but have no effect until Break Offset Rotation is used.

## Break Offset Rotation

Disconnects whatever drives the offset rotation of the selected Sticky Mods, such as a constraint. Keyed offsets go back to their keys, and the others hold their current rotation. A constraint left driving nothing is deleted.

## Aim Offset At Selection

Aims the offsets of the selected Sticky Mods at the last selected object, and keeps them aiming as it moves. The offset's Z axis aims at the object, with Y up in world space.

The first time a Sticky Mod is aimed, it gets an **Aim** attribute (0 to 1) in the channel box. Key it to blend the aim off and on. Aiming at a different object swaps the target, and a Sticky Mod can't be aimed at anything in its own hierarchy. Sticky Mods made in Sticky Mod 1 are aimed once, without a live aim.

**Add Camera To Selection** adds the camera of the active viewport to the end of the selection, so Aim Offset At Selection can aim at it, such as for keeping a Sticky Mod oriented to camera.

## Mirror

Makes a copy of the selected Sticky Mods on the opposite side of the mesh, with the Sticky Mod's position and painted weights mirrored. Its rotations and other attribute values are copied as they are, from the current frame, and nothing is keyed. Works reliably on symmetrical, skinned meshes. Otherwise, results vary.

- **Across Undeformed Axis** determines which axis of the undeformed mesh Mirror flips across (X, Y, or Z). In AnimPolish, it's the **Mirror Across Undeformed Axis** submenu instead.
- The opposite vertex is the one closest to the mirrored position on the undeformed mesh, and painted weights are mirrored by closest point.
- Caches, like Alembic, have no undeformed mesh, so Mirror uses the current frame instead. Use it on a frame where the mesh is symmetrical.
- Only works on Sticky Mods made on a vertex in Sticky Mod 2.

## Toggle Vis For All

Shows or hides every Sticky Mod in the scene. Uses `stickyMods_Lay` if it exists, otherwise `stickyMods_Grp`.

## Select Driven Meshes

Selects every mesh the selected Sticky Mods deform, including ones added with Add Geo. To go the other way, use **Select Sticky Mods On Selected Meshes** in the Common Button **Select All Meshes With Sticky Mods**.

## Attach To New Vertex

Moves the selected Sticky Mod's rivet to the selected vertex (or curve point) on the same mesh. Its offset, pose, keys, and weights are preserved. Only works on Sticky Mods made in Sticky Mod 2, and not on referenced ones.

## Copy To New Vertex

Copies the selected Sticky Mod to each selected vertex (or curve point), with its settings, offset, pose, and keys. The vertices can be on any mesh, and the copies are named with the Naming parameters.

Painted weights are only copied on the same mesh. A copy on a different mesh gets no map, and if the Sticky Mod was made on multiple vertices, it gets the Falloff Radius from the UI instead of 5000.

## Create Rivet

Pins a locator to the selected vertex that follows deformation, using the same rivet as Sticky Mods, without a soft mod. The locator is named `<mesh>_Riv`, and follows every deformer on the mesh.

## Sticky Mod List

Lists every Sticky Mod in the scene under its mesh, in deformation order. Meshes are in alphabetical order, and a Sticky Mod on multiple meshes is listed under each. Sticky Mods made in Sticky Mod 1 are marked ‘(SM1)’.

| Control | Description |
| --- | --- |
| Refresh List | Updates the list. It also updates when the section is opened and after most Sticky Mod actions. |
| Filter | Only shows Sticky Mods and meshes with this text in their name. The button next to it clears the field. |
| List | Click a Sticky Mod or mesh to select it. Double-click a mesh to select all its Sticky Mods, or a Sticky Mod to frame it in the viewport. |
| Up and down arrows | Move the selected Sticky Mods one spot up or down their mesh's deformer stack. Up means they're evaluated later. |
| Move To Top | Moves the selected Sticky Mods to the top of their mesh's deformer stack, so they're evaluated last. |
| Jump To Selected | Refreshes the list and scrolls to the selected meshes and Sticky Mods. |
| Launch Maya's List All Inputs Window | Opens Maya's List of input operations window for the first selected mesh. Deformers with their data hidden aren't shown in it. |
| Gray Out Muted Sticky Mods | Shows muted Sticky Mods in gray in the list. Standalone only. In AnimPolish, muted Sticky Mods are always gray. |
| Highlight Active On Current Frame | Shows a Sticky Mod in yellow when its Envelope is keyed and above 0 on the current frame. AnimPolish only. |
| List Height | How tall the Sticky Mod List is. |

### Deformer Order

The arrows and Move To Top reorder the Sticky Mods selected in the list, or the ones selected in the scene if nothing is selected in the list. Referenced deformers, such as a rig's skin cluster, can't be moved, and nothing can be moved below them.

Anything added to a mesh after its Sticky Mods, such as a delta mush, deforms the mesh after them, so the Sticky Mods sit off the surface. Move To Top moves them back to the top and reconnects their rivets, so they follow along with the surface again.

## Convert SM2 To SM1 and Convert SM1 To SM2

Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 or Sticky Mod 2 node setup. The offset, keys, weights, and aim are preserved. In the standalone tool, these are in the General menu. In AnimPolish, they're at the bottom of the Sticky Mod Utilities menu.

To build new Sticky Mods with the Sticky Mod 1 setup, turn on **Use Sticky Mod 1 Tech** in Settings. See [How It Works](Sticky-Mod-How-It-Works#sticky-mod-1-tech).
