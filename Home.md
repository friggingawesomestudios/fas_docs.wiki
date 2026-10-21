# AnimPolish 2

A collection of mesh deformation tools for polishing finished animation in Maya. Each tool adds a deformer on top of the rig's own deformation, driven by a keyable attribute in the channel box, so the rig keeps working underneath and every fix can be dialed in, keyed, painted, muted, or deleted on its own.

AnimPolish works on any polygon mesh, animated or not, including rigs, referenced rigs, and Alembic caches. Sticky Mod also works on Nurbs Curves.

## Tools

**Deformers tab**

- [Sculpt](Sculpt): Sculpt fixes by hand on any frame, as standard sculpts keyed in and out, or as Pose-To-Pose sculpts that blend from one pose to the next.
- [Sticky Mod](Sticky-Mod): A soft mod that follows along with the surface, for bulges, divots, and contact squash.
- [Wrap](Wrap): Wraps a mesh to another mesh, or pins it in world space.
- [Subdue](Subdue): Smooths jitter and pops out of vertex motion over time.
- [Smear](Smear): Drags a mesh behind itself on fast motion, like a smear frame.
- [Grow/Shrink](Grow-Shrink): Inflates or deflates vertices along their normals.
- [Iron](Iron): Smooths out lumps and pinches, live or baked.

**Workflows tab**

- [Deformer Overview](Deformer-Overview): Every deformer on every mesh, grouped by mesh in deformer stack order, with mute, reorder, and delete.
- [Assign Colors](Assign-Colors): Bright materials for spotting interpenetrations.
- [Bake-n-Blend](Bake-n-Blend): Bakes heavy meshes to caches so the scene plays back fast.
- [Caching](Caching): Exports Alembic caches into their own lightweight polish scenes, and blends the result back onto the rigs.

**Menus**

- [Weights](Weights): Paint, copy, paste, flood, mirror, and export the weight map of any deformer.
- [Utilities Menu](Utilities-Menu): Rivets, Quick-Bake, Smooth Preview, Copy and Paste Attrs, and Maya's own deformers.

## Overview

- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Every tool puts a keyable attribute on the mesh, from 0 to 1. Select it in the channel box to paint, mute, delete, rename, or re-evaluate that tool.
- Most tools have a paintable weight map, and can be limited to selected vertices on creation.
- Multiple meshes can be polished at once, and every action is a single undo.
- Hover over any control for its instructions, and open the Help section at the bottom of each tool for the basics.

## Pages

- [Installation](Installation)
- [Basic Use](Basic-Use): The window layout, the shortcut buttons, the controls every tool shares, and the logic of the button colors.
- [Workflow](Workflow): Where polish sits in the pipeline, and in what order to do it.
- [Settings and Menus](Settings-and-Menus)
- [Troubleshooting](Troubleshooting)
- [Scripting](Scripting): The Python functions behind every button.

## Requirements

- Tested in Maya 2024+, but likely compatible in 2022+. Local sculpts need Maya 2025+.
- No plugins or admin rights.

## Links

- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Sticky Mod Store Page](https://gum.co/sticky-mod), for the standalone version.
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
