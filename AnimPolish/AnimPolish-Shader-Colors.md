<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Assigns bright matte (Lambert) or shiny (Blinn) materials to meshes, so you can easily spot where they interpenetrate.

## Basic Use

1. Select some meshes.
2. Choose **Lambert** or **Blinn**.
3. Click a color. The **/** button assigns Maya's default material, `lambert1`, back.

| Control | Description |
| --- | --- |
| / (default gray) | Assigns Maya's default material (`lambert1`) back to the selected meshes. |
| Color buttons | Assign that color's material to the selected meshes, as a Lambert or Blinn, whichever is chosen. |
| Lambert | A flat, matte material. |
| Blinn | A shiny material with highlights, which makes the shape easier to read. |
| Random Colors | Gives each selected mesh a random color from the palette, leaving out Gray, Black, and White, so neighboring meshes are easy to tell apart. Uses Lambert or Blinn, whichever is chosen. |

## Extra Tips

- The materials are named like `anipol_red_blinn_Mat` and are reused, so assigning the same color twice doesn't add more materials to the scene.
- The colors are converted to the scene's rendering space, so they look the same with any color management setup.
- The same palette is used for Sculpt's Sculpt Color, and for Cache Pipeline's ‘Random Colors (Lambert)’ and ‘Random Colors (Blinn)’ Shader Modes.
