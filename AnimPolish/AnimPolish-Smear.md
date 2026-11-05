
Makes a mesh drag behind itself on fast motion, like a smear frame in 2D animation. Each Smear adds a keyable attribute to the mesh, from 0 to 1, with a paintable map, and a Delay attribute for how many frames back it drags.

## Basic Use

Select a mesh, or some of its vertices, and press **Create Simple Smear** or **Create Advanced Smear**. The mesh is cached over the Frame Range, and the cache is played back Delay frames late and blended onto the mesh.

## Modes

**Simple Smear** is fully manual. It gets a `Smear 1 (Smpl)` attribute and a `Smear 1 Delay` attribute. Key `Smear 1 (Smpl)` to turn it on where you want it, and key the Delay to change how far back it drags. If the animation changes, delete it and create it again.

**Advanced Smear** turns itself on based on speed. Fast motion smears a lot, and slow motion barely at all. It gets a `Smear 1 (Adv)` attribute that can still be keyed or dialed back. The speed ease is keyed for you on the Smear's blendShape, from the speed of the mesh on each frame, so the attribute stays free to key. If the animation changes, press **Re-Evaluate**.

Both kinds use the same attribute names, `smear_1` and `smear_1_delay`. Only the nice name in the channel box shows the type.

**Convert Simple <--> Advanced** switches the Smears selected in the channel box between the two. The caches get reused, and the attribute names stay the same, so keys and scripts that read them keep working.

## Common Smear Settings

For both kinds of Smear.

| Control | Description |
| --- | --- |
| Delay | How many frames back the mesh smears towards. |
| Smooth Map | When running on selected vertices, all others get flooded to 0, and the map gets smoothed this many times. |
| Hide Data | Hides the cache duplicate from the outliner, and the blendShape and delay nodes from the channel box. |
| Frame Range | The frames that get cached. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Smear in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Blend Keys** gives it to the Smears selected in the channel box. |
| Custom Name | Names new Smears with this instead of a number. IE: `tail` makes `smear_tail`. **Rename** gives it to the Smears selected in the channel box. |
| Re-Evaluate | Re-caches the Advanced Smears selected in the channel box from the current animation, after changing the animation or painted weights. Settings and keys are kept. |
| Move To Top Of Stack On Re-Evaluate | Moves the Smear to the end of the deformer stack when re-evaluating, so it's applied after every other deformer. |

## Advanced Smear Settings

For Advanced Smears only. The fields apply to new Advanced Smears, and the **Update** buttons give them to the ones selected in the channel box, which is quick since the caches are reused.

| Control | Description |
| --- | --- |
| Ease In/Out | How many frames an Advanced Smear takes to ramp up and settle back. 1 is as fast as a Simple Smear. |
| Max Stretch | The max distance any vertex can smear, in scene units, so very fast motion doesn't tear the mesh apart. 0 is off. If you change the Delay, press an Update button again. |
| Directionally Aware Smearing | Only the trailing side of the mesh smears, and the leading side stays put. **Toggle Directional** flips it on the selected Smears, after a confirmation. If they don't all match, they all get turned on. |

## How It Works

Each Smear makes a hidden duplicate of the mesh and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/smear`. The cache's time is driven by the current time minus the Delay, clamped to the range, and the duplicate is blended onto the mesh with a blendShape that the Smear attribute drives. Since the cache is Alembic, Cached Playback keeps working with Smears in the scene.

An Advanced Smear reads how far the mesh moves each frame from the cache, scores each frame against the fastest one, and keys its blendShape's weight from that. Ease In/Out, Max Stretch, and Directionally Aware Smearing are applied to a processed copy of the cache, which is why the Update buttons are fast and Re-Evaluate isn't.

Processed copies can always be made again from the original cache, so the ones the scene doesn't use get cleaned up when it's saved, even from earlier sessions. If another version of the scene was using one, **Utilities > Relink Moved Caches** makes it again. The original caches are never cleaned up once a scene has been saved with them.

## Extra Tips

- Delete a Smear with the **Delete Deformer/s** shortcut button, with its attribute selected in the channel box. The cache files stay on disk. If no scene was saved with them yet, they get cleaned up when the scene is saved.
- Convert, Re-Evaluate, Rename, and the Update and Toggle buttons need the Smear's attribute selected in the channel box.
- Smears go on last, so they drag everything under them. Use Move To Top Of Stack On Re-Evaluate if other tools were added after one.
