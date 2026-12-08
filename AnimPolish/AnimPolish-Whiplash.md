<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Create and Re-Eval](#create-and-re-eval)
    - [Re-Evaluate Parameters Conflict](#re-evaluate-parameters-conflict)
  - [Parameters](#parameters)
    - [Chains](#chains)
  - [Advanced Parameters](#advanced-parameters)
  - [Translate Limits](#translate-limits)
  - [Attributes](#attributes)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [List](#list)
  - [Utilities Menu](#utilities-menu)
  - [What Can't Be Jiggled](#what-cant-be-jiggled)
  - [How It Works](#how-it-works)
  - [Notes](#notes)
<!-- /contents -->

# Overview

Delay the animation of transforms, such as a Sticky Mod or a chain of controls, to create jiggle and overlapping action. Useful for antennae, tails, skirts, and strands of hair.

## Basic Use

1. Choose **Simple** or **Advanced**.
2. Select one or more transforms. For a chain, like a tail, select its ‘root’ first, then the rest of the chain in order.
3. Set the **Delay** and **Frame Range**, plus the **Rotation Style**, **Strength**, **Settle**, **Bounces**, and **Drag** for Advanced.
4. Press **Create Simple Whiplash** or **Create Advanced Whiplash**.

## Modes

**Simple Whiplash:** Only delays the animation.

**Advanced Whiplash:** Drags behind, swings past, and settles to a stop. With All Motion Drives Rotation, it swings away from all of its motion, like a car antenna.

## Extra Tips

- With **Inherit Chain Motion From** set to ‘Root’, each control down a chain gets another Delay, so the overlap builds toward the tip. ‘Parent’ builds the overlap up on each control down the chain, for a looser, whippier result. The envelope (Whiplash 1 in the channel box) blends it on from 0 to 1, and past 1 it delays each control down the chain even more (in 'Parent' mode, only past 1).
- A smaller Delay, like 0.3 to 0.5, usually looks better on a chain.
- Controls that aren't in a hierarchy can still jiggle as a chain. Turn on **Always Emulate Hierarchy**, then select them in chain order.
- Each Whiplash has Translate and Rotate attributes in the channel box, to lessen just its position or rotation. Ones with All Motion Drives Rotation, and Advanced ones below a chain's root in 'Root' mode, only rotate, so they have no Translate or Rotate attribute.
- When you're happy with it, **Bake Selected To Anim Curves** under Utilities (wrench icon) keys the jiggle onto the controls and deletes it.
- Constrained transforms can't jiggle, so jiggle their parent control or a group above them instead.

# Technical Documentation

**API:** [Whiplash API](AnimPolish-API-Whiplash)

Whiplash is on the Deformers tab, between Blubber and Flutter.

## Create and Re-Eval

| Control | Description |
| --- | --- |
| Create Simple Whiplash / Create Advanced Whiplash | Delays the animation of the selected transforms by the Delay value, as a Simple or Advanced Whiplash. Key the ‘whiplash_#’ attribute to blend it on and off. With multiple selected, the first is the chain's ‘root’ (see [Chains](#chains)). |
| Re-Bake + Re-Eval | Bakes the Whiplashes selected in the channel box again from the current animation, such as after the animation of the transform or its parents changes. They also get the current UI parameters, like with Re-Eval. A root whose chain shares its attrs does the entire chain. |
| Re-Eval | Updates the Whiplashes selected in the channel box with the current UI parameters, without baking the animation again. That's Inherit Chain Motion From, Shared Chain Attrs On Roots, and Always Emulate Hierarchy, plus the Advanced parameters, Rotation Style, and Aim Axis for Advanced ones. Delay, Translate, and Rotate are live attributes, so Re-Eval never changes them. |

- A new Inherit Chain Motion From bakes just those Whiplashes again.
- On a chain, Re-Eval asks whether to Re-Eval the entire chain or just the selected control. A root whose chain shares its attrs, or any control under it, always does the entire chain.
- Whiplashes stacked on top of an updated one, on the same transform, are baked again too, since they were baked with it.
- In Simple mode, the only UI parameters either button applies are the chain parameters. The Advanced parameters only go on when Advanced is chosen.

### Re-Evaluate Parameters Conflict

When the UI parameters don't match the ones a selected Whiplash was made with, Re-Bake + Re-Eval and Re-Eval ask which to use. **Re-Eval From Node Parameters** keeps each one's own, and **Re-Eval From UI Parameters** gives them all the parameters in the UI. Inherit Chain Motion From is compared, and so are Shared Chain Attrs On Roots and Always Emulate Hierarchy on chains. In Advanced mode, Strength, Settle, Bounces, Drag, both Subdue fields, and Rotation Style are compared on Advanced ones too, plus Aim Axis with All Motion Drives Rotation.

## Parameters

For both Simple and Advanced Whiplashes.

| Control | Description |
| --- | --- |
| Delay | How many frames the transform's animation gets delayed. On a chain in ‘Root’ mode, each control down the chain gets delayed once more. Saved on the `whiplash_#_delay` attribute. |
| Hide Data | Hides the data nodes of new Whiplashes in the channel box. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Shared Chain Attrs On Roots | When creating a Whiplash on a chain of transforms in one go, only the chain's ‘root’ keeps its attributes in the channel box, and they drive the attributes of the rest of the chain. Only the root stays selected after creating. |
| Always Emulate Hierarchy | When creating a Whiplash on a chain of transforms in one go, controls that aren't in a hierarchy, or driven by each other through the rig, follow the one selected before them, as if they were parented to it. Otherwise, they jiggle separately. |
| Inherit Chain Motion From | When creating a Whiplash on a chain of transforms in one go, this determines whether the inherited motion is based on its direct parent (exponential motion), or the root transform (consistent motion). ‘Root’ is the default. |
| Translate | Jiggles the position of new Whiplashes. Off sets their `whiplash_#_translate` attribute to 0. |
| Rotate | Jiggles the rotation of new Whiplashes. Off sets their `whiplash_#_rotate` attribute to 0. Whiplashes with no Translate attribute have no Rotate attribute either, since the main attribute does the same job. |

With All Motion Drives Rotation, Translate is turned off and Rotate on, and both are greyed out. Your own values come back when you pick the other Rotation Style.

### Chains

Selecting multiple transforms makes a chain. The first selected is the ‘root’, and it doesn't have to be above the others in the hierarchy. Each control's link in the chain is the closest chain control above it in the hierarchy, or else one that drives it through the rig, or else, with Always Emulate Hierarchy on, the one selected before it.

- The root and links are saved on each Whiplash's duplicate (`whiplashRoot`, `whiplashChainParent`, and `whiplashChainIndex`), so the chain can be changed later with **Re-Assign Chain From Selection**.
- Each Whiplash bakes with the Whiplashes on other transforms turned off, so a chain's springs don't build on each other. ‘Parent’ mode rides along with each control's live link, so the lag adds up down the chain. ‘Root’ mode rides along with what carries the root, so every link lags by the same rules.
- A control with no animation of its own, in a chain that isn't a hierarchy, gets a `<control>_<#>_Whip_Follow_Mult` node, so it moves with its link like a child would.

## Advanced Parameters

These only show in Advanced mode. They're saved on each Whiplash's duplicate, not as attributes on the transform, so change them with **Re-Eval**.

| Control | Description |
| --- | --- |
| Rotation Style | How new Whiplashes rotate. **All Motion Drives Rotation** swings the transform away from all of its motion, like a car antenna, along its Aim Axis. It only rotates, so it has no Translate or Rotate attribute. **Only Rotation Drives Rotation** delays the transform's own rotation, and its position with Translate on. Simple Whiplashes always use Only Rotation Drives Rotation. |
| Aim Axis | The axis that points down the transform for All Motion Drives Rotation, like down the length of an antenna: ‘Auto’, ‘X+’, ‘X-’, ‘Y+’, ‘Y-’, ‘Z+’, or ‘Z-’. ‘Auto’ aims each transform in a chain at the next one, so creating on a single transform needs an axis picked. |
| Strength | The amount of added motion. 1 is the default size, and 0 is off. It doesn't change Drag. |
| Settle | The time it takes for the motion to stop, in frames. 0 is off. |
| Bounces | The number of overshoots in the Settle time. 0 settles in without swinging past. Swings closer than 4 frames apart can flicker. |
| Drag | Smooths the motion out over this many extra frames, so it drags behind and eases into stops. 0 is off. |
| Subdue Driver Motion | Smooths the motion over this many frames before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. Only works with Settle on. 0 is off. |
| Subdue Driven Motion | Smooths the finished jiggle over this many frames, which softens all of its animation curves. It runs after Drag and Settle, so it softens both. 0 is off. |

## Translate Limits

For both Simple and Advanced Whiplashes. Greyed out with All Motion Drives Rotation, since those Whiplashes only rotate.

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
| Whiplash 1 Translate | How much of the delayed translation is used, from 0 to 1. Whiplashes with All Motion Drives Rotation, and Advanced ones below a chain's root in ‘Root’ mode, don't have it. |
| Whiplash 1 Rotate | How much of the delayed rotation is used, from 0 to 1. |
| Whiplash 1 Min X to Whiplash 1 Max Z | The translate limits, if added. |

- The long names are `whiplash_1`, `whiplash_1_delay`, `whiplash_1_translate`, `whiplash_1_rotate`, and `whiplash_1_minX` to `whiplash_1_maxZ`, for both types. Converting only changes the ‘(Smpl)’ or ‘(Adv)’ in the nice name.
- Each control's delay is Delay x (1 + stagger x its depth in the chain). The stagger is the envelope in ‘Root’ mode, or the envelope minus 1 in ‘Parent’ mode, and never below 0. The depth is saved as `whiplashDepth` on the duplicate.
- With Shared Chain Attrs On Roots, the rest of the chain's attributes are connected from the root's and hidden from the channel box.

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

## List

Lists every transform with a Whiplash in the scene, with each chain grouped under its ‘root’.

| Control | Description |
| --- | --- |
| Refresh List | Updates the list. |
| Filter | Only shows rows with this text in them. The Clear button clears the Filter field. |
| List | Click a transform to select it. Stacked Whiplashes share one row, like ‘tail (2 Whiplashes)’. |
| Add Children To Selection | In the list's right-click menu. Adds the chain transforms under the selected rows to the selection, in chain order. For a ‘root’, that’s its whole chain. |
| Jump To Selected | Refreshes the list and scrolls to the selected transforms. |
| List Chain Children | Shows each chain’s transforms under its ‘root’, indented by their place in the chain. Otherwise, only ‘roots’ and transforms not in a chain are listed. |
| Use Control Names | Names rows after their transforms. Otherwise, rows show each Whiplash's channel box name, such as ‘Whiplash 1 (Adv)’. |
| List Height | How tall the Whiplash List is. |

Whiplashes also have their own Whiplashes part in [Searchlight](AnimPolish-Searchlight).

## Utilities Menu

Open it with the wrench icon on the Whiplash toolbar, or at the top of the toolbar's right-click menu.

| Item | Description |
| --- | --- |
| Convert Simple <--> Advanced | Converts the Whiplashes selected in the channel box between Simple and Advanced. The existing bake is reused, new Advanced ones get the current Advanced parameters, and new Simple ones switch to Only Rotation Drives Rotation. |
| Bake Selected To Anim Curves | Bakes the Whiplashes selected in the channel box into the animation curves of their transforms, then deletes them. Whiplashes under a selected one on the same transform get baked in too. |
| Re-Assign Chain From Selection | Makes the first selected transform the ‘root’ of the Whiplashes on the rest of the selection, like when they're created together in one go. The ones set to inherit motion from the ‘root’ get re-baked. |
| Select Chain From Selection | Selects the whole chain the selected transforms are part of, starting with its ‘root’, in the order the chain was created or re-assigned in. |

Bake Selected To Anim Curves asks for Linear or Spline key tangents. It keys only the channels that change, over the Whiplash's frame range, and replaces any keys already in that range. A transform with a locked channel, or one driven by something other than animation curves, is skipped if that channel needs keys.

## What Can't Be Jiggled

- A constrained transform. Use its parent, or a group above it.
- A transform whose channels don't add up to its world matrix, such as a joint with Segment Scale Compensate under a scaled parent.

A transform whose Offset Parent Matrix is locked, or connected in a referenced rig, can't take a live Whiplash. Creating on one opens the **Whiplash Issue** dialog, where **Bake Anim To Controls** makes the Whiplash on a temporary stand-in, bakes it onto the control's animation curves, and deletes the stand-in.

## How It Works

The transform's world space motion is baked onto a hidden duplicate, named like `tail_ctrl_1_Whip`, in `anipol_whiplash_Grp`. The duplicate plays that motion back late by the Delay value, and the transform follows it through a blend matrix (`tail_ctrl_1_Whip_Blend`) on its Offset Parent Matrix, so its own channels and keys are not changed. The main attribute drives the blend matrix's envelope.

The parameters, frame range, baked motion, Rotation Style, Aim Axis, and chain links are saved as attributes on the duplicate.

## Notes

- To delete a Whiplash, select its attribute in the channel box and press the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon). On a Sticky Mod, this only deletes the Whiplash. Deleting a root whose chain shares its attrs asks whether to delete the entire chain's Whiplashes or just the root's.
- Multiple Whiplashes can be stacked on one transform.
- The Common Button, **Duplicate Deformer/s**, copies a Whiplash with its type, Inherit Chain Motion From, and root.
- Alembic doesn't store motion from an Offset Parent Matrix below the top of the hierarchy, so bake a Whiplash to the channels before a [Cache Flow](AnimPolish-Cache-Flow) export.
