<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Create, Convert, and Re-Eval](#create-convert-and-re-eval)
    - [Re-Evaluate Parameters Conflict](#re-evaluate-parameters-conflict)
  - [Parameters](#parameters)
  - [Advanced Parameters](#advanced-parameters)
  - [Translate Limits](#translate-limits)
  - [Attributes](#attributes)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [What Can't Be Jiggled](#what-cant-be-jiggled)
  - [How It Works](#how-it-works)
  - [Notes](#notes)
<!-- /contents -->

# Overview

Delay the animation of transforms, such as a Sticky Mod or a chain of controls, to create jiggle and overlapping action. Useful for antennae, tails, skirts, and strands of hair.

## Basic Use

1. Choose **Simple** or **Advanced**.
2. Select one or more transforms. For a chain, like a tail, select its 'root' first, then the rest of the chain in order.
3. Set the **Delay** and **Frame Range**, plus the **Rotation Style**, **Strength**, **Settle**, **Bounces**, and **Drag** for Advanced.
4. Press **Create Simple Whiplash** or **Create Advanced Whiplash**.

## Modes

**Simple Whiplash:** Only delays the animation.

**Advanced Whiplash:** Drags behind, swings past, and settles to a stop. With All Motion Drives Rotation, it swings away from all of its motion, like a car antenna.

## Extra Tips

- With Inherit Chain Motion From set to 'Root', each control down a chain gets another Delay, so the overlap builds toward the tip. 'Parent' builds the overlap up on each control down the chain, for a looser, whippier result. The envelope (Whiplash 1 in the channel box) blends it on from 0 to 1, and past 1 it delays each control down the chain even more (in 'Parent' mode, only past 1).
- A smaller Delay, like 0.3 to 0.5, usually looks better on a chain.
- Controls that aren't in a hierarchy can still jiggle as a chain. Turn on Always Emulate Hierarchy, then select them in chain order.
- Each Whiplash has Translate and Rotate attributes in the channel box, to lessen just its position or rotation. Ones with All Motion Drives Rotation, and Advanced ones below a chain's root in 'Root' mode, only rotate, so they have no Translate attribute.
- When you're happy with it, Bake Selected To Anim Curves under Utilities (wrench icon) keys the jiggle onto the controls and deletes it.
- Constrained transforms can't jiggle, so jiggle their parent control or a group above them instead.

# Technical Documentation

**API:** [Whiplash API](AnimPolish-API-Whiplash)

## Create, Convert, and Re-Eval

| Control | Description |
| --- | --- |
| Create Simple Whiplash / Create Advanced Whiplash | Delays the animation of the selected transforms by the Delay value, as a Simple or Advanced Whiplash. Advanced ones also get the Advanced parameters. |
| Convert Simple <--> Advanced | Converts the Whiplashes selected in the channel box between Simple and Advanced. New Advanced ones get the current Advanced parameters, and the existing bake is reused. |
| Re-Bake + Re-Eval | Bakes the Whiplashes selected in the channel box again from the current animation, such as after the animation of the transform or its parents changes. They also get the current UI parameters, like with Re-Eval. A root whose chain shares its attrs does the entire chain. |
| Re-Eval | Updates the Whiplashes selected in the channel box with the current UI parameters, without baking the animation again. That's Inherit Chain Motion From, Shared Chain Attrs On Roots, and Always Emulate Hierarchy, plus the Advanced parameters for Advanced ones. A new Inherit Chain Motion From bakes just those Whiplashes again. On a chain, it asks whether to Re-Eval the entire chain or just the selected control. A root whose chain shares its attrs always does the entire chain. |

Whiplashes that depend on the ones being updated, such as the controls further down a tail, are baked again too.

### Re-Evaluate Parameters Conflict

When the UI parameters don't match the ones a selected Whiplash was made with, Re-Bake + Re-Eval and Re-Eval ask which to use. **Re-Eval From Deformer Parameters** keeps each one's own, and **Re-Eval From UI Parameters** gives them all the parameters in the UI. Inherit Chain Motion From is compared, and so are Shared Chain Attrs On Roots and Always Emulate Hierarchy on chains. In Advanced mode, Strength, Settle, Bounces, Drag, Subdue Driver Motion, Subdue Driven Motion, Rotation Style, and Aim Axis are compared on Advanced ones too.

## Parameters

For both Simple and Advanced Whiplashes.

| Control | Description |
| --- | --- |
| Delay | How many frames the transform's animation gets delayed. Saved on the `whiplash_#_delay` attribute. |
| Hide Data | Hides the data nodes of new Whiplashes in the channel box. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |

## Advanced Parameters

These only show in Advanced mode. They're saved on each Whiplash's duplicate, not as attributes on the transform, so change them with **Re-Eval**.

| Control | Description |
| --- | --- |
| Strength | The amount of added motion. 1 is the default size, and 0 is off. It doesn't change Drag. |
| Settle | The time it takes for the motion to stop, in frames. 0 is off. |
| Bounces | The number of overshoots in the Settle time. 0 settles in without swinging past. Swings closer than 4 frames apart can flicker. |
| Drag | Smooths the motion out over this many extra frames, so it drags behind and eases into stops. 0 is off. |
| Subdue Driver Motion | Smooths the motion over this many frames before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. Only works with Settle on. 0 is off. |
| Subdue Driven Motion | Smooths the finished jiggle over this many frames, which softens all of its animation curves. It runs after Drag and Settle, so it softens both. 0 is off. |

## Translate Limits

For both Simple and Advanced Whiplashes.

| Control | Description |
| --- | --- |
| Add Translate Limits | Adds Min and Max translate limit attributes to the Whiplashes selected in the channel box, which limit how far each one can move from its animated position. |
| Remove Translate Limits | Removes the translate limit attributes, and their keys, from the Whiplashes selected in the channel box. |
| Default Translate Limit | The starting value of new translate limits, as plus or minus this amount. |
| Add Translate Limits On Create | Gives new Whiplashes translate limits, set to the Default Translate Limit. |

The limits work in the parent's space, with a Min and a Max attribute for each axis. They're live, so they can be changed or keyed without a Re-Eval.

## Attributes

| Attribute | Description |
| --- | --- |
| Whiplash 1 (Smpl) | The envelope. Blends the Whiplash on and off, from 0 to 1. Past 1, it delays each control down a chain even more (in 'Parent' mode, only past 1). An Advanced one shows ‘(Adv)’ instead. |
| Whiplash 1 Delay | How many frames the animation is delayed. |
| Whiplash 1 Translate | How much of the delayed translation is used, from 0 to 1. |
| Whiplash 1 Rotate | How much of the delayed rotation is used, from 0 to 1. |
| Whiplash 1 Min X to Whiplash 1 Max Z | The translate limits, if added. |

The long names are `whiplash_1`, `whiplash_1_delay`, `whiplash_1_translate`, `whiplash_1_rotate`, and `whiplash_1_minX` to `whiplash_1_maxZ`, for both types. Converting only changes the ‘(Smpl)’ or ‘(Adv)’ in the nice name.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get baked. Outside the range, the transform holds the first or last baked pose. See [Common Controls](AnimPolish-Basic-Use#common-controls). |
| Blend Start/End | Keys the Whiplash in and out over this many frames at the start and end of its range. 0 is off. |
| Update Blend Keys | Updates the Blend Start/End keys on the Whiplashes selected in the channel box. |
| Update Cache From Frame Range | Changes the Whiplashes selected in the channel box to the Frame Range above. Frames outside it get dropped, and only new frames get evaluated from the animation. |

The sub-toolbar's **Load Parameters From Selection** loads the frame range and Blend Start/End saved on the selected Whiplash. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges) for running on a range selected on the time slider.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Whiplashes with this instead of a number, so ‘tail’ makes ‘whiplash_tail’. Letters and numbers only. |
| Rename | Renames the Whiplashes selected in the channel box, and all associated nodes, to the Name. |

## What Can't Be Jiggled

- A constrained transform. Use its parent, or a group above it.
- A transform with a locked Offset Parent Matrix.
- A transform whose Offset Parent Matrix is connected in a referenced rig. Use a group or control above it.
- A transform whose channels don't add up to its world matrix, such as a joint with Segment Scale Compensate under a scaled parent.

## How It Works

The transform's world space motion is baked onto a hidden duplicate, named like `tail_ctrl_1_Whip`, in `anipol_whiplash_Grp`. The duplicate plays that motion back late by the Delay value, and the transform follows it through a blend matrix on its Offset Parent Matrix, so its own channels and keys are not changed. The main attribute drives the blend matrix's envelope.

## Notes

- To delete a Whiplash, select its attribute in the channel box and press the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon). On a Sticky Mod, this only deletes the Whiplash.
- Multiple Whiplashes can be stacked on one transform.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, so bake a Whiplash to the channels before a [Cache Flow](AnimPolish-Cache-Flow) export.
