<!-- contents -->
**Contents**

- [General](#general)
- [Appearance](#appearance)
  - [Character Presets](#character-presets)
  - [Shader Selection](#shader-selection)
<!-- /contents -->

Tools for customizing the character's look, proportions, and outfits.

## General

| Control | Description |
| --- | --- |
| Select Options Control | Selects `options_CTRL`, which has the character's proportion, outfit, and display options. |
| Select Color Control | Selects `color_CTRL`, which has the skin textures, plus hue, saturation, and brightness for every shader. |
| Select Customization Handles | Selects every customization handle (`*_CUST`). These adjust face and body parts by hand, without affecting the animation controls. |
| Fix Camera Clipping | Sets the Near Clip Plane of the active viewport's camera to 5, to stop the geo from flickering. Click in the viewport first. |

The same modifier keys work here as in the Selection section. See [Selection Modifiers](Character-Sidekick-Basic-Use#selection-modifiers).

Customization handles are only visible with **Show > Handles** on in the viewport. If they still don't show, reopen the scene.

## Appearance

Built for the loaded character, so it only shows what that character has.

### Character Presets

One button per preset look, such as `Black Business` or `Tan Female Teen`. Each preset sets the attributes on `options_CTRL`, `color_CTRL`, and the customization handles. Start from the closest preset, then adjust from there.

Presets are applied to the character selected in the menu at the top, even with Auto-Update From Object Selection on. Load the right character before pressing one.

The Mecha-Mechs have **Flat Shader Presets** instead, which set the shader colors, such as `Mech Red` or `Human Tan`.

### Shader Selection

One button per shader on the character (`*_SHD`). Each one selects that shader and opens the Attribute Editor, to change its color or settings.

Characters with both textured and flat shaders get two lists: **Textured Shader Selection** and **Flat Shader Selection**.
