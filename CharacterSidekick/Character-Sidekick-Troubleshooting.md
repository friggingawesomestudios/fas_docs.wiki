<!-- contents -->
**Contents**

- [The menu says No Character Loaded](#the-menu-says-no-character-loaded)
- [A button works on the wrong character](#a-button-works-on-the-wrong-character)
- [The Selection or Appearance sections are empty](#the-selection-or-appearance-sections-are-empty)
- [FK To IK leaves the hand or foot spun around](#fk-to-ik-leaves-the-hand-or-foot-spun-around)
- [Customization handles don't show](#customization-handles-dont-show)
- [Textures don't show](#textures-dont-show)
- [Delete Unused Geo or Delete Unused Joints doesn't do anything](#delete-unused-geo-or-delete-unused-joints-doesnt-do-anything)
- [Contact](#contact)
<!-- /contents -->

## The menu says No Character Loaded

- Press **Refresh** if the character was added after the window opened.
- The character needs to be a fRigging Awesome rig, with its `METADATA` node.
- Only one character in the scene can be without a namespace. Reference the others, or import them with a namespace.
- Imports with an underscore in place of a namespace (IE: `ricardo_METADATA` instead of `ricardo:METADATA`) aren't supported. Reference the character, or import it with a proper namespace.

Warnings about the last two show in Maya's command line.

## A button works on the wrong character

With Auto-Update From Object Selection on, buttons use the character of the last selected object. Select a control on the character you want first, or turn it off and select the character from the menu.

Character Presets always use the character selected in the menu.

## The Selection or Appearance sections are empty

They're built for the loaded character. Load one from the menu, or press **Update From Object Selection** with one of its controls selected.

## FK To IK leaves the hand or foot spun around

Undo, turn on **FK To IK Flip Fix** in the IK/FK Matching section, and swap again.

## Customization handles don't show

Turn on **Show > Handles** in the viewport. If they still don't show, reopen the scene. This is a general Maya bug.

## Textures don't show

Press 6 in the viewport to show textures. If they still don't show, set your Maya project with **File > Set Project** to the folder with `sourceimages` and `workspace.mel`, then reopen the scene. Flat shaded rigs and the Mecha-Mechs don't use textures.

## Delete Unused Geo or Delete Unused Joints doesn't do anything

They can't be run on a referenced character. Press **Bake Reference To Scene** first.

## Contact

If something still isn't working, reach out on the [support page](https://www.friggingawesome.com/support).
