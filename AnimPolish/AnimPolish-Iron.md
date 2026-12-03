<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Attributes](#attributes)
- [Parameters](#parameters)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Smooths out lumps and pinches on the deformed mesh or Nurbs Curve. Each Iron adds keyable attributes to the mesh and a paintable map. Multiple can be stacked.

## Basic Use

1. Select a mesh or Nurbs Curve. To only affect part of it, select vertices, edges, faces, or CVs instead.
2. Set Iterations, then press **Create Iron**.
3. Key the Iron attribute to fade the smoothing on and off.

With components selected, all other vertices get flooded to 0 on the map, and the edge of the map gets smoothed by Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Iron 1 | Blends the Iron in and out, from 0 to 1. Key it to fade the smoothing on and off. |
| Iron 1 Iterations | How many times the Iron smooths the mesh, up to 100. It starts at the value of the Iterations field. Higher values smooth out larger lumps, but slow down playback. |

The long names are `iron_1_envelope` and `iron_1_iterations`. A Name replaces the number, so ‘tail’ makes ‘Iron Tail’ and ‘Iron Tail Iterations’.

## Parameters

| Control | Description |
| --- | --- |
| Create Iron | Creates a paintable deformer that smooths out lumps and pinches on the selected meshes, Nurbs Curves, or components. |
| Iterations | How many times the new Iron smooths the mesh, up to 100. Higher values smooth out bigger lumps, but slow down playback. Change it later with the Iterations attribute in the channel box. |
| Smooth Map | If components are selected, the edge of the map gets smoothed this many times. |
| Hide Data | Hides the data nodes of new Irons in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |

**Load Parameters From Selection** on the Iron toolbar sets Iterations and Smooth Map from the selected Iron.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Irons with this instead of a number, so ‘tail’ makes ‘iron_tail_envelope’. Letters and numbers only. **Rename** renames the Irons selected in the channel box, and all associated nodes, to the Name. **Clear** clears the field. |

## How It Works

On a mesh, an Iron is a deltaMush at the top of the deformer stack, named like `body_GEO_iron_1_DeltaMush`, with its Displacement set to 0. That makes it smooth the deformed mesh without pulling it back toward the rest shape. The Iron attribute drives the deltaMush's envelope, and the Iterations attribute drives its Smoothing Iterations.

On a Nurbs Curve, an Iron is a blendShape named like `tail_CRV_iron_1_Bs`, since a deltaMush doesn't smooth curves. Its target is the curve rebuilt with fewer spans, then rebuilt back to its original span count, so the CVs are preserved. Each iteration removes one span, down to 1. Select CVs to only affect part of the curve.

Irons are live, and only use standard Maya nodes.

## Extra Tips

- Press the Common Button **Paint Deformer Weights** and select the Iron from the list to paint where it applies.
- Playback speed is tied to the Iterations attribute. On a heavy mesh, lower it until the mesh plays back fast enough.
- The deltaMush's other attributes, like Smoothing Step and Pin Border Vertices, can be changed on the deformer node in the attribute editor.
- To delete an Iron, select either of its attributes in the channel box and press the Common Button **Delete AnimPolish Systems**. Both attributes and their keys are deleted.
- Rename and Load Parameters From Selection run on the Irons with either attribute selected in the channel box, or on a selected mesh's only Iron when nothing is selected in the channel box.
