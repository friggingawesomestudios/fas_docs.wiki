<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Deformers Tab Tools](#deformers-tab-tools)
<!-- /contents -->

# Overview

Tools that create deformers on meshes. Each one adds a deformer on top of the mesh's existing deformation, with a keyable attribute in the channel box, so every fix can be keyed, painted, muted, or deleted individually. Whiplash is the exception: It delays the animation of transforms, like Sticky Mods and controls, and puts its keyable attributes on the transforms instead of a mesh.

See [Recommended Workflows](AnimPolish-Recommended-Workflows) for what order to use them in, and [Basic Use](AnimPolish-Basic-Use#common-controls) for the controls they share.

# Technical Documentation

## Deformers Tab Tools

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
