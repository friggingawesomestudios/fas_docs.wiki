<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Modes](#modes)
  - [Re-Evaluate Parameters Conflict](#re-evaluate-parameters-conflict)
- [Attributes](#attributes)
- [Parameters](#parameters)
- [Advanced Parameters](#advanced-parameters)
- [Translate Limits](#translate-limits)
- [Frame Range](#frame-range)
- [Naming](#naming)
- [What Can't Be Jiggled](#what-cant-be-jiggled)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Delays the animation of a transform, such as a Sticky Mod or a control, so it lags behind its own motion. Advanced Transform Jiggles also add drag and settle, so the transform trails behind, swings past, and settles to a stop. Works well on Sticky Mods for bellies and cheeks, or on controls for antennae and ears. It runs on transforms, not meshes, and each Transform Jiggle adds keyable attributes to the transform.

## Basic Use

1. Choose **Simple** or **Advanced** at the top of the section.
2. Select one or more transforms, like Sticky Mods or controls.
3. Set the Delay and the Frame Range, plus Strength, Settle, and Bounces for Advanced, then press **Create Simple Transform Jiggle** or **Create Advanced Transform Jiggle**. The button's label follows the choice.
4. Adjust or key the Transform Jiggle's attributes in the channel box.

Multiple transforms can be jiggled at once. If one of them moves another, such as the controls down a tail, the drivers are baked first, so each control's overlap builds on the ones above it. A smaller Delay, like 0.3 to 0.5, usually looks better on a chain.

## Modes

| Mode | Description |
| --- | --- |
| Simple | Only delays the animation. The transform plays its own animation a few frames late. |
| Advanced | Also drags behind, swings past, and settles to a stop, from the Strength, Settle, Bounces, Drag, and Subdue Motion in [Advanced Parameters](#advanced-parameters). |

| Control | Description |
| --- | --- |
| Create Simple Transform Jiggle / Create Advanced Transform Jiggle | Delays the animation of the selected transforms by the Delay value, as a Simple or Advanced Transform Jiggle. Advanced ones also get the Advanced parameters. |
| Convert Simple <--> Advanced | Converts the Transform Jiggles selected in the channel box between Simple and Advanced. New Advanced ones get the current Advanced parameters. The existing bake is reused, and Transform Jiggles that depend on them are baked again. |
| Re-Bake + Re-Eval | Bakes the Transform Jiggles selected in the channel box again from the current animation, such as after the animation of the transform or its parents changes. In Advanced mode, Advanced ones also get the current Advanced parameters. In Simple mode, each keeps its own. Keys and frame ranges are preserved, and Transform Jiggles that depend on them are baked again too. |
| Re-Eval | Updates the Advanced Transform Jiggles selected in the channel box with the current Advanced parameters, without baking the animation again. Simple ones are skipped, and Transform Jiggles that depend on them are baked again. Only shows in Advanced mode. |

With nothing selected in the channel box, these run on the selected object's only Transform Jiggle. With multiple Transform Jiggles on it, select the ones to update in the channel box.

### Re-Evaluate Parameters Conflict

In Advanced mode, when the Advanced parameters in the UI don't match the ones a selected Advanced Transform Jiggle was made with, Re-Bake + Re-Eval and Re-Eval ask which to use. **Re-Eval From Deformer Parameters** keeps each one's own parameters, and loads the first one's into the UI. **Re-Eval From UI Parameters** gives them all the parameters in the UI. Strength, Settle, Bounces, Drag, and Subdue Motion are compared.

## Attributes

| Attribute | Description |
| --- | --- |
| Transform Jiggle 1 (Smpl) | Blends the Transform Jiggle on and off, from 0 to 1. An Advanced one shows ‘(Adv)’ instead. |
| Transform Jiggle 1 Delay | How many frames the animation is delayed. |
| Transform Jiggle 1 Translate | How much of the delayed translation is used, from 0 to 1. |
| Transform Jiggle 1 Rotate | How much of the delayed rotation is used, from 0 to 1. |
| Transform Jiggle 1 Min X to Transform Jiggle 1 Max Z | The translate limits, if added. See [Translate Limits](#translate-limits). |

The long names are `transformJiggle_1`, `transformJiggle_1_delay`, `transformJiggle_1_translate`, `transformJiggle_1_rotate`, and `transformJiggle_1_minX` to `transformJiggle_1_maxZ`, for both Simple and Advanced. Converting only changes the ‘(Smpl)’ or ‘(Adv)’ in the nice name. A Name replaces the number, so ‘tail’ makes ‘transformJiggle_tail’.

## Parameters

These apply to both Simple and Advanced Transform Jiggles.

| Control | Description |
| --- | --- |
| Delay | How many frames the transform's animation gets delayed. Change it later with the ‘transformJiggle_#_delay’ attribute. |
| Hide Data | Hides the data nodes of new Transform Jiggles in the channel box. The Common Button **Toggle Show/Hide Data** shows them again. |

## Advanced Parameters

These only show while Advanced is chosen, and only apply to Advanced Transform Jiggles. They're saved on each Transform Jiggle's duplicate, not as attributes on the transform, so change them with **Re-Eval**.

| Control | Description |
| --- | --- |
| Strength | The amount of added motion. 1 is the default size, 2 is twice as big, and 0 is off. It doesn't change Drag. |
| Settle | The time it takes for the motion to stop, in frames. It only changes the timing, not the size. 0 is off. |
| Bounces | The number of overshoots in the Settle time. 0 settles in without swinging past. |
| Drag | Smooths the motion out over this many extra frames, so it drags behind and eases into stops. 0 is off. |
| Subdue Motion | Blurs the motion over this many frames before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. Only works with Settle on. 0 is off. |

Settle only reacts to changes in speed, so steady motion doesn't drag behind. Keep Settle divided by Bounces at 4 frames or more, since swings closer together than that can flicker.

## Translate Limits

These work on both Simple and Advanced Transform Jiggles.

| Control | Description |
| --- | --- |
| Add Translate Limits | Adds Min and Max translate limit attributes to the Transform Jiggles selected in the channel box, which limit how far each one can move from its animated position. |
| Remove Translate Limits | Removes the translate limit attributes, and their keys, from the Transform Jiggles selected in the channel box. |
| Default Translate Limit | The starting value of new translate limits, as plus or minus this amount. |
| Add Translate Limits On Create | Gives new Transform Jiggles translate limits right away, set to the Default Translate Limit. |

Translate limits determine how far the transform can move from where it would be without the Transform Jiggle, in its parent's space. Each axis gets a Min and a Max attribute. They're live, so they can be adjusted or keyed without a Re-Eval.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get baked. See [Common Controls](AnimPolish-Basic-Use#common-controls). Outside the range, the transform holds the first or last baked pose. |
| Blend Start/End | Eases the Transform Jiggle in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. |
| Update Blend Keys | Updates the Blend Start/End keys on the Transform Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Transform Jiggles selected in the channel box to the Frame Range above. Frames outside it get dropped, and only new frames get evaluated from the animation. |

The Frame Range sub-toolbar's **Load Parameters From Selection** eyedropper loads the frame range and Blend Start/End saved on the selected Transform Jiggle. With Script Jobs on, this also happens when the selection changes. Re-Bake + Re-Eval always uses each one's saved frame range. With a range shift-selected on the time slider, creating, Re-Bake + Re-Eval, Update Cache From Frame Range, and **Set** ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Transform Jiggles with this instead of a number, so ‘tail’ makes ‘transformJiggle_tail’. Letters and numbers only. |
| Rename | Renames the Transform Jiggles selected in the channel box, and all associated nodes, to the Name. |
| Clear | Clears the Name field, so new Transform Jiggles are numbered. |

## What Can't Be Jiggled

- A constrained transform. Use its parent, or a group above it.
- A transform with a locked Offset Parent Matrix.
- A transform whose Offset Parent Matrix is connected in a referenced rig. Use a group or control above it.
- A transform whose channels don't add up to its world matrix, such as a joint with Segment Scale Compensate under a scaled parent.

## How It Works

The transform's world space motion is baked onto a hidden duplicate, named like `tail_ctrl_1_Tjgl`, in `anipol_transformJiggle_Grp`. The duplicate plays that motion back late by the Delay value, and the transform follows it through a blendMatrix on its Offset Parent Matrix. The transform's own channels and keys are not changed. The main attribute drives the blendMatrix's envelope.

Since the motion is baked, a Transform Jiggle doesn't update when the animation changes. That's what Re-Bake + Re-Eval is for.

## Extra Tips

- Convert, Re-Bake + Re-Eval, Re-Eval, Add and Remove Translate Limits, Update Blend Keys, Update Cache From Frame Range, and Rename run on the Transform Jiggle attributes selected in the channel box, or on a selected object's only Transform Jiggle when nothing is selected in the channel box.
- To delete a Transform Jiggle, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. On a Sticky Mod, this only deletes the Transform Jiggle.
- Multiple Transform Jiggles can be stacked on one transform.
- **Load Parameters From Selection** on the Transform Jiggle toolbar loads the Mode, Delay, Advanced parameters, and translate limits from the selected Transform Jiggle. The Frame Range and Naming sub-toolbars have their own.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, so bake a Transform Jiggle to the channels before a [Cache Pipeline](AnimPolish-Cache-Pipeline) export.
