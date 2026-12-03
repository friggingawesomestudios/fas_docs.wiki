
These are the UI parameters for new Sticky Mods. Falloff Radius and Smooth Map are only used when making a Sticky Mod. Everything below them can be given to existing Sticky Mods with **Update Selected**.

| Parameter | Description |
| --- | --- |
| Falloff Radius | Falloff Radius for new Sticky Mods. Default is 4. You can change it in the channel box later, or scale the offset sphere, which multiplies it. |
| Smooth Map | When you select multiple vertices, the map gets smoothed this many times. Default is 3. Each pass averages every vertex with its neighbors, and 0 leaves a hard edge. |
| Mod Color | The color of new Sticky Mod controls. Default is Maya's usual yellow (color index 22), and the others are set as RGB. |
| Offset Color | The color of new Sticky Mod offset controls, set as RGB. Default is ‘Light Blue’. |
| Mod Style | Creates new Sticky Mods as a Display Handle, or as a Nurbs Curve shaped like a cube, sphere, diamond, locator, square, arrow, dumbbell, or half dumbbell. The arrow and dumbbells point out from the surface, and the square lies flat on it. Visualization Mode in the channel box switches between the handle and the curve later. |
| Nurbs Scale | Size of the Nurbs Curve on new Sticky Mods. Has no effect on the Display Handle. |
| Show Offset Sphere | Shows the offset sphere (the three circles) on new Sticky Mods. Sets the Offset Sphere attribute. |
| Show Axis | Shows the local axes of new Sticky Mods. Sets the Local Rotation Axis attribute. |
| Force Display | Turns on Nurbs Curves in every visible viewport when you make one, so you can see it. Also turns on Handles if Mod Style is Display Handle or Show Axis is on. |
| Create Layer | Makes the `stickyMods_Lay` display layer on creation, if it's not there yet, and adds `stickyMods_Grp` to it. |
| Hide Data | Hides the Sticky Mod's softMod (`_Dfrm`) and helper nodes from the channel box on creation. The Common Button **Toggle Show/Hide Data** shows or hides them again later. |

## Update Selected

Select one or more Sticky Mods and press **Update Selected** to apply Mod Color, Offset Color, Mod Style, Nurbs Scale, Show Offset Sphere, Show Axis, and Hide Data to them. Force Display and Create Layer work like they do on creation. Falloff Radius and Smooth Map are not applied.

- Selecting Display Handle preserves the Nurbs Curve's shape, so switching Visualization Mode back to Nurbs Curve shows the same one.
- The offset sphere keeps its own color, so it stands out from the control.
- When the layer is created, its color is set to the Mod Color, if it's an index color.

In AnimPolish, the toolbar's **Load Parameters From Selection** eyedropper does the opposite, filling these fields from a selected Sticky Mod.
