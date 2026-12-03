<!-- contents -->
**Contents**

- [Selection](#selection)
- [General](#general)
- [IK/FK Matching](#ikfk-matching)
- [Space Switching](#space-switching)
- [Transfer Attributes > Transforms](#transfer-attributes--transforms)
- [More Anim Tools](#more-anim-tools)
<!-- /contents -->

The tools used most while animating. The buttons work on the character loaded in the menu at the top. See [Basic Use](Character-Sidekick-Basic-Use#loading-a-character).

## Selection

Buttons for every control set on the character, built from its `*_CTRL_SET` sets. See [Selection Modifiers](Character-Sidekick-Basic-Use#selection-modifiers) to add, toggle, or deselect.

| Control | Description |
| --- | --- |
| All Controls | Selects every control on the character. |
| Body | One button per body control set, such as the spine, neck, arms, hands, and legs. Left and right sides sit side by side. |
| Face | One button per face control set, such as the brows, eyes, lids, nose, and mouth. |
| Extra | Any other control sets the character has. |
| Master 01 / 02 / 03 | Selects that master control. |
| Options | Selects `options_CTRL`, which holds the rig's settings and customization options. |
| Colors | Selects `color_CTRL`, which holds the skin textures and shader colors. Only shows on characters that have one. |
| Customization Handles | Selects every customization handle (`*_CUST`). |
| Select Opposite | Selects the control on the opposite side of each selected control, IE: `R_arm_CTRL` for `L_arm_CTRL`. |

## General

| Control | Description |
| --- | --- |
| Reset Pose | Resets the selected controls to the character's default pose. |
| Copy Pose | Saves the keyable attribute values of the selected control to a file, for Paste Pose. Runs on 1 selected control, and works across Maya sessions. |
| Paste Pose | Sets the saved attribute values on the selected controls. Attributes a control doesn't have are skipped. |
| Local Mirror | Copies the pose of the selected left or right controls to the opposite side, with the translates flipped. For local space FK controls, such as limbs. |
| World Mirror | The same, with only Translate X flipped. For world space controls, such as IK hands and feet. |
| Face Mirror | The same, with nothing flipped. For controls that are already mirrored with a Scale X of -1, such as most face controls. |
| Show Sub Controls | Turns on the sub control visibility (`subVis`) of every control on the character. |
| Hide Sub Controls | Turns it off. |

The mirror buttons copy from the selected side to the opposite side, so select the side that's already posed. Locked attributes are skipped.

## IK/FK Matching

Two buttons for each arm, leg, and wing:

| Control | Description |
| --- | --- |
| Swap From IK To FK | Matches the FK controls to the current IK pose, then switches the limb to FK. |
| Swap From FK To IK | Matches the IK controls (the hand or ankle, and the elbow or knee) to the current FK pose, then switches the limb to IK. |
| FK To IK Flip Fix | If a right side FK To IK swap leaves the hand or foot spun around, undo, turn this on, and swap again. |

Matching only sets the current frame. Key the controls afterwards to hold the swap.

## Space Switching

Keeps a control in place while you change its space, such as switching a hand from following the chest to following the world.

1. Select a control and press **Copy World Space Transforms**.
2. Switch its space on the control.
3. Press **Paste World Space Transforms** to return it to the copied position.

Paste runs on multiple controls, so the same position can also be pasted onto other controls.

## Transfer Attributes > Transforms

Moves a pose made with the attributes on a hand or foot control onto the individual controls underneath, so they can be adjusted by hand.

- On a `*_hand_CTRL`: The finger attributes are set to 0, and the finger controls are posed to match.
- On a `*_leg_ankle_IK_CTRL`: The foot roll attributes are set to 0, and the ankle and toe IK controls are posed to match.

Select one or more of those controls and press **Transfer Attrs To Transforms**.

## More Anim Tools

Links to the other fRigging Awesome tools for animators: [Sticky Mod](Sticky-Mod), for soft mods that follow along with the skin, and [AnimPolish](AnimPolish-2), a collection of mesh deformation tools for polishing finished animation.
