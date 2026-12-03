<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [The Bounds Cube and Panel](#the-bounds-cube-and-panel)
  - [System Attributes](#system-attributes)
- [Sections](#sections)
- [Attributes](#attributes)
- [Controls](#controls)
  - [The Selected Flutter System](#the-selected-flutter-system)
- [Naming](#naming)
- [Presets](#presets)
- [Constraint](#constraint)
- [Utilities Menu](#utilities-menu)
- [Common Buttons and Other Tools](#common-buttons-and-other-tools)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Adds wind motion to meshes, such as for flags, leaves, banners, and loose cloth. A Flutter system is a set of Maya's own nonlinear deformers (sine, bend, wave, flare, squash, and twist), driven by a panel of controls next to a bounds cube. It plays on its own from the scene time, with no baking, so it never needs to be re-evaluated.

## Basic Use

1. Enable the sections you want. Flutter, Flap, and Turbulence are on by default.
2. Select the meshes and press **Create Flutter**. Nurbs Curves work too.
3. Move, rotate, and scale the bounds cube around the area that should move, or use **Resize Bounds To Selection** in the Utilities menu. The bottom of the cube is the root, where the motion starts.
4. Select a section's control in the panel to change its values in the channel box, and rotate its arrows to change the direction.

To start from a ready-made look, choose a preset in the **Presets** sub-toolbar and press **Apply Preset**. All the meshes in a system share the same deformers, so they move together.

## The Bounds Cube and Panel

The **bounds cube** determines where the system reaches. It's fit to the meshes on creation. The deformers are sized by the cube's height, so stretching it wider or deeper doesn't stretch the waves.

The bottom of the cube is the root. Flutter X and Z, Flap, Squash, Flare, and Twist start at the root and build toward the top, so the root holds still. Flutter Y, Turbulence, and Ripple are centered in the cube instead. Rotate the cube so its bottom sits where the mesh is attached, such as along a flag's pole.

The **panel** sits on the side of the cube set by GUI Position, and scales with it. The cube's **GUI Vis** attribute shows or hides it. At the top of the panel is the wind direction dial, which turns every section's direction together. Below it is a row for each section: The section's control holds its attributes, and its arrows set the direction. Flutter has an X, Y, and Z arrow, one for each of its sine deformers, under a sphere that turns all three together. The other sections have one arrow each.

### System Attributes

These are on the bounds cube, with proxies on the panel, so they can be keyed from either. They're named after the system: A system named `tree` gets `tree_Flut`, `tree_Flut_speed`, and so on, and `flutter1` gets `flutter1`, `flutter1_speed`, and so on.

| Attribute | Description |
| --- | --- |
| Envelope | Turns the whole system down, from 0 to 1. Every mesh in the system also gets a proxy of it, shown with the system's name, like ‘Tree’ or ‘Flutter1’. Each section's own Envelope is multiplied by it. |
| Speed, Amplitude, Wavelength, Dropoff, Low Bound, High Bound | Multiply that attribute on every section that has it. They default to 1. |
| Fluctuation, Fluctuation Speed | Multiply every section's Fluctuation and Fluctuation Speed. They default to 1. |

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

Every section control has an Envelope, from 0 to 1, a Scale, a Solo, a Fluctuation, and a Fluctuation Speed, plus the attributes below. Most of them are passed straight through to Maya's nonlinear deformers, with the same names and limits.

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
- **Solo:** Set it to On to see that section alone. The other sections turn off until no section is soloed.
- **Fluctuation:** Makes the section's wind get stronger and weaker on its own, in a random loop that's different for each section. It scales the waves, or the Auto part of Manual and Auto. 0 is steady, and Fluctuation Speed sets how fast it changes.
- **Speed and Offset:** Speed determines how fast the waves travel on their own, and Offset shifts them.
- **Manual and Auto:** Manual is a steady value you key yourself. Auto plays on its own around it, back and forth, at the Auto Speed. Auto Offset shifts where it starts.
- **Flutter's arrows:** Each of the X, Y, and Z arrows has its own copy of Flutter's attributes, which multiply the values on the Flutter control. They default to 1. Use them to set one sine apart from the others. Y starts at an Amplitude of 0.25, and has no Dropoff or bounds, since it runs across the cube.

## Controls

| Control | Description |
| --- | --- |
| Create Flutter | Creates a Flutter system on the selected meshes, with the enabled sections. |
| Add Geo | Adds the selected meshes to the selected Flutter system. They get all of its deformers, and a proxy of its Envelope. |
| Remove Geo | Removes the selected meshes from the selected Flutter system. A system can't be left with no meshes, so use the Common Button **Delete AnimPolish Systems** to delete it instead. |
| Update System | Adds or removes sections on the selected Flutter system to match the enabled ones, and sets its Text Color, GUI Position, and Thick Nurbs Curves. Removed sections' values and keys are preserved, and come back if the section is added again. If other deformers sit on top of the system, you choose whether new sections go to the top of the stack or with the rest of the system. |
| Sections | The sections that Create Flutter and Update System build. See [Sections](#sections). |
| Text Color | The color of the labels in the panel, ‘White’ or ‘Black’. Used by Create Flutter and Update System. |
| GUI Position | Where the panel sits on the bounds cube: ‘Center’, ‘Left’, ‘Right’, ‘Top’, ‘Bottom’, ‘Front’, or ‘Back’. ‘Left’ is the character's left, +X, and is the default. Used by Create Flutter and Update System. |
| Hide Data | Hides the deformers and math nodes of new systems from the channel box. They can still be found in the Node Editor, and the Common Button **Toggle Show/Hide Data** shows them again. |
| Thick Nurbs Curves | Draws the bounds cube and panel frame at line width 3, the section icons at 2, and the other curves at 1. Off uses Maya's default line width. Used by Create Flutter and Update System. |

### The Selected Flutter System

The buttons that run on a system find it from the selection: Any of its controls, the bounds cube, the panel, or a mesh it deforms. Rename and the constraint buttons need one of the system's own nodes, not a mesh. If the scene only has one Flutter system, it's used with nothing selected.

The eyedropper on the Flutter toolbar, **Load Parameters From Selection**, enables the sections the selected Flutter system has, and sets Text Color, GUI Position, and Thick Nurbs Curves to match it. The toolbar's **Reset** puts the Flutter parameters back to their defaults. The Naming and Constraint sub-toolbars each have their own Load Parameters From Selection.

## Naming

| Control | Description |
| --- | --- |
| Name | The name new systems start with, so ‘tree’ makes nodes named like ‘tree_bounds_Flut’. If empty, they're named ‘flutter1’, ‘flutter2’, and so on. Letters, numbers, and underscores only. **Clear** empties the field. |
| Rename | Renames the selected Flutter system, all associated nodes, and its system attributes, to the text in Name. |

A name can't be one that would mix up nodes with another system's, such as ‘tree’ next to an existing ‘tree_b’. Load Parameters From Selection on this sub-toolbar puts the selected system's name in the field, or empties it for an automatic name like ‘flutter1’.

## Presets

| Control | Description |
| --- | --- |
| AnimPolish Presets, Custom Presets | Which presets the Preset menu lists. AnimPolish Presets come with AnimPolish, and Custom Presets are the ones saved with Save Preset. |
| Preset | A saved setup of sections and values, used by Apply Preset and Amount. See the list below. |
| Apply Preset | Sets the selected Flutter system to the preset. Its sections change to match, and its values and wind direction dial go back to their defaults first, with their keys removed. |
| Save Preset | Saves the selected system's sections and current values as a custom preset, a .json file in the Flutter Presets Folder set in [Settings](AnimPolish-Settings-and-Menus). The default is `flutterPresets` in the User Data Folder. Saving with an existing name replaces that preset. |
| Delete Preset | Permanently deletes the selected custom preset. Only custom presets can be deleted, so it's grayed out with AnimPolish Presets. |
| Amount | Blends the selected system from its current values toward the preset, without changing its sections. 0 keeps the current values, 100 is the preset, and above 100 goes past it. Keyed values get a key on the current frame if Auto Key is on. |
| Reset | The button next to Amount. Puts the slider back to 100 without changing any values, so the next drag blends from the values as they are then. |

The AnimPolish presets:

- **Zero:** Turns every section's Envelope down to 0. Blend toward it with Amount to calm the wind without changing how it moves. Applying it only changes the Envelopes.
- **Default:** The sections and values a new system starts with, without any Fluctuation.
- **Breeze, Grass Blade, Hurricane, and Ponytail:** These expect the bounds cube's Y to run from the root to the tip, so turn the cube for a flag on a pole or a hanging ponytail.
- **Lake, Ocean, and Noise:** For flat surfaces, such as water. Rotate the bounds cube -90 in X so its Y runs along the ground, then press **Resize Bounds To Selection**. The wind direction dial then steers the waves across the surface.

Presets leave Dropoff and the bounds at their defaults, since those depend on the mesh.

## Constraint

| Control | Description |
| --- | --- |
| Constrain To | Required for Create Constraint. The objects Create Constraint constrains the selected system to, with a space between each. Multiple objects make the system follow a blend of them. **Load** puts the selected objects in the field, leaving out Flutter controls, and **Clear** empties it. |
| Constraint Type | The type of constraint Create Constraint makes: ‘Parent’, ‘Point’, or ‘Orient’. |
| Maintain Offset | Keeps the system where it is when it gets constrained. If disabled, it snaps to the Constrain To objects. |
| Create Constraint | Constrains the selected Flutter system to the Constrain To objects, such as a flag to its pole. Replaces any constraint it already has. |
| Delete Constraint | Deletes the selected Flutter system's constraint. The system stays where it is on the current frame. |

The constraint goes on the system's top group, `<name>_grp_Flut`, so the cube, the panel, and the hidden deformer handles move together. Load Parameters From Selection on this sub-toolbar fills Constrain To, Constraint Type, and Maintain Offset from the selected system's constraint.

## Utilities Menu

Opens from the wrench icon on the Flutter toolbar, and at the top of the toolbar's right-click menu.

| Control | Description |
| --- | --- |
| Reset Selected Values | Under Values and Maps. Resets the selected Flutter controls to their default values on the current frame, and their arrows to no rotation. If attributes are selected in the channel box, only those are reset. |
| Copy Current Weight Map To All Maps | Under Values and Maps. Copies the Flutter map you're painting onto every other map in the same system, so all the features in the Flutter system deform the same areas. Requires painting one of the system's maps. |
| Resize Bounds To Selection | Under System. Moves and scales the selected system's bounds cube to fit the selected objects or components, keeping its rotation. With only the Flutter selected, it fits the system's own meshes. |
| Rebuild Flutter | Under System. Rebuilds the selected Flutter systems from scratch, or every one in the scene if nothing is selected. Their values, keys, placement, constraint, painted maps, and spot in each mesh's deformer stack are preserved. Use it to give older systems new Flutter features. |

Reset Selected Values works like changing the values by hand: Keyed values get a key if Auto Key is on, and locked, muted, or otherwise connected values are skipped. With system attributes selected in the channel box, they're set back to 1. Selecting the bounds cube alone doesn't reset anything.

## Common Buttons and Other Tools

- The Common Button **Delete AnimPolish Systems**: With a section's control or arrow selected, deletes that section. Its values and keys are preserved, so enabling it again in Update System brings them back. With the panel, the bounds cube, or the Envelope attribute selected, deletes the whole system. A selected mesh doesn't count, so deleting a Sculpt on a mesh with Flutter keeps the Flutter.
- The Common Button **Toggle Mute Deformer/s**: Mutes or unmutes Flutter with the other AnimPolish deformers. A system's deformers are shared by all its meshes, so muting it on one mesh mutes it on all of them.
- The Common Button **Toggle Show/Hide Data**: Shows or hides the system's data, the same as Hide Data.
- The Common Button **Duplicate Deformer/s**: Copies the whole system, even with only one section's control selected. See [Duplicate Deformer/s](AnimPolish-Basic-Use#duplicate-deformers).
- **Select Deformer/s From Attribute** in the Common Button **Select All Polished Meshes**: Selects the deformers of the selected Flutter controls. Each of Flutter's arrows selects its own sine, and the Envelope attribute selects every deformer in the system.
- The Common Button [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights): Each system gets its own submenu, unless it has only one section. Flutter, Flap, and Turbulence each have one map that all of their deformers share, so painting Flap paints both of its bends. The other sections have one map each, such as Twist.
- [Deformer Overview](AnimPolish-Deformer-Overview): Lists each system as one row under every mesh it deforms. With **List Flutter Maps Individually** on, its maps are listed in italics under it, and with **Re-Order Grouped Deformers Together** on, the system moves as one block.
- [Bake-n-Blend](AnimPolish-Bake-n-Blend): Bakes Flutter meshes like any other. See [What Gets Removed](AnimPolish-Bake-n-Blend#what-gets-removed).

## How It Works

Every node in a system is named `<name>_<part>_Flut`, like `flutter1_bounds_Flut` (the bounds cube), `flutter1_guiFrame_Flut` (the panel), `flutter1_direction_Flut` (the wind direction dial), `flutter1_flap_main_Flut` (the Flap control), and `flutter1_flap_vertical_bend_Flut` (one of Flap's deformers). Each system's top group goes in `anipol_flutter_Grp`, inside `anipol_Grp`, and stays shown.

The deformer handles are hidden under the bounds cube, and turn with the arrows and the wind direction dial. The deformers go on top of each mesh's deformer stack, so they deform after the rig. Their motion is driven by the scene time, so it plays and scrubs without keys.

Flutter, Flap, and Turbulence each paint one map: the weights of the section's first deformer, like `flutter1_flap_horizontal_bend_Flut`, connected into the section's other deformers. That deformer has to stay above the others in each mesh's deformer stack: below them, Maya sees a cycle, and playback slows down a lot. Moving deformers in the Deformer Overview puts it back.

The bounds cube stores the list of meshes, and the values and keys of removed sections, as string attributes, so a removed section comes back with its values and keys when it's added again.

## Extra Tips

- Changing Constraint Type or Maintain Offset needs Create Constraint again.
- Paint one map, then use **Copy Current Weight Map To All Maps** from the Utilities menu to give every section the same mask, such as to hold the attached edge of a flag still.
- Key the Envelope attribute to blend the wind in and out, from the mesh's channel box. Key a section control's Envelope to blend just that section.
- Use a section's Scale to make its waves and bends bigger or smaller without touching the bounds cube.
