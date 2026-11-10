
Assigns bright materials to objects, so you can easily spot where they interpenetrate.

## Basic Use

Select objects and click a color. The **/** button reassigns Maya's default material, `lambert1`.

| Option | Description |
| --- | --- |
| Lambert | A flat, matte material. |
| Blinn | A shiny material, which makes the shape easier to read. |
| Random Colors | Assigns each selected object a random color from the palette, excluding gray, black, and white, so neighboring objects are easy to tell apart. |

## Extra Tips

- The materials are named like `anipol_red_blinn_Mat` and are reused, so assigning the same color twice doesn't add more materials to the scene.
- The colors are converted to the scene's rendering space, so they look the same with any color management setup.
- The same palette is used for Sculpt's Sculpt Color, and for Cache Pipeline's Auto-Assign Random Colors Shader Mode, which also follows the Lambert or Blinn option here.
