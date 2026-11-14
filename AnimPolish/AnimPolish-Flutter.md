Adds wind motion to meshes, such as for flags, leaves, banners, and loose cloth. A Flutter system is a set of Maya's own nonlinear deformers (sine, bend, wave, flare, squash, and twist), driven by a panel of controls next to a bounds cube. It plays on its own from the scene time, with no baking, so it never needs to be re-evaluated.

## Basic Use

1. Enable the sections you want. Flutter, Flap, and Turbulence are on by default.
2. Select the meshes and press **Create Flutter System**.
3. Move, rotate, and scale the bounds cube around the area that should move. The bottom of the cube is the root, where the motion starts.
4. Select a section's control in the panel to change its values in the channel box, and rotate its arrows to change the direction.

All the meshes in a system share the same deformers, so they move together.

## The Bounds Cube and Panel

The **bounds cube** determines where the system reaches. It's fit to the meshes on creation. The deformers are sized by the cube's height, so stretching it wider or deeper doesn't stretch the waves.

The bottom of the cube is the root. Flutter X and Z, Flap, Squash, Flare, and Twist start at the root and build toward the top, so the root holds still. Flutter Y, Turbulence, and Ripple are centered in the cube instead. Rotate the cube so its bottom sits where the mesh is attached, such as along a flag's pole.

The **panel** sits next to the cube and scales with it. It has a row for each section: The section's control holds its attributes, and its arrows set the direction. Flutter has an X, Y, and Z arrow, one for each of its sine deformers. The other sections have one arrow each.

Each system has one envelope attribute that turns the whole system down, from 0 to 1. It lives on the bounds cube, with proxies on the panel and on every mesh in the system, so it can be keyed from any of them. It's named after the system: `flutter1` shows as `Flutter1`, and a system named `tree` gets `tree_Flut`, shown as `Tree Flut`. Each section's own Envelope is multiplied by it.

Each section also gets an envelope and a scale attribute there, named after the system and the section, such as `Tree Flut Flap` and `Tree Flut Flap Scale`. The section envelope turns down every deformer in that section, on top of its control's Envelope. The section scale multiplies the Scale on the section's control. Both default to 1, and they come and go with their section.

## Sections

| Section | Description |
| --- | --- |
| Flutter | Quick ripples, such as for the loose edge of a flag or leaf. Three sine deformers, one per arrow. X and Z travel up from the root, and Y runs across the cube. |
| Flap | A slow, swinging back-and-forth motion, such as for a branch or banner swaying. Two bend deformers, vertical and horizontal. The horizontal one runs a quarter wave behind, so the tip moves in a loop instead of a line. |
| Turbulence | Uneven, gusty jitter so the wind doesn't look too regular. Three sine deformers at fixed angles, with sizes and speeds that don't line up, across the whole cube. |
| Ripple | Rings of ripples that spread out from the center of the cube, such as for a drumhead. A wave deformer. |
| Squash | Squashes and stretches the mesh along its length. A squash deformer. |
| Flare | Scales the mesh wider toward its tip, such as for a sail catching air. A flare deformer. |
| Twist | Twists the mesh along its length, such as for a spinning ribbon. A twist deformer. |

"Along its length" means up the cube, from the root to the top.

## Attributes

Every section control has an Envelope, from 0 to 1, and a Scale, plus the settings below. Most of them are passed straight through to Maya's nonlinear deformers, with the same names and limits.

| Section | Attributes |
| --- | --- |
| Flutter | Amplitude, Wavelength, Offset, Speed, Dropoff, Low Bound, High Bound |
| Flap | Manual Flap Vertical, Manual Flap Horizontal, Auto-Flap Vertical, Auto-Flap Horizontal, Auto-Flap Speed, Auto-Flap Offset, Low Bound, High Bound |
| Turbulence | Amplitude, Wavelength, Offset, Speed |
| Ripple | Amplitude, Wavelength, Dropoff, Dropoff Position, Min Radius, Max Radius, Offset, Speed |
| Squash | Manual Squash, Auto-Squash, Auto-Squash Speed, Auto-Squash Offset, Expand, Max Expand Pos, Start Smoothness, End Smoothness, Low Bound, High Bound |
| Flare | Manual Flare X, Manual Flare Z, Auto-Flare X, Auto-Flare Z, Auto-Flare Speed, Auto-Flare Offset, Start Flare X, Start Flare Z, Curve, Low Bound, High Bound |
| Twist | Manual Twist, Auto-Twist, Auto-Twist Speed, Auto-Twist Offset, Start Angle, Low Bound, High Bound |

