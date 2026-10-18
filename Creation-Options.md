# Creation Options

The options under the Create and Add Geo buttons are used for **new** Sticky Mods. Most of them can be changed on the Sticky Mod in the channel box later.

| Option | What it does |
| --- | --- |
| Falloff Radius | Starting Falloff Radius. Change it in the channel box later. |
| Smooth Map | In multi-vertex mode, how many times the flooded weight map gets smoothed. Each pass averages every vertex with its neighbors. 0 leaves a hard edge. |
| Ctrl Style | Display Handle, Nurbs Box, Nurbs Sphere or Nurbs Diamond. Sets the Visualization Mode attribute, so it can be switched later. |
| Ctrl Scale | Size of the Nurbs Curve styles. Has no effect on the Display Handle. |
| Ctrl Color | Color of the Sticky Mod's ctrl. Default is Maya's usual yellow (color index 22), and the rest are set as RGB. **Update** recolors the selected Sticky Mods to the current Ctrl Color. |
| Offset Ctrl | Shows the offset circles on new Sticky Mods. |
| Axis | Shows the local axes of new Sticky Mods. |
| Force Display | Turns on Nurbs Curves in every visible viewport when a Sticky Mod is created, plus Handles if the Ctrl Style is Display Handle or Axis is on, so you can see it. |
| Create Layer | Makes the `stickyMods_LAY` display layer on creation if it doesn't exist, and adds `stickyMods_GRP` to it. |

The offset circles always use color index 29, so they stand apart from the ctrl. The layer's color is set to the Ctrl Color when it's first created, if that's an index color.
