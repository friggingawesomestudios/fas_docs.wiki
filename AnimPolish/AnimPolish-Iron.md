<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Parameters](#parameters)
  - [Attributes](#attributes)
  - [Naming](#naming)
  - [How It Works](#how-it-works)
  - [Notes](#notes)
<!-- /contents -->

# Overview

Smooths out lumps and pinches on the deformed mesh. It adds keyable attributes to the mesh and a paintable map.

## Basic Use

1. Select a mesh, or the vertices, edges, or faces to smooth.
2. Set the **Iterations** and press **Create Iron**.
3. Key the Iron attribute to fade the smoothing on and off.

## Extra Tips

- Change the Iterations attribute in the channel box to smooth more or less, but be aware that higher iterations means slower playback.
- The delta mush's other settings, like Smoothing Step, can be changed in the attribute editor, or in channel box inputs if Hide Data is off.
- Iron smooths away detail as well as lumps, so keep its map to just the problem areas.

# Technical Documentation

**API:** [Iron API](AnimPolish-API-Iron)

## Parameters

| Control | Description |
| --- | --- |
| Create Iron | Creates a paintable deformer that smooths out lumps and creases on the selected meshes or components. Also works on Nurbs Curves and their CVs. |
| Iterations | How many times the new Iron smooths the mesh, up to 100. Higher values smooth out bigger lumps, but slow down playback. |
| Smooth Map | If vertices are selected, the edge of the map gets smoothed this many times. All other vertices get flooded to 0. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |

**Load Parameters From Selection** on the Iron toolbar loads the Iterations and Smooth Map from the selected Iron.

## Attributes

| Attribute | Description |
| --- | --- |
| Iron 1 | Blends the Iron in and out, from 0 to 1. |
| Iron 1 Iterations | How many times the Iron smooths the mesh, up to 100. It starts at the value of the Iterations field. |

The long names are `iron_1_envelope` and `iron_1_iterations`. A Name replaces the number, so ‘tail’ makes ‘Iron Tail’ and ‘Iron Tail Iterations’. Deleting either attribute with the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon), deletes both, and their keys.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Irons with this instead of a number, so ‘tail’ makes ‘iron_tail_envelope’. Letters and numbers only. |
| Rename | Renames the Irons selected in the channel box, and all associated nodes, to the Name. |

## How It Works

On a mesh, an Iron is a delta mush at the top of the deformer stack, named like `body_GEO_iron_1_DeltaMush`, with its Displacement set to 0. That makes it smooth the deformed mesh without pulling it back toward the rest shape. The Iron attribute drives its envelope, and the Iterations attribute drives its Smoothing Iterations.

On a Nurbs Curve, an Iron is a blend shape named like `tail_CRV_iron_1_Bs`, since a delta mush doesn't smooth curves. Its target is the curve rebuilt with fewer spans, then rebuilt back to its original span count. Each iteration removes one span, down to 1.

## Notes

- Paint where an Iron applies with the Common Button, **Paint Deformer Weights**.
