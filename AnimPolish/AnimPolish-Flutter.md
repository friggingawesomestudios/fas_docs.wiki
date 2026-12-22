<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [The Bounds Cube and Panel](#the-bounds-cube-and-panel)
    - [System Attributes](#system-attributes)
  - [Mode Deformers](#mode-deformers)
  - [Mode Attributes](#mode-attributes)
  - [Controls](#controls)
    - [The Selected Flutter System](#the-selected-flutter-system)
  - [Naming](#naming)
  - [Presets](#presets)
    - [AnimPolish Presets](#animpolish-presets)
  - [Constraint](#constraint)
  - [Utilities Menu](#utilities-menu)
  - [Common Buttons and Other Tools](#common-buttons-and-other-tools)
  - [How It Works](#how-it-works)
<!-- /contents -->

# Overview

Add wind or rolling surface motion to meshes, such as for flags, leaves, water, or banners, as lightweight, live non-linear deformers. Includes a rigged GUI, so make sure you display Nurbs Curves in the viewport.

## Basic Use

1. Tick the modes you want.
2. Select the meshes and press **Create Flutter**.
3. Scale and place the bounds cube around the meshes.
4. Select a mode’s control in the panel to change its values.

## Modes

**Flutter:** Adds quick ripples, such as for the loose edge of a flag or leaf.

**Flap:** Adds a slow, swinging back-and-forth motion, such as for a branch or banner swaying, or a bird’s flapping wings.

**Turbulence:** Adds uneven, gusty jitter so the wind doesn’t look too mathematically perfect.

**Ripple:** Adds rings of ripples that spread out from the center, such as for a drumhead.

**Squash:** Squashes and stretches the mesh along its length.

**Flare:** Scales the mesh wider toward its tip, such as for a sail catching air.

**Twist:** Twists the mesh along its length, such as for a spinning ribbon.

## Extra Tips

- Turn a mode’s arrows to change its direction, or the round dial at the top of the panel to turn every mode around their central axes.
- Set Solo to On on a mode’s control to see it alone.
- After painting one mode’s map, **Copy Current Weight Map To All Maps** in Flutter’s Utilities menu gives every mode the same map.
- To make a Flutter move with something, like a flag on a pole, use the Constraint sub-toolbar.
- To add wind to just part of a mesh, like the loose end of a flag, select its vertices or faces before pressing Create Flutter.
- To start from a preset instead of the mode checkboxes, pick one in the Presets sub-toolbar and press **Create Flutter From Preset**.
- To add wind to chains of transforms, such as tails or antennae on a rig, use the Flutter Transforms sub-toolbar.

# Technical Documentation

**API:** [Flutter API](AnimPolish-API-Flutter)

A Flutter system is a set of Maya's own nonlinear deformers (sine, bend, wave, flare, squash, and twist), driven by a panel of controls next to a bounds cube. It plays from the scene time, with no baking, so it never needs to be re-evaluated. All the meshes in a system share the same deformers. Nurbs Curves work too.

## The Bounds Cube and Panel

The **bounds cube** determines where the system reaches. The deformers are sized by the cube's height, so stretching it wider or deeper doesn't stretch the waves.

The bottom of the cube is the root. Flutter X and Z, Flap, Squash, Flare, and Twist start at the root and build toward the top, so the root holds still. Flutter Y, Turbulence, and Ripple are centered in the cube instead. Rotate the cube so its bottom sits where the mesh is attached, such as along a flag's pole.

The **panel** sits on the side of the cube set by GUI Position, and its **GUI Vis** attribute on the cube shows or hides it. Each mode has a row with its control and its arrows. Flutter has an X, Y, and Z arrow, one for each of its sine deformers, under a sphere that turns all three together.

### System Attributes

These are on the bounds cube, with proxies on the panel. They're named after the system, so ‘tree’ makes `tree_Flut`, `tree_Flut_speed`, and so on, and ‘flutter1’ makes `flutter1`, `flutter1_speed`, and so on.

| Attribute | Description |
| --- | --- |
| Envelope | Turns the whole system down, from 0 to 1. Every mesh in the system also gets a proxy of it, shown with the system's name, like ‘Tree’. Key it to blend the wind in and out. |
| Speed, Amplitude, Wavelength, Dropoff, Low Bound, High Bound | Multiply that attribute on every mode that has it. They default to 1. |
| Fluctuation, Fluctuation Speed | Multiply every mode's Fluctuation and Fluctuation Speed. They default to 1. |

## Mode Deformers

| Mode | Deformers |
| --- | --- |
| Flutter | Three sine deformers, one per arrow. X and Z travel up from the root, and Y runs across the cube. |
| Flap | Two bend deformers, vertical and horizontal. The horizontal one runs a quarter wave behind, so the tip moves in a loop instead of a line. |
| Turbulence | Three sine deformers at fixed angles, with sizes and speeds that don't line up, across the whole cube. |
| Ripple | A wave deformer, centered in the cube. |
| Squash | A squash deformer. |
| Flare | A flare deformer. |
| Twist | A twist deformer. |

"Along its length" means up the cube, from the root to the top.

## Mode Attributes

Every mode control has an Envelope, Scale, Solo, Fluctuation, and Fluctuation Speed, plus the attributes below. Most are passed straight through to Maya's nonlinear deformers, with the same names and limits.

| Mode | Attributes |
| --- | --- |
| Flutter | Amplitude, Wavelength, Offset, Speed, Dropoff, Low Bound, High Bound |
| Flap | Manual Flap Vertical, Manual Flap Horizontal, Auto-Flap Vertical, Auto-Flap Horizontal, Auto-Flap Speed, Auto-Flap Offset, Low Bound, High Bound |
| Turbulence | Amplitude, Wavelength, Offset, Speed |
| Ripple | Amplitude, Wavelength, Dropoff, Dropoff Position, Min Radius, Max Radius, Offset, Speed |
| Squash | Manual Squash, Auto-Squash, Auto-Squash Speed, Auto-Squash Offset, Expand, Max Expand Pos, Start Smoothness, End Smoothness, Low Bound, High Bound |
| Flare | Manual Flare X, Manual Flare Z, Auto-Flare X, Auto-Flare Z, Auto-Flare Speed, Auto-Flare Offset, Start Flare X, Start Flare Z, Curve, Low Bound, High Bound |
| Twist | Manual Twist, Auto-Twist, Auto-Twist Speed, Auto-Twist Offset, Start Angle, Low Bound, High Bound |

- **Scale:** Scales the mode's hidden deformer handles, so its waves, bends, and bounds grow without touching the bounds cube.
- **Solo:** Set it to On to see that mode alone. The other modes turn off until no mode is soloed.
- **Fluctuation:** Makes the mode's wind get stronger and weaker on its own, in a random loop that's different for each mode. 0 is steady, and Fluctuation Speed determines how fast it changes.
- **Manual and Auto:** Manual is a steady value you key yourself. Auto plays on its own around it, at the Auto Speed, and Auto Offset shifts where it starts.
- **Flutter's arrows:** Each of the X, Y, and Z arrows has its own copy of Flutter's attributes, which multiply the values on the Flutter control. Use them to set one sine apart from the others.

## Controls

| Control | Description |
| --- | --- |
| Create Flutter | Creates a Flutter system on the selected meshes, with the modes enabled below. It uses the Name from the Naming sub-toolbar. |
| Add Geo | Adds the selected meshes to the selected Flutter system. They get all of its deformers, and a proxy of its Envelope. |
| Remove Geo | Removes the selected meshes from the selected Flutter system. A system can't be left with no meshes, so use the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon), to delete it instead. |
| Update System | Adds or removes modes on the selected Flutter system to match the checkboxes, and updates its Text Color, GUI Position, and Thick Nurbs Curves. Removed modes' values and keys are stored on the bounds cube, and come back if the mode is added again. |
| Mode checkboxes | The modes Create Flutter and Update System build. Flutter, Flap, and Turbulence are on by default. |
| Text Color | The color of the labels in the Flutter control panel, ‘White’ or ‘Black’. |
| GUI Position | Where the Flutter control panel sits on the bounds cube. ‘Left’ is the character's left, +X, and is the default. |
| Hide Data | Hides the data nodes of new Flutter systems in the channel box. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Thick Nurbs Curves | Builds the Flutter curves with thicker lines, for Create Flutter and Update System. Off uses Maya's default line width. |

### The Selected Flutter System

Buttons that run on a system find it from any of its controls, the bounds cube, the panel, or a mesh it deforms. Rename and the constraint buttons need one of the system's own nodes, not a mesh. If the scene has only one Flutter system, it's used with nothing selected.

**Load Parameters From Selection** on the Flutter toolbar ticks the modes the selected system has, and loads its Text Color, GUI Position, and Thick Nurbs Curves. The Naming and Constraint sub-toolbars have their own.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Flutter systems with this, so ‘tree’ makes nodes like `tree_bounds_Flut`. If empty, they're named ‘flutter1’, ‘flutter2’, and so on. Letters, numbers, and underscores only. |
| Rename | Renames the selected Flutter system, all associated nodes, and its system attributes, to the Name. |

A name can't be one that would mix up nodes with another system's, such as ‘tree’ next to an existing ‘tree_b’.

## Presets

Presets are saved setups of modes and values. Custom presets are .json files in the Flutter Presets Folder set in [Settings](AnimPolish-Settings), `flutterPresets` in the User Data Folder by default, so a team can share one folder.

| Control | Description |
| --- | --- |
| AnimPolish Presets, Custom Presets | Which presets the Preset menu lists. AnimPolish Presets come with AnimPolish, and Custom Presets are the ones saved with Save New Preset. |
| Preset | The preset the buttons below use. See [AnimPolish Presets](#animpolish-presets). |
| Amount | The percent of the current preset to Create or Apply, from the current values toward the preset. Above 100 goes past it, up to each attribute's limits. Changing it does nothing on its own. |
| Reset | Puts the Amount slider back to 100. |
| Create Flutter From Preset | Creates a Flutter system on the selected meshes from the selected preset’s modes and values, ignoring the mode checkboxes. Custom presets also bring their Text Color, GUI Position, Thick Nurbs Curves, and Hide Data. If Amount isn't 100, it asks whether to build at 100% or at the Amount. |
| Apply To Selected Flutters/Attributes | Sets the selected Flutter system to the selected preset on the current frame. Keyed values get a key if Auto Key is on, and locked or driven values are skipped. If Flutter controls or channel box attributes are selected, only those change. Otherwise, it asks whether to add the preset’s missing modes and remove the ones it doesn’t use. |
| Save New Preset | Saves the selected Flutter system’s modes, current values, Text Color, GUI Position, Thick Nurbs Curves, and Hide Data as a custom preset. Saving with an existing name asks to replace it. |
| Update Preset | Saves the selected Flutter system over the selected custom preset after a confirm, without asking for a name. This can't be undone. |
| Delete Preset | Permanently deletes the selected custom preset's file. AnimPolish Presets can't be deleted. |
| Apply To Selected Updates Drawing Styles | When on, Apply To Selected Flutters/Attributes also sets the preset’s Text Color, GUI Position, Thick Nurbs Curves, and Hide Data. Only custom presets save these. |
| Fill Flutter UI From Preset | Sets the mode checkboxes, Text Color, GUI Position, Thick Nurbs Curves, and Hide Data in the UI to match the selected preset. AnimPolish Presets only set the mode checkboxes. |
| Which Preset Is Selected Flutter Using? | Says which preset the selected Flutter system came from: the last one it was created from or applied to as a whole system. |

On a whole system, Apply sets every value of the modes the preset uses: values it doesn't list go to their defaults, and arrows and the wind direction dial go back to no rotation. Modes it doesn't use are left alone. Saved values include the arrows, the wind direction dial, and the system attributes except Envelope.

### AnimPolish Presets

- **Zero:** Turns every mode's Envelope down to 0, without changing modes or keys. Apply it with a lower Amount to calm the wind without changing how it moves. It can't be used to create a system.
- **Default:** The modes and values a new system starts with, without any Fluctuation.
- **Breeze, Grass Blade, Hurricane, and Ponytail:** These expect the bounds cube's Y to run from the root to the tip, so turn the cube for a flag on a pole or a hanging ponytail.
- **Lake, Ocean, and Noise:** For flat surfaces, such as water. Rotate the bounds cube -90 in X so its Y runs along the ground, then use **Resize Bounds To Selection**. They set the system's wind axis to Z, so the wind direction dial steers the waves across the surface. Noise was tuned on a dense plane, so other mesh densities may need a new Turbulence Wavelength.

Presets leave Dropoff and the bounds at their defaults, since those depend on the mesh.

## Constraint

| Control | Description |
| --- | --- |
| Constrain To | The objects Create Constraint constrains the selected system to. If multiple, separate them with spaces, and the system follows a blend of them. **Load** loads the selected objects, leaving out Flutter controls, and **Clear** clears the field. |
| Constraint Type | The type of constraint Create Constraint makes: ‘Parent’, ‘Point’, or ‘Orient’. |
| Maintain Offset | Keeps the system where it is when it gets constrained. If disabled, it snaps to the Constrain To object. |
| Create Constraint | Constrains the selected Flutter system to the Constrain To objects. Replaces any constraint it already has, so press it again after changing Constraint Type or Maintain Offset. |
| Delete Constraint | Deletes the selected Flutter system's constraint. The system stays where it is on the current frame. |

The constraint goes on the system's top group, `<name>_grp_Flut`, so the cube, the panel, and the hidden deformer handles move together. Load Parameters From Selection on this sub-toolbar loads the selected system's constraint into the fields.

## Utilities Menu

Opens from the wrench icon on the Flutter toolbar, and at the top of the toolbar's right-click menu.

| Control | Description |
| --- | --- |
| Reset Selected Values | Resets the selected Flutter controls to their default values on the current frame, and their arrows to no rotation. If attributes are selected in the channel box, only those are reset. Keyed values get a key if Auto Key is on, and locked or driven values are skipped. |
| Copy Current Weight Map To All Maps | Copies the Flutter map you're painting onto every other map in the same system, so all the features in the Flutter system deform the same areas. Only works while painting one of the system's maps. |
| Resize Bounds To Selection | Moves and scales the selected Flutter system's bounds cube to fit the selected objects or components, keeping its rotation. With a Flutter control selected, it fits the system's own meshes. |
| Rebuild Flutter | Rebuilds the selected Flutter systems, or every one in the scene if nothing is selected, with the latest Flutter features. Values, keys, driven keys, animation layers, placement, constraints, painted maps, and deformer stack order are preserved, along with anything parented under the controls. |

## Common Buttons and Other Tools

- The Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon): With a mode's control or arrow selected, deletes that mode, and its values and keys come back if Update System adds it again. With the panel, the bounds cube, or the Envelope attribute selected, deletes the whole system. A selected mesh doesn't count.
- The Common Button, **Toggle Mute Deformer/s** (‘no’ icon): Mutes or unmutes Flutter with the other AnimPolish deformers. A system's deformers are shared by all its meshes, so muting it on one mesh mutes it on all of them.
- The Common Button, **Duplicate Deformer/s**: Copies the whole system, even with only one mode's control selected. See [Duplicate Deformer/s](AnimPolish-Basic-Use#duplicate-deformers).
- **Select Deformer/s From Attribute** in the Common Button **Select All Polished Meshes**: Selects the deformers of the selected Flutter controls. Each of Flutter's arrows selects its own sine, and the Envelope attribute selects every deformer in the system.
- The Common Button, [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights): Each system gets its own submenu, unless it has only one mode. Flutter, Flap, and Turbulence each have one map that all of their deformers share. The other modes have one map each.
- [Searchlight](AnimPolish-Searchlight): Lists each system as one row under every mesh it deforms. **List Flutter Maps Individually** lists its maps under it.
- [Bake-N-Blend](AnimPolish-Bake-N-Blend): Takes baked meshes off their Flutter systems, and deletes a system with no meshes left.

## How It Works

Every node in a system is named `<name>_<part>_Flut`, like `flutter1_bounds_Flut` (the bounds cube), `flutter1_guiFrame_Flut` (the panel), `flutter1_direction_Flut` (the wind direction dial), `flutter1_flap_main_Flut` (the Flap control), and `flutter1_flap_vertical_bend_Flut` (one of Flap's deformers). Each system's top group goes in `anipol_flutter_Grp`, inside `anipol_Grp`.

The deformers go on top of each mesh's deformer stack, so they deform after the rig. Flutter, Flap, and Turbulence each paint one map: the weights of the mode's first deformer, connected into its other deformers. That deformer has to stay above the others in each mesh's deformer stack, or Maya sees a cycle and playback slows down a lot. Reordering in the Searchlight puts it back.
