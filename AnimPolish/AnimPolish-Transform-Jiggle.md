
Delays the animation of a transform, such as a Sticky Mod or a control, so it lags behind its own motion. Advanced Transform Jiggles also add overlap and settle, so the transform drags behind, swings past, and settles to a stop. It runs on transforms, not meshes, and each Transform Jiggle adds keyable attributes to the transform.

## Basic Use

1. Select one or more transforms, such as Sticky Mods or controls.
2. Set the Delay in Common Jiggle Settings, and the Frame Range, then press **Create Simple Transform Jiggle** or **Create Advanced Transform Jiggle**.
3. Adjust or key the Transform Jiggle's attributes in the channel box.
4. Press **Re-Evaluate** whenever the animation of the transform or its parents changes.

Multiple transforms can be jiggled at once. If one of them moves another, such as the controls down a tail, the drivers are baked first, so the overlap adds up down the chain.

## Simple and Advanced

| Type | Description |
| --- | --- |
| Simple | Delays the transform's animation by the Delay value. |
| Advanced | Also bakes in the Overlap, Settle, and Bounces from Advanced Jiggle Settings. |

| Control | Description |
| --- | --- |
| Create Simple Transform Jiggle | Delays the animation of the selected transforms by the Delay value. |
| Create Advanced Transform Jiggle | Creates a Transform Jiggle with the Overlap, Settle, and Bounces from Advanced Jiggle Settings. |
| Convert Simple <--> Advanced | Converts the Transform Jiggles selected in the channel box between Simple and Advanced. New Advanced ones get the values from Advanced Jiggle Settings. The existing bake is reused. |
| Re-Evaluate | Re-bakes the Transform Jiggles selected in the channel box from the current animation. Each keeps its own frame range. Their settings and keys are preserved, and Transform Jiggles that depend on them are re-evaluated too. |

## Attributes

| Attribute | Description |
| --- | --- |
| Transform Jiggle 1 (Smpl) | Blends the Transform Jiggle on and off, from 0 to 1. An Advanced one shows `(Adv)` instead. |
| Transform Jiggle 1 Delay | How many frames the animation is delayed. |
| Transform Jiggle 1 Translate | How much of the delayed translation is used, from 0 to 1. |
| Transform Jiggle 1 Rotate | How much of the delayed rotation is used, from 0 to 1. |
| Transform Jiggle 1 Min X to Transform Jiggle 1 Max Z | The translate limits, if added. See [Translate Limits](#translate-limits). |

The long names are `transformJiggle_1`, `transformJiggle_1_delay`, `transformJiggle_1_translate`, `transformJiggle_1_rotate`, and `transformJiggle_1_minX` to `transformJiggle_1_maxZ`, for both Simple and Advanced. Converting only changes the `(Smpl)` or `(Adv)` in the nice name. A Name replaces the number, IE: `transformJiggle_tail`.

## Common Jiggle Settings

These apply to both Simple and Advanced Transform Jiggles.

| Control | Description |
| --- | --- |
| Delay | How many frames new Transform Jiggles delay the animation. The default is 1. It can be changed later with the Delay attribute. |
| Hide Data | Hides the Transform Jiggle's data nodes from the outliner and the channel box's inputs. |
| Add Translate Limits | Adds Min and Max translate limit attributes to the Transform Jiggles selected in the channel box. |
| Remove Translate Limits | Removes the translate limit attributes, and their keys, from the Transform Jiggles selected in the channel box. |
| Default Translate Limit | The starting value of new translate limits, as plus or minus this amount. The default is 100. |
| Add Translate Limits On Create | Adds translate limits to new Transform Jiggles, set to the Default Translate Limit. |

### Translate Limits

Translate limits determine how far the transform can move from where it would be without the Transform Jiggle, in its parent's space. Each axis gets a Min and a Max attribute. They are live, so they can be adjusted or keyed without a Re-Evaluate.

## Advanced Jiggle Settings

These apply to Advanced Transform Jiggles only.

| Control | Description |
| --- | --- |
| Overlap | Smooths the motion out over this many extra frames, so it drags behind and eases into stops. 0 is off. |
| Settle | Adds spring motion that swings past and settles to a stop over about this many frames. 0 is off. The default is 12. |
| Bounces | How many times Settle swings back and forth before it stops. 0 settles without swinging past. The default is 2. |
| Re-Eval Overlap, Re-Eval Settle, Re-Eval Bounces | Applies that field's value to the Advanced Transform Jiggles selected in the channel box. The existing bake is reused. Simple Transform Jiggles are skipped. |

Settle only reacts to changes in speed, so steady motion doesn't drag behind.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that are baked. See [Common Controls](AnimPolish-Basic-Use#common-controls). Outside the range, the transform holds the first or last baked pose. |
| Blend Start/End | Eases the Transform Jiggle in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. |
| Update Blend Keys | Applies Blend Start/End to the Transform Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Transform Jiggles selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The eyedropper next to Frame Range loads the frame range of the Transform Jiggle selected in the channel box. Re-Evaluate always uses each one's saved frame range, unless a range is shift-selected on the timeline. See [Frame Ranges On Re-Evaluate](AnimPolish-Basic-Use#frame-ranges-on-re-evaluate).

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

The transform's world space motion is baked onto a hidden duplicate, named like `tail_ctrl_1_TJgl`, in `anipol_transformJiggle_Grp`. The duplicate plays that motion back late by the Delay value, and the transform follows it through a blendMatrix on its Offset Parent Matrix. The transform's own channels and keys are not changed. The main attribute drives the blendMatrix's envelope.

Since the motion is baked, a Transform Jiggle doesn't update when the animation changes. That's what Re-Evaluate is for.

## Extra Tips

- Delete a Transform Jiggle with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. On a Sticky Mod, this only deletes the Transform Jiggle.
- Multiple Transform Jiggles can be stacked on one transform.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, so bake a Transform Jiggle to the channels before a [Cache Pipeline](AnimPolish-Cache-Pipeline) export.
