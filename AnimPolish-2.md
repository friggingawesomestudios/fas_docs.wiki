# AnimPolish 2

A collection of mesh deformation tools for polishing finished animation in Maya. Each tool adds a deformer on top of the rig's own deformation, driven by a keyable attribute in the channel box, so the rig keeps working underneath and every fix can be dialed in, keyed, painted, muted, or deleted on its own.

AnimPolish works on any polygon mesh, animated or not, including rigs, referenced rigs, and Alembic caches. Most tools also work on Nurbs Curves, such as for nHair.

## Tools

**[Deformers tab](AnimPolish-Deformers)**

- [Sculpt](AnimPolish-Sculpt): Sculpt fixes by hand on any frame, as standard sculpts keyed in and out, or as Pose-To-Pose sculpts that blend from one pose to the next.
- [Sticky Mod](Sticky-Mod): A soft mod that follows along with the surface, for bulges, divots, and contact squash.
- [Glue](AnimPolish-Glue): Glues a mesh to another mesh, or pins it in world space.
- [Repel](AnimPolish-Repel): Keeps meshes, or parts of one mesh, from passing through each other, such as a shirt sinking into the body.
- [Iron](AnimPolish-Iron): Smooths out lumps and pinches.
- [Inflate](AnimPolish-Inflate): Inflates or deflates vertices along their normals.
- [Subdue](AnimPolish-Subdue): Smooths jitter and pops out of vertex motion over time.
- [Smear](AnimPolish-Smear): Drags a mesh behind itself on fast motion, like a smear frame.
- [Jiggle](AnimPolish-Jiggle): Makes a mesh swing past and settle to a stop when its motion changes, like a belly after a landing.
- [Flutter](AnimPolish-Flutter): Adds wind motion that plays on its own, such as for flags and leaves.

**[Workflows tab](AnimPolish-Workflows)**

- [Deformer Overview](AnimPolish-Deformer-Overview): Every deformer on every mesh, grouped by mesh in deformer stack order, with mute, reorder, and delete.
- [Shader Colors](AnimPolish-Shader-Colors): Bright materials for spotting interpenetrations.
- [Transform Jiggle](AnimPolish-Transform-Jiggle): Delays the animation of a transform, such as a Sticky Mod or a control, with optional overlap and settle.
- [Arc Tracker](AnimPolish-Arc-Tracker): Draws a curve along the path of a vertex, face, or transform, for checking arcs and spacing.
- [Bake-n-Blend](AnimPolish-Bake-n-Blend): Bakes heavy meshes to caches so the scene plays back fast.
- [Cache Pipeline](AnimPolish-Cache-Pipeline): Exports Alembic caches into their own lightweight polish scenes, and blends the result back onto the rigs.

**Menus**

- [Weights](AnimPolish-Weights): Paint, copy, paste, flood, mirror, and export the weight map of any deformer.
- [Utilities Menu](AnimPolish-Utilities-Menu): Rivets, Quick-Bake, Smooth Preview, and Maya's own deformers.

## Overview

- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Every deformer puts a keyable attribute on the mesh, usually from 0 to 1. Select it in the channel box to paint, mute, delete, duplicate, rename, or re-evaluate that tool.
- Most tools have a paintable weight map, and can be limited to part of the mesh on creation.
- Multiple meshes can be polished at once, and every action is a single undo.
- Hover over any control for its instructions, and open each tool's Quick Help window from the ? icon on its toolbar for the basics.
- Any tool can be torn off into its own window from its toolbar, or opened on its own from the shelf button's right-click menu.
- Empty fields that the current Mode needs show **Required** in red. Fields that are optional but speed things up show **Recommended** in yellow.

## Pages

- [Installation](AnimPolish-Installation)
- [Basic Use](AnimPolish-Basic-Use): The window layout, the shortcut buttons, the toolbars and their menus, Tear Off windows, the controls every tool shares, and the logic of the button colors.
- [Workflow](AnimPolish-Workflow): Where polish sits in the pipeline, and in what order to do it.
- [Settings and Menus](AnimPolish-Settings-and-Menus)
- [Studio Admin](AnimPolish-Studio-Admin): Shared installs, per-user settings folders, and locking settings for everyone with `settings_overrides.json`.
- [Troubleshooting](AnimPolish-Troubleshooting)
- [API](AnimPolish-API): The Python functions behind every button.

## Requirements

- Tested in Maya 2023+, but may work in 2022+. Local sculpts need Maya 2025+.
- No plugins or admin rights.

## Links

- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Sticky Mod Store Page](https://gum.co/sticky-mod), for the standalone version.
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
