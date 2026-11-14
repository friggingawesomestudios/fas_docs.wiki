
Makes a mesh drag behind itself on fast motion, like a smear frame in 2D animation. Each Smear adds a keyable attribute to the mesh, from 0 to 1, with a paintable map, and a Delay attribute for how many frames back it drags.

## Basic Use

Select a mesh, or some of its vertices, and press **Create Simple Smear** or **Create Advanced Smear**. The mesh is cached over the Frame Range, and the cache is played back Delay frames late and blended onto the mesh.

## Modes

**Simple Smear** is fully manual. It gets a `Smear 1 (Smpl)` attribute and a `Smear 1 Delay` attribute. Key `Smear 1 (Smpl)` on where you want the Smear, and key the Delay to change how far back it drags.

**Advanced Smear** turns itself on based on speed. Fast motion smears a lot, and slow motion barely at all. It gets a `Smear 1 (Adv)` attribute that can still be keyed or lowered. The speed ease is keyed on the Smear's blendShape, from the speed of the mesh on each frame, so the attribute stays free to key.

Both types use the same attribute names, `smear_1` and `smear_1_delay`. Only the nice name in the channel box shows the type.

**Convert Simple <--> Advanced** switches the Smears selected in the channel box between the two types. The caches are reused, and the attribute names are preserved, so keys and scripts that read them still work.

## Re-Evaluate

A Smear is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Evaluate | Re-caches the Smears selected in the channel box over the current Frame Range. Run it after the animation, painted weights, or frame range change. Keys are preserved, and Advanced Smears also get the current Advanced Smear Settings. |
| Move To Top Of Stack On Re-Evaluate | When re-evaluating, moves the Smear to the top of the deformer stack, so it's evaluated after all other deformers. |

## Common Smear Settings

For both types of Smear.

| Control | Description |
| --- | --- |
| Delay | How many frames back the mesh smears towards. Sets the Delay attribute of new Smears. |
| Smooth Map | When running on selected vertices, all others are flooded to 0, and the map is smoothed this many times. |
| Hide Data | Hides the cache duplicate from the outliner, and the blendShape and delay nodes from the channel box. |

## Advanced Smear Settings

For Advanced Smears only. The fields apply to new Advanced Smears, and the **Re-Eval** buttons apply them to the Advanced Smears selected in the channel box. The Re-Eval buttons are quick, since the caches are reused.

| Control | Description |
| --- | --- |
| Ease In/Out | How many frames an Advanced Smear takes to ramp up and settle back. 1 is as fast as a Simple Smear. **Re-Eval Ease** applies it to the selected Smears. |
| Max Stretch | The maximum distance any vertex can smear, in scene units, so very fast motion doesn't tear the mesh apart. 0 is off. **Re-Eval Stretch** applies it to the selected Smears. If you change the Delay, press it again. |
| Directionally Aware Smearing | Only the trailing side of the mesh smears, and the leading side stays in place. Not available on Nurbs Curves. |
| Directional Shaping Smoothness | How gradually Directionally Aware Smearing fades from the trailing side to the leading side, from 0 to 1. 1 fades across the whole mesh, and 0 is a hard cut. |
| Re-Evaluate Directionality | Applies the current Directionally Aware Smearing and Directional Shaping Smoothness settings to the selected Smears. |

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Smear in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Blend Keys** applies it to the Smears selected in the channel box. |

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Smears with this instead of a number. IE: `tail` makes `smear_tail`. Letters and numbers only. **Rename** applies it to the Smears selected in the channel box, and **Clear** empties the field. |

## How It Works

Each Smear creates a hidden duplicate of the mesh and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/smear`. The cache's time is driven by the current time minus the Delay, clamped to the range, and the duplicate is blended onto the mesh with a blendShape that the Smear attribute drives. Since the cache is Alembic, Cached Playback still works with Smears in the scene.

An Advanced Smear reads how far the mesh moves each frame from the cache, scores each frame against the fastest one, and keys its blendShape's weight from that. Ease In/Out, Max Stretch, and Directionally Aware Smearing are applied to a processed copy of the cache, which is why the Re-Eval buttons are fast and Re-Evaluate isn't.

Processed copies that the scene doesn't use are removed when it's saved, since they can be rebuilt from the original cache. If another version of the scene was using one, **Utilities > Relink Moved Caches** rebuilds it. The original caches are never removed once a scene has been saved with them.

## Extra Tips

- Convert, Re-Evaluate, Rename, Update Blend Keys, and the Re-Eval buttons run on the Smear attributes selected in the channel box.
- Smears are applied last, so they drag everything under them. Use Move To Top Of Stack On Re-Evaluate if other deformers were added after one.
- Delete a Smear with the **Delete Deformer/s** common button, with its attribute selected in the channel box. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
