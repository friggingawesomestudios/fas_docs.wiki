# Sticky Mod 2

Sticky Mod is a soft mod that stays stuck to the surface of a mesh as it deforms. It's built for quick shot fixes on animated characters: bulges, divots, contact squash, cloth and skin tweaks, and anything else you'd normally fix with a sculpt or a corrective.

Each Sticky Mod is a regular Maya softMod riding on a rivet. The rivet follows a vertex (or a point on a Nurbs Curve) through all of the mesh's existing deformation, so the Sticky Mod's handle and falloff move along with the character, and you only animate the fix on top.

Sticky Mod 2 is sold standalone and is also built into AnimPolish, in the Deformers tab. Both run the same code, so everything on this wiki applies to either one.

## Features

- Works on rigged meshes, Alembic and other caches, and Nurbs Curves, with or without UVs.
- Uses only stock Maya nodes. No plugins, so it works on any install and in any scene you hand off.
- Falloff Radius, Falloff Mode and Falloff Curve stay live in the channel box, and the weights can be painted at any time.
- Multi-vertex mode floods and smooths a weight map from your selection.
- Mirror, Copy and Attach existing Sticky Mods, with their pose, keys and weights.
- Aim the offset at an object or camera, blended on and off with a keyable attribute.
- Add extra meshes to one Sticky Mod, such as for clothing layered over skin.
- Every action is a single undo step.

## Pages

- [Installation](Installation)
- [Basic Use](Basic-Use)
- [Creation Options](Creation-Options)
- [Utilities](Utilities)
- [Naming](Naming)
- [Settings and Menus](Settings-and-Menus)
- [How It Works](How-It-Works): the node setup, attributes and hierarchy
- [Scripting](Scripting): common functions and technical usage
- [Troubleshooting](Troubleshooting)

## Requirements

- Maya 2022 or newer.
- No plugins or admin rights needed.

## Links

- [Sticky Mod store page](https://gum.co/sticky-mod)
- [AnimPolish store page](https://friggingawesome.gumroad.com/l/animpolish2)
- [Support and bug reports](https://www.friggingawesome.com/support)
