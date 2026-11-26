
Smooths out lumps and pinches on meshes and Nurbs Curves. Each Iron adds keyable attributes to the mesh, and has a paintable map. Multiple Irons can be stacked.

## Basic Use

1. Select a mesh or Nurbs Curve. To only affect part of it, select vertices, edges, faces, or CVs instead.
2. Set Iterations, then press **Create Iron**.
3. Adjust or key the Iron's attributes in the channel box.

With components selected, all other vertices are flooded to 0 on the Iron's map, and the edge of the map is smoothed according to Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Iron 1 | Blends the Iron in and out, from 0 to 1. Key it to fade the smoothing on and off. |
| Iron 1 Iterations | How many times the Iron smooths the mesh, up to 100. It starts at the value of the Iterations field. Higher values smooth out larger lumps, but slow down playback. |

The long names are `iron_1_envelope` and `iron_1_iterations`. A Name replaces the number, IE: `Iron Tail` and `Iron Tail Iterations`.

## Options

| Control | Description |
| --- | --- |
| Create Iron | Creates an Iron on the selected meshes or curves, or on the selected components. |
| Iterations | The starting Iterations value for new Irons, up to 100. The default is 10. |
| Smooth Map | If components are selected, the edge of the map is smoothed this many times. |
| Hide Data | Hides the Iron's deformer node from the channel box's inputs. |

The eyedropper on the Iron toolbar, Load Settings From Selected Deformer, sets Iterations and Smooth Map from the Iron selected in the channel box.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Irons with this instead of a number. IE: `tail` makes `iron_tail_envelope`. Letters and numbers only. **Rename** applies it to the Irons selected in the channel box, and all associated nodes, and **Clear** empties the field. |

## How It Works

On a mesh, an Iron is a deltaMush at the top of the deformer stack, named like `body_GEO_iron_1_DeltaMush`, with its Displacement set to 0. That makes it smooth the deformed mesh without pulling it back toward the rest shape. The Iron attribute drives the deltaMush's envelope, and the Iterations attribute drives its Smoothing Iterations.

On a Nurbs Curve, an Iron is a blendShape named like `tail_CRV_iron_1_Bs`, since a deltaMush doesn't smooth curves. Its target is the curve rebuilt with fewer spans, then rebuilt back to its original span count, so the CVs are preserved. Each iteration removes one span, down to 1. Select CVs to only affect part of the curve.

Irons are live, and only use standard Maya nodes, so the rig still evaluates in parallel.

## Extra Tips

- Press **Paint Deformer Weights** and select the Iron from the list to paint where it applies.
- Playback speed is tied to the Iterations attribute. On a heavy mesh, lower it until the mesh plays back fast enough.
- The deltaMush's other attributes, such as Smoothing Step and Pin Border Vertices, can be changed on the deformer node in the Attribute Editor.
- Delete an Iron with the **Delete AnimPolish Systems** common button, with either of its attributes selected in the channel box. Both attributes and their keys are deleted.
- Rename runs on the Irons with either attribute selected in the channel box.
