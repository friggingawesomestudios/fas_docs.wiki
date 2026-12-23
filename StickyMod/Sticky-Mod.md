<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Multiple Verts](#multiple-verts)
  - [Options](#options)
  - [Naming](#naming)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Features](#features)
  - [Pages](#pages)
  - [Sticky Mod in AnimPolish](#sticky-mod-in-animpolish)
  - [Requirements](#requirements)
  - [Links](#links)
<!-- /contents -->

# Overview

A soft mod that follows along with the surface, for quick fixes on animated meshes.

## Basic Use

1. Select a vertex and press **Create Sticky Mod**, which uses the parameters from the UI.
2. Move, rotate, and scale the Sticky Mod to deform the area. **Falloff Radius**, which is on both the Sticky Mod and its offset, grows or shrinks the affected area, and so does scaling the offset sphere. The two multiply together, and the sphere grows with both, so it always shows how big the falloff is.
3. Move the offset control to determine what area of the mesh the Sticky Mod affects. Slide it around while deformed for a sliding bulge/divot effect, such as for a finger sliding across skin. Don't pull the offset too far from the mesh, or it won't know where to deform, especially if other areas of the same mesh are nearby. Scaling the offset only changes the falloff, not the Sticky Mod or its keys.

## Multiple Verts

If you select multiple vertices, the Sticky Mod gets created on the final vertex in the selection, and selected vertices get their weights flooded to 1, and others 0, and smoothed according to the **Smooth Map** value. Doing this also sets the falloff value very high and hides the offset, since those features aren’t very useful when relying on a painted map. These can be adjusted after creation.

## Options

**Falloff Radius** and **Smooth Map** are only used when making a Sticky Mod. Everything below them can be given to existing Sticky Mods with **Update Selected**.

**Mod Style:** Show the Sticky Mod as Maya's Display Handle, or as a Nurbs Curve shaped like a cube, sphere, diamond, locator, square, arrow, dumbbell, or half dumbbell. The arrow and dumbbells point out from the surface, and the square lies flat on it. Visualization Mode in the channel box switches between the handle and the curve. Nurbs Scale sets the size of the Nurbs Curve only.

**Force Display** turns on Nurbs Curves in the viewport, and Handles when they're used, so you can see it.

**Create Layer** makes the stickyMods_Lay layer on creation if it doesn’t exist, and adds stickyMods_Grp to it.

## Naming

New Sticky Mods get a name, a number, then the suffix, like arm_1_Stky.

**Custom Name** is used if it's filled, with the number and **Suffix** still on the end. If not, the mesh name gets used, stripped by **Underscore Stripping**. With Underscore Stripping set to 0, the text in the **Custom Stripping** field gets taken out of it instead, separated by spaces.

**Rename Selected** renames existing Sticky Mods and associated nodes, using the Naming parameters.

With **Remember UI State** on, Suffix, Custom Stripping, and Underscore Stripping are remembered.

## Extra Tips

- Also works on a single point on a Nurbs Curve, such as for hair.
- Aim Offset At Selection keeps pointing at the object as it moves. Can be blended on/off and keyed.
- Mirror flips across an axis of the undeformed mesh, so the pose doesn't matter, and copies the Sticky Mod's painted weights over too, with its rotations and attribute values as they are and no keys. Predictable on skinned meshes; experimental on caches.
- All Sticky Mods are stored in stickyMods_Grp, and on the stickyMods_Lay layer, if enabled.

# Technical Documentation

**API:** [Sticky Mod API](Sticky-Mod-API)

## Features

Each Sticky Mod is a Maya soft mod parented under a rivet. The rivet follows deformation of a vertex, or a point on a Nurbs Curve, so only the fix itself needs to be animated.

Sticky Mod comes as a free standalone tool, and is also built into AnimPolish. Both make the same Sticky Mods, so scenes work in either one.

- Works on rigged meshes, Alembic and other caches, and Nurbs Curves, with or without UVs.
- Only uses stock Maya nodes, so scenes open on any Maya install without plugins.
- Falloff Radius, Falloff Mode, and Falloff Curve stay live in the channel box, and weights can be painted at any time.
- Existing Sticky Mods can be mirrored, or copied and attached to new vertices with their pose, keys, and weights.
- One Sticky Mod can deform multiple meshes, such as clothing layered over skin.
- Every action is a single undo.

## Pages

- [Installation](Sticky-Mod-Installation)
- [Basic Use](Sticky-Mod-Basic-Use): Creating, painting, channel box attributes, and the Common Buttons.
- [Creation Options](Sticky-Mod-Creation-Options): The UI parameters for new Sticky Mods, and Update Selected.
- [Utilities](Sticky-Mod-Utilities): Orienting, aiming, mirroring, copying, and the Sticky Mod List.
- [Naming](Sticky-Mod-Naming)
- [Menus](Sticky-Mod-Menus)
- [Settings](Sticky-Mod-Settings)
- [Studio Admin](Sticky-Mod-Studio-Admin): Shared installs, and locking settings for everyone with `settings_overrides.json`.
- [How It Works](Sticky-Mod-How-It-Works): The node setup, attributes, and hierarchy.
- [API](Sticky-Mod-API): Common functions and technical usage.
- [Troubleshooting](Sticky-Mod-Troubleshooting)

## Sticky Mod in AnimPolish

In AnimPolish, Sticky Mod is the **📌 Sticky Mod** toolbar on the Deformers tab. The Sticky Mods and most controls are the same as in the standalone tool, so the rest of these pages apply. These parts are different:

- **Toolbar layout**: Create Sticky Mod, Add Geo, Remove Geo, the creation parameters, and Update Selected are at the top, followed by the **Naming** and **List** sub-toolbars.
- **Utilities**: The standalone Utilities tools are in the Sticky Mod Utilities menu, on the wrench button of the toolbar or its right-click menu, along with **Convert SM2 To SM1** and **Convert SM1 To SM2**. Mirror is **Mirror Across Undeformed Axis**, with the axis selected from its submenu. See [Toolbars](AnimPolish-Basic-Use#toolbars).
- **Common Buttons**: The Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon), deletes selected Sticky Mods. **Toggle Mute Deformer/s** (‘no’ icon) and **Toggle Show/Hide Data** (‘eye’ icon) also run on them, **Duplicate Deformer/s** copies them, and **Jump To Associated UI Section** opens the Sticky Mod toolbar. See [Common Buttons](AnimPolish-Basic-Use#common-buttons).
- **Load Parameters From Selection**: The toolbar's eyedropper fills Falloff Radius, Smooth Map, Mod Color, Offset Color, Mod Style, Nurbs Scale, Show Offset Sphere, and Show Axis from a selected Sticky Mod.
- **Naming**: The name field is labelled **Name** instead of Custom Name. It works the same way.
- **List**: Muted Sticky Mods are always shown in gray. **Highlight Active On Current Frame** shows a Sticky Mod in yellow when its Envelope is keyed and above 0 on the current frame.
- **Rivet**: Create Rivet is also in AnimPolish's Utilities menu, as **Rivet** under Rivet + Bake.
- **Settings**: **Use Sticky Mod 1 Tech** is in AnimPolish's Settings window. The other settings are AnimPolish's own. See [Settings](AnimPolish-Settings).
- **Weights**: AnimPolish's Weights menu has extra tools, like Flood Gradient From Proximity and Flood Gradient From Projection. See [Weights](AnimPolish-Weights).

## Requirements

- Tested in Maya 2023+, but may work in 2022+.
- No plugins or admin rights.

## Links

- [Sticky Mod Store Page](https://gum.co/sticky-mod)
- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
