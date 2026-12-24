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

Inflates or deflates vertices along their normals, such as for restoring lost volume, bulging a muscle, or hiding skin inside clothing. It adds a keyable attribute to the mesh and a paintable map. Works on meshes only.

## Basic Use

1. Select a mesh, or the vertices, edges, or faces to inflate.
2. Set the **Value** and press **Create Inflate**.
3. Change or key the Inflate attribute in the channel box. Negative values deflate.

## Extra Tips

- The Value is a distance in scene units, so it inflates the same amount on big and small meshes.
- If an Inflate pinches in tight folds, put an Iron on top to smooth it out.
- Key it to restore volume only while a joint bends, such as an elbow or knee.

# Technical Documentation

**API:** [Inflate API](AnimPolish-API-Iron)

## Parameters

| Control | Description |
| --- | --- |
| Create Inflate | Creates a paintable deformer that inflates or deflates the selected meshes or components along their normals. |
| Value | The starting value of new Inflates. |
| Smooth Map | With components selected, all other vertices get flooded to 0, and the map gets smoothed this many times. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |

**Load Parameters From Selection** on the Inflate toolbar sets the Value from the selected Inflate attribute's current value, and loads its Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Inflate 1 | How far the vertices move along their normals, in scene units. Positive values inflate, and negative values deflate. |

The long name is `inflate_1`. A Name replaces the number, so ‘belly’ makes ‘Inflate Belly’, with the long name `inflate_belly`.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Inflates with this instead of a number, so ‘belly’ makes ‘inflate_belly’. Letters and numbers only. |
| Rename | Renames the Inflates selected in the channel box, and all associated nodes, to the Name. |

## How It Works

On most meshes, an Inflate is a `morph` deformer in Surface mode at the top of the deformer stack, named like `body_GEO_1_Infl`. Its target, `body_GEO_1_Infl_Tgt` in `anipol_inflate_Grp`, is a hidden copy of the Orig shape with a `blendShape` on it. The blendShape's target is the Orig shape pushed 1 unit along its normals by a `polyMoveVertex`, and the Inflate attribute drives the target's weight. Deformers under it can still be changed, added, or reordered.

On a mesh with something animated at the bottom of its deformer stack, such as an Alembic cache, the Orig shape changes every frame. Those meshes get a `textureDeformer` instead, with its Direction set to Normal, and the Inflate attribute drives its Offset.

## Notes

- Paint where an Inflate applies with the Common Button, **Paint Deformer Weights**.
- Very large values on thin parts, such as fingers, can push slightly sideways where the mesh folds tightly.
