<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Workflows Tab Tools](#workflows-tab-tools)
<!-- /contents -->

# Overview

Workflows that support the deformation tools.

For where polish sits in the pipeline, and in what order to do it, see [Recommended Workflows](AnimPolish-Recommended-Workflows).

# Technical Documentation

## Workflows Tab Tools

- [Searchlight](AnimPolish-Searchlight): List the deformers on the meshes in the scene, grouped by mesh in deformer stack order.
- [Shader Roulette](AnimPolish-Shader-Roulette): Assign matte (Lambert) or shiny (Blinn) color materials to meshes, to easily spot clipping.
- [Arc Rider](AnimPolish-Arc-Rider): Draw a curve along the path of a vertex, face, or transform over time.
- [Bake-N-Blend](AnimPolish-Bake-N-Blend): Bake heavy meshes to blend shaped caches, and then delete all other live deformers, for faster playback.
- [Cache Flow](AnimPolish-Cache-Flow): Export alembic caches and import into their own lightweight scenes, for a fast polish workflow. Then blend them back into the original meshes/curves, or just ship the final caches if your pipeline supports it.
