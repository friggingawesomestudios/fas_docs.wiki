# Sticky Mod 2

A soft mod that follows along with the surface, for quick fixes on animated meshes, such as bulges, divots, contact squash, and skin or cloth adjustments.

Each Sticky Mod is a Maya softMod parented under a rivet. The rivet follows deformation of a vertex (or a point on a Nurbs Curve), so the Sticky Mod and its falloff follow along as the mesh moves, and only the fix itself needs to be animated.

Sticky Mod 2 is available standalone, and is also built into [AnimPolish](AnimPolish), in the Deformers tab. Both use the same code, so everything in this section applies to both.

## In AnimPolish

The Sticky Mod section in AnimPolish has the same controls as the standalone window, with these differences:

- There's no Delete button. Delete Sticky Mods with the **Delete Deformer/s** common button at the top of the window, with their handles selected.
- Convert SM2 To SM1 and Convert SM1 To SM2 are in **Utilities > Sticky Mod**, and Settings are AnimPolish's own. See [Settings and Menus](AnimPolish-Settings-and-Menus).
- Sticky Mods show up in the [Deformer Overview](AnimPolish-Deformer-Overview), count as polish for [Bake-n-Blend](AnimPolish-Bake-n-Blend) and the Select All Polished Meshes common button, and are muted by the Mute Deformer/s common button.
- After adding other AnimPolish tools to a mesh with Sticky Mods on it, pick them in the Sticky Mod List and press **Move To Top** so the handles sit back on the surface. See [Workflow](AnimPolish-Workflow#deformer-order).

## Overview

- Works on rigged meshes, Alembic and other caches, and Nurbs Curves, with or without UVs.
- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Falloff Radius, Falloff Mode, and Falloff Curve stay live in the channel box, and weights can be painted at any time.
- Selecting multiple vertices floods and smooths a weight map from the selection.
- Existing Sticky Mods can be mirrored with their pose and weights, or copied and attached to new vertices with their pose, keys, and weights.
- The offset can be aimed at an object or camera, and blended on and off with a keyable attribute.
- Multiple meshes can be added to one Sticky Mod, such as for clothing layered over skin.
- Every action is a single undo.

## Pages

- [Installation](Sticky-Mod-Installation)
- [Basic Use](Sticky-Mod-Basic-Use)
- [Creation Options](Sticky-Mod-Creation-Options)
- [Utilities](Sticky-Mod-Utilities)
- [Naming](Sticky-Mod-Naming)
- [Settings and Menus](Sticky-Mod-Settings-and-Menus)
- [Studio Admin](Sticky-Mod-Studio-Admin): Shared installs, and forcing settings for everyone with `studio_overrides.json`.
- [How It Works](Sticky-Mod-How-It-Works): The node setup, attributes, and hierarchy.
- [API](Sticky-Mod-API): Common functions and technical usage.
- [Troubleshooting](Sticky-Mod-Troubleshooting)

## Requirements

- Tested in Maya 2024+, but may work in 2022+.
- No plugins or admin rights.

## Links

- [Sticky Mod Store Page](https://gum.co/sticky-mod)
- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
