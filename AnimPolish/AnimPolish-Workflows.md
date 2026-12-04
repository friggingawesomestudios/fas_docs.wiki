<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Workflows Tab Tools](#workflows-tab-tools)
  - [Menus](#menus)
<!-- /contents -->

# Overview

Workflows that support the deformation tools. This page also lists the menus.

For where polish sits in the pipeline, and in what order to do it, see [Workflow](AnimPolish-Workflow).

# Technical Documentation

## Workflows Tab Tools

- [Deformer Overview](AnimPolish-Deformer-Overview): List the deformers on the meshes in the scene, grouped by mesh in deformer stack order.
- [Shader Colors](AnimPolish-Shader-Colors): Assign matte (Lambert) or shiny (Blinn) color materials to meshes, to easily spot clipping.
- [Transform Jiggle](AnimPolish-Transform-Jiggle): Delay a transform's animation, such as a Sticky Mod or control, with optional drag and settle.
- [Arc Tracker](AnimPolish-Arc-Tracker): Draw a curve along the path of a vertex, face, or transform over time.
- [Bake-n-Blend](AnimPolish-Bake-n-Blend): Bake heavy meshes to blend shaped caches, and then delete all other live deformers, for faster playback.
- [Cache Pipeline](AnimPolish-Cache-Pipeline): Export alembic caches and import into their own lightweight scenes, for a fast polish workflow. Then blend them back into the original meshes/curves, or just ship the final caches if your pipeline supports it.

## Menus

- [Weights](AnimPolish-Weights): Painting, editing, flooding, mirroring, and exporting/importing deformer weights.
- [Utilities Menu](AnimPolish-Utilities-Menu): Extra general use tools, such as cycling cameras, rivets, Quick-Bake, mesh utilities, and Native Maya Deformers.
- [Attrs Menu](AnimPolish-Attrs-Menu): Copies, pastes, blends, zeroes, and does math on attribute values. If attributes are selected in the channel box, only those are used.
