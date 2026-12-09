<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Tools](#tools)
  - [Key Features](#key-features)
  - [Pages](#pages)
  - [Requirements](#requirements)
  - [Links](#links)
<!-- /contents -->

# Overview

A collection of mesh deformation tools for polishing finished animation in Maya. Each tool adds a deformer on top of the mesh's existing deformation, driven by a keyable attribute in the channel box, so the rig keeps working underneath and every fix can be keyed, painted, muted, or deleted on its own.

AnimPolish works on any polygon mesh, animated or not, including rigs, referenced rigs, and Alembic caches. Most tools also work on Nurbs Curves, such as for nHair.

Hover over any button or field to see what it does. Each tool's Quick Help window, from the ? button on its toolbar, has the basics, and **Help > Getting Started** has the essential tips. If the UI is slow to launch or looks wrong, **Help > Compatibility Wizard** walks through the settings that speed up launching or fix display quirks.

# Technical Documentation

**API:** [AnimPolish API](AnimPolish-API)

## Tools

**[Deformers tab](AnimPolish-Deformers-Tab)**: Tools that create deformers on meshes.

- [Sculpt](AnimPolish-Sculpt): Animate custom sculpts on meshes and nurbs curves.
- [Sticky Mod](Sticky-Mod): A soft mod that follows along with the surface, for quick fixes on animated meshes.
- [Glue](AnimPolish-Glue): Glue meshes to other meshes using proximity wraps, or lock them in world space.
- [Repel](AnimPolish-Repel): Push the surface of a mesh away from a collider mesh, like footprints in snow, or a body against a mattress.
- [Iron](AnimPolish-Iron): Smooth out lumps and creases in deformation, using a Delta Mush under the hood.
- [Inflate](AnimPolish-Inflate): Inflate or deflate vertices along their normals, such as for restoring lost volume, bulging a muscle, or hiding skin inside clothing.
- [Subdue](AnimPolish-Subdue): Smooth out jitter and pops in a mesh’s motion, such as from a noisy simulation or rushed animation.
- [Schmear](AnimPolish-Schmear): Smear meshes back towards where they were earlier. Useful for added fake motion blur smear frames.
- [Blubber](AnimPolish-Blubber): Jiggle meshes on a spring when their motion changes, like a belly or cheeks after a landing.
- [Whiplash](AnimPolish-Whiplash): Delay the animation of transforms, such as a Sticky Mod or a chain of controls, to create jiggle and overlapping action. Useful for antennae, tails, skirts, and strands of hair.
- [Flutter](AnimPolish-Flutter): Add wind or rolling surface motion to meshes, such as for flags, leaves, water, or banners, as lightweight, live non-linear deformers.

**[Workflows tab](AnimPolish-Workflows-Tab)**: Workflows that support the deformation tools.

- [Searchlight](AnimPolish-Searchlight): List the deformers on the meshes in the scene, grouped by mesh in deformer stack order.
- [Shader Roulette](AnimPolish-Shader-Roulette): Assign matte (Lambert) or shiny (Blinn) color materials to meshes, to easily spot clipping.
- [Arc Rider](AnimPolish-Arc-Rider): Draw a curve along the path of a vertex, face, or transform over time.
- [Bake-N-Blend](AnimPolish-Bake-N-Blend): Bake heavy meshes to blend shaped caches, and then delete all other live deformers, for faster playback.
- [Cache Flow](AnimPolish-Cache-Flow): Export alembic caches and import into their own lightweight scenes, for a fast polish workflow. Then blend them back into the original meshes/curves, or just ship the final caches if your pipeline supports it.

**[Menus](AnimPolish-Menus)**: The menu bar at the top of the UI.

- [General Menu](AnimPolish-General-Menu): Settings, resetting the UI state, and exploring AnimPolish folders.
- [Weights](AnimPolish-Weights): Painting, editing, flooding, mirroring, and exporting/importing deformer weights.
- [Utilities Menu](AnimPolish-Utilities-Menu): Extra general use tools, such as cycling cameras, rivets, Quick-Bake, mesh utilities, and Native Maya Deformers.
- [Attrs Menu](AnimPolish-Attrs-Menu): Copies, pastes, blends, zeroes, and does math on attribute values.
- [Help Menu](AnimPolish-Help-Menu): Learn how to use AnimPolish.

## Key Features

- Only uses stock Maya nodes. No plugins are required, so scenes can be opened on any Maya install.
- Every deformer puts a keyable attribute on the mesh, usually from 0 to 1. Select it in the channel box to paint, mute, delete, duplicate, rename, or Re-Eval that tool.
- Most tools have a paintable weight map, and can be limited to part of the mesh on creation.
- Multiple meshes can be polished at once, and every action is a single undo.
- Right-click the AnimPolish shelf button to open any tool in its own window, without opening the main UI.

## Pages

- [Installation](AnimPolish-Installation)
- [Basic Use](AnimPolish-Basic-Use): The UI layout, toolbars, channel box selection, button colors, the Common Buttons, the controls every tool shares, Re-Bake + Re-Eval, Tear Off windows, and Settings.
- [Recommended Workflows](AnimPolish-Recommended-Workflows): Where polish sits in the pipeline, and in what order to do it.
- [Settings](AnimPolish-Settings): How AnimPolish behaves and looks, how its window docks, and where its data is saved.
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
