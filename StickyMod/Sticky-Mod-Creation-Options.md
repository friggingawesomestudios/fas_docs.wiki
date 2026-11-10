
These are for new Sticky Mods. Falloff Radius and Smooth Map are only used when creating one. Everything below them can be applied to existing Sticky Mods with **Update Selected**.

| Option | Description |
| --- | --- |
| Falloff Radius | Falloff Radius for new Sticky Mods. Default is 4. You can change it in the channel box later, or scale the offset, which multiplies it. |
| Smooth Map | When you select multiple vertices, the map is smoothed this many times. Default is 3. Each pass averages every vertex with its neighbors. 0 leaves a hard edge. |
| Show Offset Sphere | Shows the offset circles on new Sticky Mods. Sets the Offset Sphere attribute. |
| Show Axis | Shows the local axes of new Sticky Mods. Sets the Local Rotation Axis attribute. |
| Force Display | Turns on Nurbs Curves in every visible viewport on creation, so the new Sticky Mod is visible. Also turns on Handles if Mod Style is Display Handle or Show Axis is enabled. |
| Create Layer | Makes the `stickyMods_Lay` display layer on creation, if it doesn't exist, and adds `stickyMods_Grp` to it. |
| Hide Data | Hides the Sticky Mod's softMod (`_Dfrm`) and helper nodes from the channel box and outliner. The **Toggle Show/Hide Data** common button at the top of the window shows or hides them again later. |
| Mod Color | The color of new Sticky Mod Controls. Default is Maya's usual yellow (color index 22), and the others are set as RGB. |
| Offset Color | The color of the offset circles on new Sticky Mods, set as RGB. Default is Light Blue. |
| Nurbs Scale | Size of the Nurbs Curve on new Sticky Mods. Has no effect on the Display Handle. |
| Mod Style | Creates new Sticky Mods as a Display Handle, or as a Nurbs Curve shaped like a cube, sphere, diamond, locator, square, arrow, dumbbell, or half dumbbell. The arrow and dumbbells point out from the surface, and the square lies flat on it. Visualization Mode in the channel box switches between the handle and the curve later. |

## Update Selected

Select one or more Sticky Mods and press **Update Selected** to apply Mod Color, Offset Color, Nurbs Scale, Mod Style, Show Offset Sphere, Show Axis, and Hide Data to them. Force Display and Create Layer work like they do on creation. Falloff Radius and Smooth Map are not applied.

- Selecting Display Handle preserves the Nurbs Curve's shape, so switching Visualization Mode back to Nurbs Curve shows the same one.
- The offset circles keep their own color, so they stand out from the Control.
- When the layer is created, its color is set to the Mod Color, if it's an index color.
