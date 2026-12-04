<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Standard Copy/Paste](#standard-copypaste)
  - [Multi-Object Copy/Paste](#multi-object-copypaste)
  - [Basic Math](#basic-math)
  - [Misc.](#misc)
  - [Paste Tween Window](#paste-tween-window)
  - [Attribute Math Tools Window](#attribute-math-tools-window)
<!-- /contents -->

# Overview

The **Attrs** menu in the AnimPolish menu bar copies, pastes, blends, zeroes, and does math on attribute values. If attributes are selected in the channel box, only those are used. The items are grouped under labeled dividers, and the menu can be torn off.

Copy and Paste work on any node, such as copying one Sticky Mod's attribute values onto other Sticky Mods. To copy a pose between two copies of the same rig, use Multi-Object Copy on one, then Multi-Object Paste **By Names** with the other's controls selected.

# Technical Documentation

**API:** [Attrs Menu API](AnimPolish-API-Utilities#attrs-menu)

- Copy and Multi-Object Copy save the values to `user_copyPasteAttrs.json` and `user_copyPasteAttrsMulti.json` in the User Data Folder (see [User Data](AnimPolish-Settings-and-Menus#user-data)), so they work across Maya sessions.
- With Auto Key on, attributes that already have keys get keyed, the same as Maya's Auto Key.
- AnimPolish's own cache tags and tool links, such as a Sticky Mod's vertex, are never copied or pasted.

## Standard Copy/Paste

| Item | Description |
| --- | --- |
| Copy | Copies the attribute values of the selected object (or only the attributes selected in the channel box) to a file in the User Data Folder, so Paste can put them on other objects. Runs on one selected object, and copies numbers, switches, and text. |
| Copy Keyable | Copies the keyable attribute values of the selected object (or only the attributes selected in the channel box), the same way as Copy. |
| Paste | Pastes the attributes saved with Copy onto the selected objects, or only the attributes selected in the channel box. Attributes an object doesn't have are skipped. |
| Paste Add | Adds the copied values to the current values on the selected objects, or only the attributes selected in the channel box. Only works on numerical attributes. |
| Paste Subtract | Subtracts the copied values from the current values on the selected objects, or only the attributes selected in the channel box. Only works on numerical attributes. |
| Paste Multiply | Multiplies the current values on the selected objects by the copied values, or only the attributes selected in the channel box. Only works on numerical attributes. |
| Paste Tween | Opens a slider that blends the selected objects from their current values toward the copied values. See [Paste Tween Window](#paste-tween-window). |

## Multi-Object Copy/Paste

| Item | Description |
| --- | --- |
| Multi-Object Copy | Saves the keyable attribute values of every selected object, or only the attributes selected in the channel box, so Multi-Object Paste can put them on other objects. |
| Multi-Object Paste | Pastes the attributes saved with Multi-Object Copy onto the selected objects, matched by the Multi-Object Paste Mode. If attributes are selected in the channel box, only those are pasted. |
| Multi-Object Paste Mode | How Multi-Object Paste matches the copied objects to the selection. Stored in Maya's prefs. |

**Multi-Object Paste Mode:**

- **By Names:** Pastes onto objects with the same names, ignoring namespaces, so it works across rigs. If objects are selected, only those get name-based pastes. With nothing selected, it pastes back onto the objects they came from.
- **By Selection Order:** Pastes the first copied object onto the first selected one, and so on.

## Basic Math

Switches, enums, and locked or connected attributes are skipped.

| Item | Description |
| --- | --- |
| Zero | Resets the keyable attributes on the selected objects to their default values. If attributes are selected in the channel box, only those are reset. |
| Invert | Multiplies the attributes selected in the channel box by -1. |
| Round | Rounds the attributes selected in the channel box to whole numbers. |
| Average | Sets the attributes selected in the channel box to their averages. With one object selected, its selected attributes average together, like evening out scale. With multiple objects selected, each attribute averages only with the same attribute on the other objects. |

## Misc.

| Item | Description |
| --- | --- |
| Attribute Math Tools | Opens a window that replaces, multiplies, divides, adds to, or subtracts from attribute values on the selected objects. See [Attribute Math Tools Window](#attribute-math-tools-window). |

## Paste Tween Window

Blends the selected objects from their current values toward the values saved with Copy. Works on the attributes selected in the channel box, or every copied numerical attribute. Copy a control's values on one frame, then use Paste Tween on another frame to ease toward that pose.

| Control | Description |
| --- | --- |
| % slider | How far to blend from the current values toward the copied ones. Type from -100 to 200 in the field to overshoot. |
| 0% to 100% | Sets the blend to this amount. |
| Close | Closes the window. |

Each drag of the slider is one undo, and keys only go on when you let go. Changing the selection, or changing the values some other way, starts a new blend from the new values.

## Attribute Math Tools Window

Changes the attributes selected in the channel box, or every keyable numerical attribute when none are selected, on the selected objects. The mode, Values, and Amounts are stored in Maya's prefs.

| Control | Description |
| --- | --- |
| Extra > Reset All Modes | Puts the Value and Amount of every mode back to their defaults: Replace 0, Multiply 2, Divide 2, Add 0.25, and Subtract 0.25, all at 100%. |
| Extra > Attrs menu items | The rest of the Extra menu repeats the Attrs menu items, like Zero, Invert, Round, and Average. They don't use the Value or Amount. |
| Mode | What Apply does with the Value. **Replace** sets the attributes to the Value, **Multiply** and **Divide** multiply or divide them by it, and **Add** and **Subtract** add or subtract it. Each mode remembers its own Value and Amount. |
| Value | The number the Mode uses. The reset button next to it puts the Value and Amount of the current mode back to its defaults. |
| Value buttons | Sets the Value to this number. |
| Amount | What percent of the result to apply, blending from the current values, from 0 to 200. **Default** sets Amount back to 100. |
| Apply | Does the math on the selected objects. Divide by 0 does nothing. |
