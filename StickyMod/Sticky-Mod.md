# Sticky Mod 2

<!-- contents -->
**Contents**

- [Overview](#overview)
- [Pages](#pages)
- [Sticky Mod in AnimPolish](#sticky-mod-in-animpolish)
- [Requirements](#requirements)
- [Links](#links)
<!-- /contents -->

A soft mod that follows along with the surface, for quick fixes on animated meshes, such as bulges, divots, contact squash, and skin or cloth adjustments.

Each Sticky Mod is a Maya softMod parented under a rivet. The rivet follows deformation of a vertex (or a point on a Nurbs Curve), so the Sticky Mod and its falloff follow along with the surface, and only the fix itself needs to be animated.

Sticky Mod comes as a free standalone tool, and is also built into AnimPolish. Both make the same Sticky Mods, so scenes work in either one. See [Sticky Mod in AnimPolish](#sticky-mod-in-animpolish) for what's different there.

## Overview

- Works on rigged meshes, Alembic and other caches, and Nurbs Curves, with or without UVs.
- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Falloff Radius, Falloff Mode, and Falloff Curve stay live in the channel box, and weights can be painted at any time.
- Selecting multiple vertices floods and smooths a weight map from the selection. The Weights menu can flood, smooth, mirror, copy, paste, export, and import maps afterward.
- Existing Sticky Mods can be mirrored with their pose and weights, or copied and attached to new vertices with their pose, keys, and weights.
- The offset can be aimed at an object or camera, and blended on and off with a keyable attribute.
- Multiple meshes can be added to one Sticky Mod, such as for clothing layered over skin.
- Every action is a single undo.

## Pages

- [Installation](Sticky-Mod-Installation)
- [Basic Use](Sticky-Mod-Basic-Use)
- [Creation Options](Sticky-Mod-Creation-Options): The UI parameters for new Sticky Mods, and Update Selected.
- [Utilities](Sticky-Mod-Utilities): Orienting, aiming, mirroring, copying, and the Sticky Mod List.
- [Naming](Sticky-Mod-Naming)
- [Settings and Menus](Sticky-Mod-Settings-and-Menus)
- [Studio Admin](Sticky-Mod-Studio-Admin): Shared installs, and locking settings for everyone with `settings_overrides.json`.
- [How It Works](Sticky-Mod-How-It-Works): The node setup, attributes, and hierarchy.
- [API](Sticky-Mod-API): Common functions and technical usage.
- [Troubleshooting](Sticky-Mod-Troubleshooting)

## Sticky Mod in AnimPolish

In AnimPolish, Sticky Mod is the **📌 Sticky Mod** toolbar on the Deformers tab. The Sticky Mods, their parameters, and most controls are the same as in the standalone tool, so the rest of these pages apply. These parts are different:

- **Toolbar layout**: Create Sticky Mod, Add Geo, Remove Geo, the creation parameters, and Update Selected are at the top, followed by the **Naming** and **List** sub-toolbars.
- **Utilities**: The tools from the standalone Utilities section are in the Sticky Mod Utilities menu, on the wrench button of the toolbar, or its right-click menu. Mirror is **Mirror Across Undeformed Axis**, with the axis picked from its submenu. **Convert SM2 To SM1** and **Convert SM1 To SM2** are in the same menu. See [Toolbars](AnimPolish-Basic-Use#toolbars).
- **Common Buttons**: Sticky Mods work with AnimPolish's own Common Buttons. The Common Button **Delete AnimPolish Systems** deletes selected Sticky Mods, **Toggle Mute Deformer/s** and **Toggle Show/Hide Data** also run on selected Sticky Mods, **Duplicate Deformer/s** copies them, and **Jump To Associated UI Section** focuses the UI on the Sticky Mod toolbar for a selected Sticky Mod. See [Common Buttons](AnimPolish-Basic-Use#common-buttons).
- **Load Parameters From Selection**: The toolbar's eyedropper fills Falloff Radius, Smooth Map, Mod Color, Offset Color, Mod Style, Nurbs Scale, Show Offset Sphere, and Show Axis from a selected Sticky Mod.
- **Naming**: The name field is labelled **Name** instead of Custom Name. It works the same way.
- **List**: Muted Sticky Mods are always shown in gray. **Highlight Active On Current Frame** shows a Sticky Mod in yellow when its Envelope is keyed and above 0 on the current frame.
- **Rivet**: Create Rivet is also in AnimPolish's Utilities menu, as **Rivet** under Rivet + Bake.
- **Settings**: **Use Sticky Mod 1 Tech** is in AnimPolish's Settings window. Appearance, Common Buttons, and the other settings are AnimPolish's own. See [Settings and Menus](AnimPolish-Settings-and-Menus).
- **Weights**: AnimPolish's Weights menu has extra tools, like Flood Gradient From Proximity and Flood Gradient From Projection. See [Weights](AnimPolish-Weights).

## Requirements

- Tested in Maya 2023+, but may work in 2022+.
- No plugins or admin rights.

## Links

- [Sticky Mod Store Page](https://gum.co/sticky-mod)
- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
