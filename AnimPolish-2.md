# AnimPolish 2

<!-- contents -->
**Contents**

- [Tools](#tools)
- [Overview](#overview)
- [Pages](#pages)
- [Requirements](#requirements)
- [Links](#links)
<!-- /contents -->

A collection of mesh deformation tools for polishing finished animation in Maya. Each tool adds a deformer on top of the mesh's existing deformation, driven by a keyable attribute in the channel box, so the rig keeps working underneath and every fix can be keyed, painted, muted, or deleted on its own.

AnimPolish works on any polygon mesh, animated or not, including rigs, referenced rigs, and Alembic caches. Most tools also work on Nurbs Curves, such as for nHair.

## Tools

**[Deformers tab](AnimPolish-Deformers)**

- [Sculpt](AnimPolish-Sculpt): Animate custom sculpts on meshes and Nurbs Curves.
- [Sticky Mod](Sticky-Mod): A soft mod that follows along with the surface, for quick fixes on animated meshes.
- [Glue](AnimPolish-Glue): Glue meshes to other meshes, or lock them in world space.
- [Repel](AnimPolish-Repel): Keep meshes, or parts of one mesh, from passing through each other.
- [Iron](AnimPolish-Iron): Smooth out lumps and pinches.
- [Inflate](AnimPolish-Inflate): Inflate or deflate vertices along their normals.
- [Subdue](AnimPolish-Subdue): Soften vertex motion over time.
- [Smear](AnimPolish-Smear): Smear meshes back towards where they were a few frames earlier.
- [Jiggle](AnimPolish-Jiggle): Jiggle meshes on a spring when their motion changes.
- [Flutter](AnimPolish-Flutter): Add wind motion to meshes.

**[Workflows tab](AnimPolish-Workflows)**

- [Deformer Overview](AnimPolish-Deformer-Overview): List the deformers on the meshes in the scene, grouped by mesh in deformer stack order.
- [Shader Colors](AnimPolish-Shader-Colors): Assign matte (Lambert) or shiny (Blinn) color materials to meshes, to easily spot interpenetrations.
- [Transform Jiggle](AnimPolish-Transform-Jiggle): Delay a transform's animation, such as a Sticky Mod or control, with optional drag and settle.
- [Arc Tracker](AnimPolish-Arc-Tracker): Draw a curve along the path of a vertex, face, or transform over time.
- [Bake-n-Blend](AnimPolish-Bake-n-Blend): Bake heavy meshes to caches for faster playback.
- [Cache Pipeline](AnimPolish-Cache-Pipeline): Export Alembic caches into their own lightweight scenes, for a fast polish workflow.

**Menus**

- [Weights](AnimPolish-Weights): Painting, editing, flooding, mirroring, and exporting/importing deformer weights.
- [Utilities Menu](AnimPolish-Utilities-Menu): Extra general use tools, such as cycling cameras, rivets, Quick-Bake, mesh utilities, and Native Maya Deformers.
- [Attrs Menu](AnimPolish-Attrs-Menu): Copies, pastes, blends, zeroes, and does math on attribute values.

## Overview

- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Every deformer puts a keyable attribute on the mesh, usually from 0 to 1. Select it in the channel box to paint, mute, delete, duplicate, rename, or Re-Eval that tool. Buttons that work on the channel box selection also run on a selected mesh with only one of that tool.
- Most tools have a paintable weight map, and can be limited to part of the mesh on creation.
- Multiple meshes can be polished at once, and every action is a single undo.
- Hover over any button or field to see what it does, and open each tool's Quick Help window from the ? button on its toolbar for the basics. **Help > Getting Started** has the essential tips.
- Right-click the AnimPolish shelf button to open any tool in its own window, without opening the main UI, or tear a tool off the main UI from its toolbar.
- Empty fields that the current Mode needs show **Required** in red. Fields that are optional but speed things up show **Recommended** in yellow.

## Pages

- [Installation](AnimPolish-Installation)
- [Basic Use](AnimPolish-Basic-Use): The UI layout, the toolbars and their buttons, channel box selection, the button color logic, the Common Buttons, the controls every tool shares, Re-Bake + Re-Eval, Tear Off windows, and Settings.
- [Workflow](AnimPolish-Workflow): Where polish sits in the pipeline, and in what order to do it.
- [Settings and Menus](AnimPolish-Settings-and-Menus)
- [Settings Overrides](AnimPolish-Settings-Overrides): Locking settings and UI parameters for everyone using an install with `settings_overrides.json`, and the name of every setting.
- [Studio Admin](AnimPolish-Studio-Admin): Shared installs, shelf and menu launchers, per-user settings folders, and locking settings for everyone with `settings_overrides.json`.
- [Troubleshooting](AnimPolish-Troubleshooting)
- [API](AnimPolish-API): The Python functions behind every button.

## Requirements

- Tested in Maya 2023+, but may work in 2022+. Local sculpts need Maya 2025+.
- No plugins or admin rights.

## Links

- [AnimPolish Store Page](https://friggingawesome.gumroad.com/l/animpolish-premium)
- [Sticky Mod Store Page](https://gum.co/sticky-mod), for the standalone version.
- [Contact](https://www.friggingawesome.com/support), for bug reports and questions.
