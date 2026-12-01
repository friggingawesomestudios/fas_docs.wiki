
Makes a mesh drag behind itself on fast motion, like a smear frame in 2D animation. Each Smear adds a keyable attribute to the mesh, from 0 to 1, with a paintable map, and a Delay attribute for how many frames back it drags.

## Basic Use

Choose **Simple** or **Advanced** at the top of the section, select a mesh or Nurbs Curve, and press **Create Simple Smear** or **Create Advanced Smear**. The button's label follows the choice. To only affect part of the mesh, load those vertices into **Evaluated Verts** first. The mesh is cached over the Frame Range, and the cache is played back Delay frames late and blended onto the mesh.

## Modes

**Simple Smear** is fully manual. It gets a `Smear 1 (Smpl)` attribute and a `Smear 1 Delay` attribute. Key `Smear 1 (Smpl)` on where you want the Smear, and key the Delay to change how far back it drags.

**Advanced Smear** turns itself on based on speed. Fast motion smears a lot, and slow motion barely at all. It gets a `Smear 1 (Adv)` attribute that can still be keyed or lowered. The speed ease is keyed on the Smear's blendShape, from the speed of the mesh on each frame, so the attribute stays free to key.

Both types use the same attribute names, `smear_1` and `smear_1_delay`. Only the nice name in the channel box shows the type.

**Convert Simple <--> Advanced** switches the Smears selected in the channel box between the two types. The caches are reused, and the attribute names are preserved, so keys and scripts that read them still work.

## Re-Evaluate

A Smear is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Evaluate | Re-caches the Smears selected in the channel box, such as after the animation, painted weights, or frame range change. Each keeps its own frame range, and its Evaluated Verts unless Update Evaluated Verts On Re-Evaluate is on. Keys are preserved, and Advanced Smears also get the current Advanced Settings. If nothing is selected in the channel box, it runs on the selected mesh's only Smear. |

## Settings

For both types of Smear.

| Control | Description |
| --- | --- |
| Evaluated Verts | Optional. If filled, only these vertices are smeared, and all other vertices are flooded to 0 on the map. It also speeds up Advanced Smears. |
| Flood Verts | Optional. If filled, the map is flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts are flooded. |
| Delay | How many frames back the mesh smears towards. Sets the Delay attribute of new Smears. |
| Smooth Map | How many times the map is smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Evaluate | If enabled, Re-Evaluate uses the Evaluated Verts and Flood Verts fields instead of the ones saved on each Smear. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. Off by default. |
| Hide Data | Hides the blendShape and delay nodes from the channel box. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, and selected edges and faces load their vertices. The menu button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the Smear selected in the channel box, and **Clear**.

## Advanced Settings

These only show when **Advanced** is chosen, and only apply to Advanced Smears. The fields apply to new Advanced Smears, and **Re-Evaluate Post-Processing** applies them to existing ones.

| Control | Description |
| --- | --- |
| Ease In/Out | How many frames an Advanced Smear takes to ramp up and settle back. 1 is as fast as a Simple Smear. |
| Max Stretch | The maximum distance any vertex can smear, in scene units, so very fast motion doesn't tear the mesh apart. 0 is off. |
| Directionally Aware Smearing | If enabled, only the trailing side of the mesh smears, and the leading side stays in place. If disabled, the whole mesh smears. On by default. Not available on Nurbs Curves. |
| Directional Shaping Smoothness | How gradually Directionally Aware Smearing fades from the trailing side to the leading side, from 0 to 1. 1 fades across the whole mesh, and 0 is a hard cut. Grayed out while Directionally Aware Smearing is off. |
| Re-Evaluate Post-Processing | Applies the current Ease In/Out, Max Stretch, Directionally Aware Smearing, and Directional Shaping Smoothness to the Advanced Smears selected in the channel box, or to the selected mesh's only Smear. It's quick, since the caches are reused. Use the main Re-Evaluate button after the animation or frame range change. |

Max Stretch and Directionally Aware Smearing read each Smear's Delay attribute, so after changing the Delay, press Re-Evaluate Post-Processing again. Max Stretch is exact with a whole-number Delay. With a Delay like 1.5, vertices can pass the limit slightly on frames where the speed changes.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Smear in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Blend Keys** applies it to the Smears selected in the channel box. |
| Update Cache From Frame Range | Changes the Smears selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The eyedropper next to Frame Range loads the frame range of the Smear selected in the channel box. Re-Evaluate always uses each Smear's saved frame range. With a range shift-selected on the timeline, creating and Re-Evaluate ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Smears with this instead of a number. IE: `tail` makes `smear_tail`. Letters and numbers only. **Rename** applies it to the Smears selected in the channel box, and **Clear** empties the field. |

## How It Works

Each Smear creates a hidden duplicate of the mesh and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/smear`. The scene has to be saved first. The cache's time is driven by the current time minus the Delay, clamped to the range, and the duplicate is blended onto the mesh with a blendShape that the Smear attribute drives. Since the cache is Alembic, Cached Playback still works with Smears in the scene.

An Advanced Smear reads how far the mesh moves each frame from the cache, scores each frame against the fastest one, and keys its blendShape's weight from that. Ease In/Out, Max Stretch, and Directionally Aware Smearing are applied to a processed copy of the cache, which is why Re-Evaluate Post-Processing is fast and Re-Evaluate isn't.

The Evaluated Verts and Flood Verts are saved on the blendShape as `smearDeformVerts` and `smearFloodVerts`, for Re-Evaluate and Load From Selected Deformer.

Processed copies that the scene doesn't use are removed when it's saved, since they can be rebuilt from the original cache. If another version of the scene was using one, **Utilities > Relink Moved Caches** rebuilds it. The original caches are never removed once a scene has been saved with them.

## Extra Tips

- Convert, Rename, Update Blend Keys, and Load From Selected Deformer run on the Smear attributes selected in the channel box. Re-Evaluate, Re-Evaluate Post-Processing, and Update Cache From Frame Range do too, or run on a selected mesh's only Smear when nothing is selected in the channel box.
- The eyedropper on the Smear toolbar loads the type, Delay, Evaluated Verts, Flood Verts, and Smooth Map from the Smear selected in the channel box, plus the Advanced Settings from an Advanced Smear. The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End.
- Smears go on top of the deformer stack, so they drag everything under them. If other deformers are added on top of one later, move the Smear back to the top in the [Deformer Overview](AnimPolish-Deformer-Overview), then Re-Evaluate it.
- Delete a Smear with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
