
These are for new Sticky Mods. Most of them can be changed in the channel box later.

| Option | Description |
| --- | --- |
| Falloff Radius | Falloff Radius for new Sticky Mods. You can change it in the channel box later. |
| Smooth Map | When you select multiple vertices, the map gets smoothed this many times. Each pass averages every vertex with its neighbors. 0 leaves a hard edge. |
| Ctrl Style | Creates new Sticky Mods as a Display Handle, Nurbs Box, Nurbs Sphere or Nurbs Diamond. Sets the Visualization Mode attribute, so you can change it in the channel box later. |
| Ctrl Scale | Size of the Control on new Sticky Mods if using a Nurbs style. Has no effect on the Display Handle. |
| Ctrl Color | The color new Sticky Mod Controls get. Default is Maya's usual yellow (color index 22), and the others are set as RGB. **Update** sets the Controls of the selected Sticky Mods to the Ctrl Color. |
| Offset Ctrl | Shows the offset circles on new Sticky Mods. |
| Axis | Shows the local axes of new Sticky Mods. |
| Force Display | Turns on Nurbs Curves in every visible viewport when you make one, so you can see it. Also turns on Handles if Ctrl Style is Display Handle or Axis is enabled. |
| Create Layer | Makes the `stickyMods_LAY` display layer on creation, if it doesn't exist, and adds `stickyMods_GRP` to it. |

The offset circles always use color index 29, so they stand out from the Control. When the layer is created, its color is set to the Ctrl Color, if it's an index color.
