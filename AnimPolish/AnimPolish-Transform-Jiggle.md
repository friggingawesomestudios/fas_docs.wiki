
Delays the animation of a transform, such as a Sticky Mod or a control, so it lags behind its own motion. Advanced Transform Jiggles also add drag and settle, so the transform trails behind, swings past, and settles to a stop. It runs on transforms, not meshes, and each Transform Jiggle adds keyable attributes to the transform.

## Basic Use

1. Choose **Simple** or **Advanced** at the top of the section.
2. Select one or more transforms, such as Sticky Mods or controls.
3. Set the Delay and the Frame Range, plus Strength, Settle, and Bounces for Advanced, then press **Create Simple Transform Jiggle** or **Create Advanced Transform Jiggle**. The button's label follows the choice.
4. Adjust or key the Transform Jiggle's attributes in the channel box.

Multiple transforms can be jiggled at once. If one of them moves another, such as the controls down a tail, the drivers are baked first, so the overlap adds up down the chain. A smaller Delay, such as 0.3 to 0.5, usually looks better on a chain.

## Modes

| Mode | Description |
| --- | --- |
| Simple | Only delays the transform's animation by the Delay value. |
| Advanced | Also drags behind, swings past, and settles to a stop, from the Strength, Settle, Bounces, Drag, and Subdue Motion in [Advanced Settings](#advanced-settings). |

| Control | Description |
| --- | --- |
| Create Simple Transform Jiggle / Create Advanced Transform Jiggle | Delays the animation of the selected transforms by the Delay value, as the chosen Mode. Advanced ones also get the Advanced Settings. |
| Convert Simple <--> Advanced | Converts the Transform Jiggles selected in the channel box between Simple and Advanced. New Advanced ones get the current Advanced Settings. The existing bake is reused, and Transform Jiggles that depend on them are re-baked. |
| Re-Evaluate | Re-bakes the Transform Jiggles selected in the channel box from the current animation, such as after the animation of the transform or its parents changes. Their settings, keys, and frame ranges are preserved, and Transform Jiggles that depend on them are re-evaluated too. With nothing selected in the channel box, it runs on the selected object's only Transform Jiggle. |

## Attributes

| Attribute | Description |
| --- | --- |
| Transform Jiggle 1 (Smpl) | Blends the Transform Jiggle on and off, from 0 to 1. An Advanced one shows `(Adv)` instead. |
| Transform Jiggle 1 Delay | How many frames the animation is delayed. |
| Transform Jiggle 1 Translate | How much of the delayed translation is used, from 0 to 1. |
| Transform Jiggle 1 Rotate | How much of the delayed rotation is used, from 0 to 1. |
| Transform Jiggle 1 Min X to Transform Jiggle 1 Max Z | The translate limits, if added. See [Translate Limits](#translate-limits). |

The long names are `transformJiggle_1`, `transformJiggle_1_delay`, `transformJiggle_1_translate`, `transformJiggle_1_rotate`, and `transformJiggle_1_minX` to `transformJiggle_1_maxZ`, for both Simple and Advanced. Converting only changes the `(Smpl)` or `(Adv)` in the nice name. A Name replaces the number, IE: `transformJiggle_tail`.

## Settings

These apply to both Simple and Advanced Transform Jiggles.

| Control | Description |
| --- | --- |
| Delay | How many frames new Transform Jiggles delay the animation. The default is 1. It can be changed later with the Delay attribute. |
| Hide Data | Hides the Transform Jiggle's data nodes from the channel box's inputs. They can still be found in the Node Editor. |

## Advanced Settings

These only show while Advanced is chosen, and only apply to Advanced Transform Jiggles. They're saved on each Transform Jiggle's duplicate, not as attributes on the transform, so change them with Re-Evaluate Post-Processing.

| Control | Description |
| --- | --- |
| Strength | How big the swing from Settle and Bounces is. 1 is the default size, 2 is twice as big, and 0 is off. It doesn't change Drag. |
| Settle | How many frames the motion takes to settle to a stop. It only changes the timing, not the size. 0 is off. The default is 12. |
| Bounces | How many times it swings past in the Settle time. 0 settles in without swinging past. The default is 2. |
| Drag | Smooths the motion out over this many extra frames, so it drags behind and eases into stops. 0 is off. |
| Subdue Motion | How many frames the motion is blurred over before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. Higher is smoother, but loses more detail. Only works with Settle on. 0 is off. |
| Re-Evaluate Post-Processing | Applies the current Strength, Settle, Bounces, Drag, and Subdue Motion to the Advanced Transform Jiggles selected in the channel box, or the selected object's only Transform Jiggle, without baking the animation again. Simple ones are skipped, and Transform Jiggles that depend on them are re-baked. Use the main Re-Evaluate button after the animation or frame range changes. |

Settle only reacts to changes in speed, so steady motion doesn't drag behind. Keep Settle divided by Bounces at 4 frames or more, since swings closer together than that can flicker.

## Translate Limits

| Control | Description |
| --- | --- |
| Add Translate Limits | Adds Min and Max translate limit attributes to the Transform Jiggles selected in the channel box. |
| Remove Translate Limits | Removes the translate limit attributes, and their keys, from the Transform Jiggles selected in the channel box. |
| Default Translate Limit | The starting value of new translate limits, as plus or minus this amount. The default is 100. |
| Add Translate Limits On Create | Adds translate limits to new Transform Jiggles, set to the Default Translate Limit. |

Translate limits determine how far the transform can move from where it would be without the Transform Jiggle, in its parent's space. Each axis gets a Min and a Max attribute. They are live, so they can be adjusted or keyed without a Re-Evaluate.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that are baked. See [Common Controls](AnimPolish-Basic-Use#common-controls). Outside the range, the transform holds the first or last baked pose. |
| Blend Start/End | Eases the Transform Jiggle in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. |
| Update Blend Keys | Applies Blend Start/End to the Transform Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Transform Jiggles selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The eyedropper next to Frame Range loads the frame range of the Transform Jiggle selected in the channel box. Re-Evaluate always uses each one's saved frame range. With a range shift-selected on the timeline, creating and Re-Evaluate ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Transform Jiggles with this instead of a number. IE: `tail` makes `transformJiggle_tail`. Letters and numbers only. |
| Rename | Renames the Transform Jiggles selected in the channel box, and all associated nodes, to the text in Name. |
| Clear | Clears the Name field, so new Transform Jiggles are numbered. |

## What Can't Be Jiggled

- A constrained transform. Use its parent, or a group above it.
- A transform with a locked Offset Parent Matrix.
- A transform whose Offset Parent Matrix is connected in a referenced rig. Use a group or control above it.
- A transform whose channels don't add up to its world matrix, such as a joint with Segment Scale Compensate under a scaled parent.

## How It Works

The transform's world space motion is baked onto a hidden duplicate, named like `tail_ctrl_1_Tjgl`, in `anipol_transformJiggle_Grp`. The duplicate plays that motion back late by the Delay value, and the transform follows it through a blendMatrix on its Offset Parent Matrix. The transform's own channels and keys are not changed. The main attribute drives the blendMatrix's envelope.

Since the motion is baked, a Transform Jiggle doesn't update when the animation changes. That's what Re-Evaluate is for.

## Extra Tips

- Delete a Transform Jiggle with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. On a Sticky Mod, this only deletes the Transform Jiggle.
- Multiple Transform Jiggles can be stacked on one transform.
- The eyedropper on the Transform Jiggle toolbar loads the Mode, Delay, Advanced Settings, and translate limit options from the Transform Jiggle selected in the channel box. The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, so bake a Transform Jiggle to the channels before a [Cache Pipeline](AnimPolish-Cache-Pipeline) export.
