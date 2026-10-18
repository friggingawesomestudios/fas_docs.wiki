# Sticky Mod 2

A soft mod that follows along with the surface, for quick fixes on animated meshes, such as bulges, divots, contact squash, and skin or cloth adjustments.

Each Sticky Mod is a Maya softMod parented under a rivet. The rivet follows deformation of a vertex (or a point on a Nurbs Curve), so the Sticky Mod and its falloff follow along as the mesh moves, and only the fix itself needs to be animated.

Sticky Mod 2 is available standalone, and is also built into AnimPolish, in the Deformers tab. Both use the same code, so everything in this documentation applies to both.

## Overview

- Works on rigged meshes, Alembic and other caches, and Nurbs Curves, with or without UVs.
- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Falloff Radius, Falloff Mode and Falloff Curve stay live in the channel box, and weights can be painted at any time.
- Selecting multiple vertices floods and smooths a weight map from the selection.
- Existing Sticky Mods can be mirrored, copied and attached to new vertices, with their pose, keys and weights.
- The offset can be aimed at an object or camera, and blended on and off with a keyable attribute.
- Multiple meshes can be added to one Sticky Mod, such as for clothing layered over skin.
- Every action is a single undo.

## Pages

- [Installation](Installation)
- [Basic Use](Basic-Use)
- [Creation Options](Creation-Options)
- [Utilities](Utilities)
- [Naming](Naming)
- [Settings and Menus](Settings-and-Menus)
- [How It Works](How-It-Works): the node setup, attributes and hierarchy.
- [Scripting](Scripting): common functions and technical usage.
- [Troubleshooting](Troubleshooting)

## Requirements

- Tested in Maya 2024+, but likely compatible in 2022+.
- No plugins or admin rights.

## Links

- [Sticky Mod Store Page](https://gum.co/sticky-mod)
- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish2)
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
