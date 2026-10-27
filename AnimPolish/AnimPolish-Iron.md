
Smooths out lumps and pinches. It adds keyable attributes to the mesh and a paintable map. Multiple can be stacked.

## Basic Use

Select a mesh and press **Iron**. To only affect part of it, load those vertices into Flood Vertices first. All other vertices get flooded to 0, smoothed according to Smooth Map.

## Attributes

| Attribute | Description |
| --- | --- |
| Iron 1 Envelope | Blends the Iron in and out, from 0 to 1. Key it to fade the smoothing on and off. |
| Iron 1 Iterations | Live Smooth only. How much each pass smooths, from 0 to 15. It starts at 15, which matches Baked Smooth. |

Playback speed of a Live Smooth Iron is tied to its Iterations. On a heavy mesh, lower it until it plays back fast enough, or switch to Baked Smooth.

With a Custom Name, the name takes the place of the number, like `Iron Tail Envelope`. A Baked Smooth only gets the Envelope attribute.

## Modes

| Mode | Description |
| --- | --- |
| Live Smooth | Iron runs its smoothing every frame. Fast to create, but heavy meshes play back slower. Follows changes to the animation on its own. |
| Baked Smooth | Iron steps through the playback range once and caches the smoothed mesh. Slower to create, but plays back fast. Press **Re-Evaluate** after the animation changes. |

Passes is how many times it smooths, and it's the same amount of smoothing in both modes. In Live Smooth mode, each pass above 1 adds another smoothing node, which can slow playback. In Baked Smooth mode it only makes the bake take a bit longer.

## Options

| Control | Description |
| --- | --- |
| Re-Evaluate | Updates the Irons selected in the channel box to the current Passes, in either mode. Baked Smooths also get re-baked from the current animation. With none selected, it runs on all Irons on the selected meshes. |
| Mute Baked Smooth | Mutes the Baked Smooths selected in the channel box, so the animation can be viewed without them. Press again to unmute. With none selected, it runs on all Baked Smooths on the selected meshes. |
| Flood Vertices | **Load** puts the selected vertices in the field. If it's filled, all other vertices get flooded to 0 on the new Iron's map, smoothed according to Smooth Map. |
| Deformed Vertices | If it's filled, only these vertices get deformed at all, which keeps heavy meshes fast. This is separate from the paintable map. |
| Smooth Map | How many times the map gets smoothed when flooding vertices. |
| Passes | How many times it smooths. See Modes. Not the same as the Iterations attribute, which sets how much each pass smooths. |
| Custom Name | Names new Irons with this instead of a number. IE: `tail` makes `iron_tail_envelope`. **Rename** gives it to the Irons selected in the channel box. |
| Hide Data | Keeps the Iron's blendShape and smoothing nodes out of the channel box's inputs. |
| Auto-Apply Deformed Vertices On Creation | On creation, only deforms the flooded vertices and a couple of rings around them, instead of using the Deformed Vertices field. Keeps it fast on heavy meshes. |

## Adjust Deformed Vertices

Changes which vertices the Irons selected in the channel box deform at all, after creation.

| Button | Description |
| --- | --- |
| Deform All Vertices | Makes them deform every vertex again. |
| Apply Deformed Vertices From Painted | Makes them only deform the painted area, plus a couple of rings around it so the edges still smooth properly. Faster on heavy meshes. |
| Reapply Deformed Vertices From Field | Makes them only deform the vertices loaded in the Deformed Vertices field. |

On a Baked Smooth, the change is saved and used on the next Re-Evaluate.

## How It Works

A Live Smooth Iron is a chain of `polyAverageVertex` nodes, one per Pass, whose output is a blendShape target on the mesh. The Envelope attribute drives the blendShape's envelope, and the Iterations attribute drives each node's iterations, up to 15, since one node barely changes past that.

A Baked Smooth Iron runs the same chain on a hidden duplicate over the playback range, at 15 iterations, writes the result to a geometry cache in the scene's folder in the Scene Data Path (see Settings), under `<scene>/iron`, and blends the duplicate onto the mesh. Its blendShape weight is keyed on over the baked frames and off outside them, with stepped keys, so the cache doesn't hold the first or last pose out there.

Irons made in older versions have one `iron_1` attribute. On a Live Smooth one it sets the iterations, from 0 to 1. They still work with every button.

## Extra Tips

- Press **Paint Deformer Weights** and pick the Iron from the list to paint where it applies.
- Delete an Iron with the **Delete Deformer/s** shortcut button, with either of its attributes selected in the channel box. Both attributes and their keys get deleted.
- Rename and the Adjust buttons need either of the Iron's attributes selected in the channel box. Re-Evaluate and Mute Baked Smooth use the ones selected in the channel box, or all of them on the selected meshes.
- Use Baked Smooth on heavy meshes, and set Pause Viewport On Bakes in Settings to make the bake faster.
