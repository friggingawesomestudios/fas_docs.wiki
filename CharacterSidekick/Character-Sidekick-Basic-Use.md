<!-- contents -->
**Contents**

- [Loading a Character](#loading-a-character)
- [Selection Modifiers](#selection-modifiers)
- [Button Colors](#button-colors)
- [Help](#help)
<!-- /contents -->

The Character Sidekick window has the character menu at the top, then four tabs: **Anim**, **Custom**, **Game**, and **Utils**. Each tab is made of sections that open and close. The header shows a picture of the loaded character.

## Loading a Character

The menu at the top lists every fRigging Awesome character in the scene, by asset name and namespace, IE: `ricardo (ricardo1)`. Select one to load it. The Selection, IK/FK Matching, and Appearance sections are rebuilt for that character, so they only show the buttons it has.

| Control | Description |
| --- | --- |
| Refresh | Refreshes the menu with any characters added to the scene since the window opened. |
| Update From Object Selection | Loads the character of the last selected object. |
| Auto-Update From Object Selection | When on (the default), every button loads the character of the last selected object first, so you can switch between characters without using the menu. |

Characters are found by the `METADATA` node each rig has. Reference them, or import them with a namespace. Only one character in the scene can be without a namespace.

## Selection Modifiers

The selection buttons work like clicking in the viewport:

| Click | Result |
| --- | --- |
| Click | Replaces the selection. |
| Ctrl + Click | Deselects. |
| Shift + Click | Toggles. |
| Ctrl + Shift + Click | Adds to the selection. |

## Button Colors

The button colors follow a loose logic. Green is the main feature of a section. Blue is a featured button used often in its section. Tan is a utility, or a one-time setup step. The left and right side buttons sit side by side.

## Help

- Hover over any button for its instructions. The same text shows in Maya's Help Line at the bottom of the window.
- **Help > FAQs + Docs + Contact** opens the fRigging Awesome support page.
- Messages and warnings show in Maya's command line, and longer reports print in the Script Editor.
