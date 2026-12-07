<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Cameras](#cameras)
  - [Rivet + Bake](#rivet--bake)
  - [Mesh Utils](#mesh-utils)
  - [Misc](#misc)
  - [Native Maya Deformers](#native-maya-deformers)
<!-- /contents -->

# Overview

The **Utilities** menu in the AnimPolish menu bar holds extra general use tools, grouped under labeled dividers, with Maya's own deformers in the **Native Maya Deformers** submenu at the bottom. The menu and the submenu can both be torn off.

Attribute values are copied, pasted, and changed in the [Attrs Menu](AnimPolish-Attrs-Menu), and moved caches are relinked with **Relink Moved Caches** in the [General menu](AnimPolish-Settings-and-Menus#general-menu). Sculpt, Sticky Mod, Schmear, Blubber, Whiplash, and Flutter have their own Utilities menus, on the wrench icon of their toolbar and at the top of its right-click menu. See [Sculpt](AnimPolish-Sculpt), [Sticky Mod Utilities](Sticky-Mod-Utilities), [Schmear](AnimPolish-Schmear), [Blubber](AnimPolish-Blubber), [Whiplash](AnimPolish-Whiplash), and [Flutter](AnimPolish-Flutter).

# Technical Documentation

**API:** [Utilities API](AnimPolish-API-Utilities)

## Cameras

| Item | Description |
| --- | --- |
| Cycle Cameras | Cycles the viewport through all cameras in the scene. The viewport needs to be active, so click the gray area above it first if it isn't. |
| Cycle Cameras (Skip Ortho) | Cycles the viewport through all cameras in the scene, skipping orthographic cameras. |

## Rivet + Bake

| Item | Description |
| --- | --- |
| Rivet | Pins a locator to the selected vertex that follows the position and rotation of the surface underneath it, named like `body_GEO_Riv`. It's the same rivet Sticky Mods use. See [Create Rivet](Sticky-Mod-Utilities#create-rivet). |
| Quick-Bake Selected | Bakes keys on the selected objects over the playback range, with the viewport disabled for speed. If interrupted, use Fix Viewport to turn viewport refresh back on. |
| Rivet + Quick-Bake | Creates a rivet on the selected vertex and bakes keys on it, with the viewport disabled for speed. The rivet is then deleted, leaving a plain keyed locator. |
| Riveted Plane + Quick-Bake | Same as Rivet + Quick-Bake, but with a 1x1 polyPlane instead of a locator, named like `body_GEO_Pol`, such as for a surface to wrap or constrain to. |
| Fix Viewport | Turns viewport refresh back on, if it's still disabled after an interrupted Quick-Bake. |

## Mesh Utils

| Item | Description |
| --- | --- |
| Extract Animated Faces | Duplicates the selected faces with their animation intact, to make a simple driver surface for Glue To Mesh, and various other uses. The new mesh goes in `anipol_extractFaces_Grp`, named like `body_GEO_1_extractFaces`, and stays connected to the original so it follows deformation. |
| Select Intersecting Vertices | Selects the vertices of the other selected meshes or groups that are inside the first selected mesh, such as clothing intersecting a body or hair intersecting a scalp. It checks the current deformed pose, and works with holes, overlapping shells, and flipped normals. |
| Smooth Preview + (1-Div) | Turns on Smooth Mesh Preview with 1 division on the selected meshes and groups, and every mesh under them. |
| Smooth Preview + (2-Div) | Turns on Smooth Mesh Preview with 2 divisions on the selected meshes and groups, and every mesh under them. |

## Misc

| Item | Description |
| --- | --- |
| Parent Cluster Inverse Matrix | Connects the parent inverse matrix of each selected cluster handle to its cluster, so it only deforms when the handle itself moves, not when its parents move. Runs on selected cluster handles. |

## Native Maya Deformers

Maya's own deformers from the Deform menu, most with their option boxes. Each one runs on the selection the same way it does in Maya. Deformers your version of Maya doesn't have are left out.

| Item | Description |
| --- | --- |
| Cluster | Creates a cluster, a basic paintable deformer driven by a transform. |
| Delta Mush | Similar to Smooth, but instead of a general smooth, the mesh always tries to return to the vertex relationships it had in the pose the Delta Mush was created in. Recommended to create in a T-pose. |
| Tension | Like Delta Mush, but also pulls stretched and squashed edges back towards their original lengths. Useful for skin that stretches or collapses. |
| Solidify | Keeps part of a mesh rigid, holding its shape and thickness while the surface underneath deforms. Useful for buckles, armor plates, and buttons. |
| Lattice | Deforms the selected geo with a lattice cage. Useful for broad shape changes. |
| Soft Modification | Creates a native soft mod with a falloff around the selection. Like Sticky Mod, but simpler, and without any ride-along functionality. |
| Sculpt | Pushes geo outwards with a sphere-shaped influence object. Useful for bulges and dents. |
| Shrink Wrap | Pushes one mesh’s components towards the surface of another mesh. Select the mesh to push first, and the target mesh last. |
| Wire | Enters Wire Tool creation mode. Select the geo, press Enter, then select the curve that will deform it. |
| Jiggle | Adds secondary jiggle to the selected geo or vertices as they move. |
| Bend | Bends the selected geo along an arc. |
| Flare | Tapers or flares the selected geo along an axis. |
| Sine Wave | Sends sine waves through the selected mesh. Useful for water, wind, and general noise. |
| Radial Wave | Sends ripples outwards through the selected mesh. Useful for impact when objects fall into water. |
| Squash | Squashes and stretches the selected geo while preserving its volume. |
| Twist | Twists the selected geo around an axis. |