- **Scale:** Scales the section's hidden deformer handles, not its control. They scale from the root, or from the middle of the cube for Flutter Y, Turbulence, and Ripple, so the waves, bends, and bounds all grow with it. Defaults to 1.
- **Speed and Offset:** Speed determines how fast the waves travel on their own, and Offset shifts them.
- **Manual and Auto:** Manual is a steady value you key yourself. Auto plays on its own around it, back and forth, at the Auto Speed. Auto Offset shifts where it starts.
- **Flutter's arrows:** Each of the X, Y, and Z arrows has its own copy of Flutter's attributes, which multiply the values on the Flutter control. They default to 1. Use them to set one sine apart from the others. Y starts at an Amplitude of 0.25, and has no Dropoff or bounds, since it runs across the cube.

## Controls

| Control | Description |
| --- | --- |
| Create Flutter System | Creates a Flutter system on the selected meshes, with the enabled sections. |
| Add Geo | Adds the selected meshes to the selected Flutter system. They get all of its deformers, and proxies of its envelope and section attributes. |
| Remove Geo | Removes the selected meshes from the selected Flutter system. A system can't be left with no meshes, so use the **Delete Deformer/s** common button to delete it instead. |
| Update System | Adds or removes sections on the selected Flutter system to match the enabled ones, and sets its Text Color. Removed sections' values and keys are preserved, and come back if the section is added again. |
| Sections | The sections that Create Flutter System and Update System build. See [Sections](#sections). |
| Text Color | The color of the labels in the panel, 'White' or 'Black'. Used by Create Flutter System and Update System. |
| Hide Data | Hides the deformers and math nodes of new systems from the channel box. They can still be found in the Node Editor. |
| Load Settings From Selected | Enables the sections the selected Flutter system has, and sets Text Color to match it. |
| Reset Settings | Sets the sections, Text Color, Hide Data, and Name back to their defaults. |

### The Selected Flutter System

The buttons that run on a system find it from the selection: Any of its controls, the bounds cube, the panel, or a mesh it deforms. Rename and the constraint buttons need one of the system's own nodes, not a mesh. If the scene only has one Flutter system, it's used with nothing selected.

## Flutter Utilities

| Control | Description |
| --- | --- |
| Constrain To | The object Create Constraint constrains the selected system to. **Load** puts the selected object in the field, and **Clear** empties it. |
| Constraint Type | The type of constraint Create Constraint makes: 'Parent', 'Point', or 'Orient'. |
| Maintain Offset | Keeps the system where it is when it gets constrained. If disabled, it snaps to the Constrain To object. |
| Create Constraint | Constrains the selected Flutter system to the Constrain To object, such as a flag to its pole. Replaces any constraint it already has. |
| Delete Constraint | Deletes the selected Flutter system's constraint. The system stays where it is on the current frame. |
| Reset Selected Values | Resets the selected Flutter controls to their default values on the current frame, and their arrows to no rotation. If attributes are selected in the channel box, only those are reset. |
| Copy Current Weight Map To All Maps | Copies the Flutter map you're painting onto every other map in the same system, so all the features in the Flutter system deform the same areas. Requires painting one of the system's maps. |
| Rebuild Flutter | Rebuilds the selected Flutter system from scratch, keeping its values, keys, placement, constraint, painted maps, and spot in each mesh's deformer stack. Use it to give older systems new Flutter features. |

The constraint goes on the system's top group, `<name>_grp_Flut`, so the cube, the panel, and the hidden deformer handles move together.

Reset Selected Values works like changing the values by hand: Keyed values get a key if Auto Key is on, and locked, muted, or otherwise connected values are skipped. With the envelope or section attributes selected in the channel box, they're set back to 1. Selecting the bounds cube alone doesn't reset anything.

## Naming

| Control | Description |
| --- | --- |
| Name | The name new systems start with, IE: `tree` makes nodes named like `tree_bounds_Flut`. If empty, they're named flutter1, flutter2, and so on. Letters, numbers, and underscores only. **Clear** empties the field. |
| Rename | Renames the selected Flutter system, all associated nodes, and its envelope and section attributes, to the text in Name. |

A name can't be one that would mix up nodes with another system's, such as `tree` next to an existing `tree_b`.

## Common Buttons and Other Tools

- **Delete Deformer/s:** With a section's control or arrow selected, deletes that section. Its values and keys are preserved, so enabling it again in Update System brings them back. With the panel, the bounds cube, or the envelope attribute selected, deletes the whole system. With a section's envelope or scale attribute selected in the channel box, deletes just that section. A selected mesh doesn't count, so deleting a Sculpt on a mesh with Flutter keeps the Flutter.
- **Toggle Mute Deformer/s:** Mutes or unmutes Flutter with the other AnimPolish deformers. A system's deformers are shared by all its meshes, so muting it on one mesh mutes it on all of them.
- **Toggle Show/Hide Data:** Shows or hides the system's data, the same as Hide Data.
- **Duplicate Deformer/s:** Copies the whole system, even with only one section's control selected. See [Duplicate Deformer/s](AnimPolish-Basic-Use#duplicate-deformers).
- **Select Deformer/s From Attribute**, in the **Select All Polished Meshes** common button's right-click menu: Selects the deformers of the selected Flutter controls. Each of Flutter's arrows selects its own sine, the envelope attribute selects every deformer in the system, and a section's envelope or scale attribute selects that section's deformers.
- [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights): Each system gets its own submenu. Flutter, Flap, and Turbulence each have one map that all of their deformers share, so painting Flap paints both of its bends. The other sections have one map each, such as Twist.
- [Deformer Overview](AnimPolish-Deformer-Overview): Lists each system under every mesh it deforms, with its maps in italics under it.
- [Bake-n-Blend](AnimPolish-Bake-n-Blend): Bakes Flutter meshes like any other. See [What Gets Removed](AnimPolish-Bake-n-Blend#what-gets-removed).

## How It Works

Every node in a system is named `<name>_<part>_Flut`, IE: `flutter1_bounds_Flut` (the bounds cube), `flutter1_guiFrame_Flut` (the panel), `flutter1_flap_main_Flut` (the Flap control), and `flutter1_flap_vertical_bend_Flut` (one of Flap's deformers). Each system's top group goes in `anipol_flutter_Grp`, inside `anipol_Grp`, and stays shown.

The deformer handles are hidden under the bounds cube, and turn with the arrows. The deformers go on top of each mesh's deformer stack, so they deform after the rig. Their motion is driven by the scene time, so it plays and scrubs without keys.

Flutter, Flap, and Turbulence each paint one map: the weights of the section's first deformer, IE: `flutter1_flap_horizontal_bend_Flut`, connected into the section's other deformers. That deformer has to stay above the others in each mesh's deformer stack: below them, Maya sees a cycle, and playback slows down a lot. Moving deformers in the Deformer Overview puts it back.

The bounds cube stores the list of meshes, and the values and keys of removed sections, as string attributes, so a removed section comes back with its values and keys when it's added again.

## Extra Tips

- Changing Constraint Type or Maintain Offset needs Create Constraint again.
- Paint one map, then use **Copy Current Weight Map To All Maps** to give every section the same mask, such as to hold the attached edge of a flag still.
- Key the envelope attribute to blend the wind in and out, from the mesh's channel box. Key a section's envelope attribute to blend just that section.
- Use a section's Scale to make its waves and bends bigger or smaller without touching the bounds cube.
