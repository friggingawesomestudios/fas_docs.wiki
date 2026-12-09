<!-- contents -->
# Contents

- [Overview](#overview)
  - [Essential Tips For Getting Started](#essential-tips-for-getting-started)
- [Technical Documentation](#technical-documentation)
  - [UI Layout](#ui-layout)
  - [Tooltips and Help](#tooltips-and-help)
  - [Toolbars](#toolbars)
    - [Toolbar Right-Click Menu](#toolbar-right-click-menu)
    - [Sub-Toolbars](#sub-toolbars)
    - [One-At-A-Time UI Focus](#one-at-a-time-ui-focus)
  - [Channel Box Selection](#channel-box-selection)
    - [One Tool On the Mesh](#one-tool-on-the-mesh)
  - [Button Colors](#button-colors)
  - [Common Buttons](#common-buttons)
    - [Duplicate Deformer/s](#duplicate-deformers)
  - [Common Controls](#common-controls)
    - [Re-Bake + Re-Eval](#re-bake--re-eval)
    - [Shift-Selected Frame Ranges](#shift-selected-frame-ranges)
  - [Tear Off](#tear-off)
  - [Settings and UI State](#settings-and-ui-state)
  - [Compatibility Wizard](#compatibility-wizard)
  - [The anipol_Grp Group](#the-anipol_grp-group)
<!-- /contents -->

# Overview

## Essential Tips For Getting Started

- **Tooltips:** Hover over any button or field to see what it does.
- **Toolbar Buttons:** Many tool-specific utilities are available by clicking the wrench button on its respective toolbar, if applicable. Each toolbar contains other buttons for manipulating that tool's UI and accessing help docs (Toolbar Menu, Focus, +, Tear Off, Reset, Load Parameters From Selection, Utilities, and ?). These features can also be accessed by right-clicking the toolbars.
- **Channel Box Selection:** Many tools rely on selecting keyable AnimPolish attributes in the channel box, such as painting deformer weights.
- **Button Color Logic:** Button colors follow a loose logic: Primary. Secondary. Tertiary/Utilities. Modifying fields or data. Bulk actions and muting. Unique features. Deleting.<br>A Colorblind palette is available in settings.
- **Common Button Right-Click Menus:** Some circle Common Buttons at the top of the UI have small arrows on the right, indicating they can be right-clicked for extra features.
- **Editing Fields:** You can right click any text/number field to reset, copy, paste, and clear.
- **Standalone Tool Windows:** Right-click the AnimPolish shelf button to open any tool in its own window, without opening the main UI. You can also detach any tool from the main UI with the **Tear Off** button on its toolbar.
- **Frame Range Selection:** When creating baked deformers, or when setting **start/end** in **Frame Range** toolbars, shift-selected time slider ranges are respected.
- **Settings and Remember UI State:** Under **Settings**, you can change the UI scale, font size, docking side, state memory, and more. Want to close all toolbars and reset fields? Use **General > Reset UI State**.
- **Native Maya Styling:** If the UI takes a long time to launch, try the Maya Classic or Safe Mode **UI Drawing Style** in **Settings > Appearance**. However, this will make the UI much less pretty.
- **Re-Bake and Re-Eval:** **Re-Bake + Re-Eval** buttons re-bake animation and re-evaluate deformation. To re-evaluate a deformer with different parameters without re-baking, use the **Re-Eval** buttons. If the deformer you're re-evaluating was created with different parameters than the UI's current state, you'll be asked which parameters to use.

# Technical Documentation

**API:** [AnimPolish API](AnimPolish-API)

## UI Layout

The AnimPolish UI opens docked to the side of Maya. From the top down, it has the menus (**General**, **Weights**, **Utilities**, **Attrs**, and **Help**), the Common Buttons pill, then two tabs:

- **[Deformers](AnimPolish-Deformers)**: Tools that create deformers on meshes. Sculpt, Sticky Mod, Glue, Repel, Iron, Inflate, Subdue, Schmear, Blubber, Whiplash, and Flutter.
- **[Workflows](AnimPolish-Workflows)**: Workflows that support the deformation tools. Searchlight, Shader Roulette, Arc Rider, Bake-N-Blend, and Cache Flow.

## Tooltips and Help

- Tooltips also show in Maya's Help Line. **Help Messages On UI Hover** and **Help Messages On Menu Hover**, in Settings, turn the popups off.
- **Open <Tool> Quick Help**, from the ? button on a toolbar or its right-click menu, opens a window with this tool's basic instructions.
- **Help > Getting Started** opens the essential tips, which also show the first time AnimPolish opens. **Watch Walkthrough Video** in that window opens the walkthrough video, with instructions for each tool.
- **Help > Compatibility Wizard** walks through the settings that speed up launching or fix display quirks. See [Compatibility Wizard](#compatibility-wizard).
- **Help > Random Tip** opens a window with a random AnimPolish tip. A random tip also shows on the loading screen.
- Middle-click any button to print its Python command in the Script Editor, for shelf buttons and scripts. See [API](AnimPolish-API).

## Toolbars

Every toolbar shows the same eight icon buttons, on an open tool or while the mouse is over a closed one. Ones that don't apply to a tool are greyed out, and their tooltip ends in ‘(N/A to this tool)’.

| Button | Description |
| --- | --- |
| Toolbar Menu | Opens this toolbar's options. |
| Focus | Opens this tool and closes the others on this tab. |
| + | **Force Open (Ignore OOAT Focus)**. Opens this tool without closing others, even with One-At-A-Time UI Focus on. |
| Tear Off | Opens this tool in its own window, which can be docked. See [Tear Off](#tear-off). |
| Reset | **Reset <Tool> To Defaults**. Puts this tool's parameters back to their defaults, apart from its mode buttons. |
| Load Parameters From Selection | The eyedropper. Fills this tool's parameters from the channel box selection, or from a relevant selected transform. Sub-tools keep their parameters, since they have their own Load Parameters buttons. |
| Utilities | The wrench. Opens this tool's utilities. Sculpt, Sticky Mod, Schmear, Blubber, Whiplash, and Flutter have them. |
| ? | Opens links to this tool's documentation and API, and its Quick Help window. |

**Toolbar Button Location**, in Settings > UI Behavior and the Toolbar menu, sets where the icon buttons go. ‘On Active Toolbars’ shows them on each toolbar, ‘Inside Tools’ puts them in a bar at the top of each open tool, and ‘Off’ hides them. In Safe Mode, ‘On Active Toolbars’ puts them inside the tools. Right-clicking the bar inside a tool opens the toolbar's menu.

### Toolbar Right-Click Menu

Right-click a tool's toolbar for every icon button's menu in one place:

- **Utilities**: The tool's utilities, for Sculpt, Sticky Mod, Schmear, Blubber, Whiplash, and Flutter.
- **Toolbar**: **Reset <Tool> To Defaults**, **Load Parameters From Selection**, **Select <Tool> Transform Group**, **Expand Sub-Tools**, **Collapse Sub-Tools**, **Focus <Tool>**, **Force Open (Ignore OOAT Focus)**, **Tear Off <Tool>**, the **One-At-A-Time UI Focus** submenu, and the **Toolbar Button Location** submenu.
- **Help**: **Open <Tool> Quick Help**, **Open <Tool> Documentation Page**, and **Open <Tool> API Page**.

Right-click a tab for **Expand All Tools** and **Collapse All Tools**.

### Sub-Toolbars

The sub-tools inside a tool, such as Naming or Frame Range, have smaller toolbars with four icon buttons: Focus and + on the left, and Reset and Load Parameters From Selection on the right. Their right-click menu has the same four items.

- **Reset** and **Load Parameters From Selection** only change that sub-tool's parameters. They're greyed out on sub-tools with nothing to reset or load.
- **Load Parameters From Selection** reads from what that sub-tool works on: the deformer selected in the channel box for Frame Range and Naming, the blend on a selected sculpt mesh for Blend Sculpt, a selected lattice or the mesh it's on for Silhouette Lattice, the selected arc for Arc Display, and the selected Flutter system for Constraint.

### One-At-A-Time UI Focus

Opening a toolbar closes the others at its level, and scrolls the open one to the top. Set it in Settings, or in the toolbar right-click menu:

- **Main Toolbars**: Works on the tools on each tab.
- **Sub-Toolbars**: Works on the sub-tools inside a tool.
- **Both**: Works on both. This is the default.
- **None**: Turns it off.

## Channel Box Selection

Every deformer tool adds a keyable attribute to the mesh, usually from 0 to 1, like ‘Sculpt | Fr 12 1’, ‘Iron 1’, or ‘Smear 1’. That attribute is how you control the tool:

- Key it to blend the deformation in and out, or lower it to reduce it.
- Select it in the channel box to paint its weights, mute it, delete it, duplicate it, rename it, Re-Eval it, or jump to its tool in the UI.
- Set the channel box to show ‘Nice’ names (**Channel Box > Edit > Channel Names > Nice**) to see the full names.

Sticky Mods, Flutters, and Arc Riders are the exceptions. You select them in the viewport instead. Whiplash puts its attributes, like ‘Whiplash 1’, on the transforms it delays.

### One Tool On the Mesh

Buttons that work on the channel box selection, such as Re-Eval, Rename, Update Blend/Hold, Re-Glue, and Load From Selected Deformer, also run with just the mesh selected when it has only one of that tool. With multiple on the mesh, select one in the channel box. Delete buttons, including the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon), only run on what's selected in the channel box or the scene.

## Button Colors

- **Green**: Primary. The main feature of a tool.
- **Blue**: Secondary. Featured buttons used often in their tool.
- **Tan**: Tertiary/Utilities.
- **Purple**: Modifying fields or data, such as loading fields, selecting files, and renaming.
- **Orange**: Bulk actions and muting.
- **Pink**: Unique features.
- **Red**: Deleting.

The Colorblind palette is ‘Colorful - Colorblind Safe’, in the Color Palette menu in Settings.

## Common Buttons

The Common Buttons are the round buttons in the pill at the top of the UI. They run on whatever is selected in the channel box or the scene, no matter which tool is open. The **Common Buttons** section of Settings hides the pill, hides any of the buttons, scales them, and lets them wrap to two rows.

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes, to quickly jump between maps. Right-click for the same list as a menu, with **Paint Deformer Weights Options**. See [Weights](AnimPolish-Weights). |
| Sculpt Geometry Tool | Activates Maya's Sculpt Geometry Tool. Right-click for Maya's sculpt brushes. |
| Delete AnimPolish Systems | Deletes the AnimPolish deformers selected in the channel box, along with their keys and associated nodes. Also works on selected AnimPolish transforms (Sticky Mods, Flutter controls, Arc Riders, etc.). A P2P Envelope selected in the channel box deletes its whole P2P level. |
| Toggle Show/Hide Data | Shows or hides the data nodes of AnimPolish deformers in the channel box, attribute editor, and node editor, for the selected meshes, Sticky Mods, and Flutters. If deformers are selected in the channel box, only those get toggled. With nothing selected, it runs on everything in the scene. |
| Duplicate Deformer/s | Copies the deformers selected in the channel box, such as a Sculpt, Smear, or Iron, or the selected Sticky Mods, Flutters, clusters, soft mods, and nonlinears. Each copy gets the same parameters, keys, and painted maps, and is placed at the top of the deformer stack. See [Duplicate Deformer/s](#duplicate-deformers). |
| Toggle Mute Deformer/s | Mutes or unmutes all AnimPolish deformers on the selected meshes, or on all meshes if nothing is selected. Pre-existing deformers, and anything muted by Bake-N-Blend, are not affected. Also works on selected Sticky Mods and Flutter controls. Right-click for **Mute** and **Unmute**, which don't toggle. |
| Jump To Associated UI Section | For the deformer selected in the channel box, or the selected AnimPolish transform, focuses the UI on the tool that created it. |
| Select All Polished Meshes | Selects all meshes with AnimPolish deformers on them. |
| Settings | Opens the [Settings](AnimPolish-Settings-and-Menus) window. |

**Toggle Show/Hide Data** right-click menu:

- **Show Data** and **Hide Data**: Show or hide the data nodes for the selected meshes or deformers, without toggling.
- **All Hide Data Checkboxes: On** and **Off**: Tick or untick every tool's Hide Data checkbox.
- **Never Hide Data**: The same setting as in Settings. Every tool leaves its data nodes visible, and the Hide Data checkboxes get greyed out.

**Select All Polished Meshes** right-click menu:

- **Select Deformer/s From Attribute**: Selects the deformer nodes associated with the attribute selected in the channel box, or of the selected Sticky Mods or Flutter controls.
- **Select Hidden Transforms From Selection**: Selects the hidden copies and groups AnimPolish keeps in `anipol_Grp` for the attributes selected in the channel box.
- **Select Meshes With Non-Referenced Deformers**: Selects all meshes with deformers added in this scene, rather than ones that came in with a reference.
- **Select Sticky Mods On Selected Meshes**: Selects all Sticky Mods on the selected meshes.

### Duplicate Deformer/s

Works on Sculpts, Irons, Inflates, Glues, Repels, Subdues, Smears, Blubbers, Whiplashes, Sticky Mods, Flutter systems, and Maya's clusters, soft mods, and nonlinears. The copies are selected when it's done.

- A Sculpt copy is made on the same frame, or the same P2P level. If other deformers sit on top of that P2P level, it asks to **Move To Top** first, since a level can't be split.
- A Glue To Mesh copy is glued to the same mesh, on the frame the original was made on.
- Smear, Subdue, Repel, and Blubber copies reuse the original's bake. Whiplash copies are baked again.
- Sticky Mod copies sit on the same vertex, use the Naming parameters from the Sticky Mod tool, and bring their Whiplashes with them.
- A Flutter copy is the whole system, even with only one mode's control selected, named with the next number, like ‘flutter2’.

A Smear, Subdue, Repel, or Advanced Blubber copy holds the whole mesh as it was when baked, so it overrides any deformers on top of the original. It asks to **Continue** or **Cancel** first.

## Common Controls

Most tools share these.

| Control | Description |
| --- | --- |
| Smooth Map | How many times the map gets smoothed after flooding vertices. 0 leaves a hard edge. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |
| Evaluated Verts | Repel, Subdue, Schmear, and Blubber. If filled, only these vertices get evaluated. These tools run on selected meshes, so load vertices here instead of selecting them. |
| Flood Verts | If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. On Repel, Subdue, Schmear, and Blubber, an empty field floods the Evaluated Verts instead. Glue's is called Source Flood Verts. |
| Field buttons | **Load** loads the selected vertices into the field. A selected mesh or curve loads all of its vertices or CVs. The button next to it opens **Select In Scene**, **Load From Selected Deformer**, and **Clear**. |
| Field right-click menu | Right-click any text or number field to **Reset To Default**, **Copy**, **Paste**, and **Clear** (**Zero** on number fields). |
| Required and Recommended | Empty fields that the current Mode needs show **Required** in red. Fields that are optional but speed things up show **Recommended** in yellow. |
| Update Evaluated Verts On Re-Eval | Subdue, Schmear, and Blubber. If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on the deformer. New Evaluated Verts or Flood Verts replace painted weights. Repel's is called Update Components On Re-Eval. |
| Naming | Names new deformers with the Name field instead of a number, so ‘tail’ makes ‘subdue_tail’. **Rename** applies it to the deformers selected in the channel box. |
| Frame Range | The frames evaluated. **Playback Range** uses the time slider's range, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. **Set** sets that field to the current frame. Cached tools also have **Blend Start/End**, which keys the envelope in and out over that many frames. |
| Load Parameters From Selection (Frame Range) | Sets the Frame Range and Blend Start/End to the ones the deformer selected in the channel box was made or last updated with. With Script Jobs on, this also happens when the selection changes. |
| Update Cache From Frame Range | Updates the deformers selected in the channel box to fit the Frame Range above. Frames outside it get dropped, and if possible, only new frames get evaluated from the animation. Subdue evaluates the whole range again. |
| Re-Bake + Re-Eval and Re-Eval | Repel, Subdue, Schmear, Blubber, and Whiplash. See [Re-Bake + Re-Eval](#re-bake--re-eval). |

### Re-Bake + Re-Eval

Repel, Subdue, Schmear, Blubber, and Whiplash bake the animation when they're created, so they have two buttons for updating them:

- **Re-Bake + Re-Eval** bakes the animation again and re-evaluates the deformation with the current parameters, such as after the animation changes.
- **Re-Eval** applies new parameters without baking the animation again. It doesn't pick up animation changes. On Schmear, it only works on Advanced Smears, so it's hidden in Simple mode.

Both run on the deformers selected in the channel box, or on the selected mesh's only one of that tool. Arc Rider has one **Re-Eval** button, which updates the selected Arc Riders to match the current animation, or all of them with none selected.

When the UI parameters differ from the deformer's saved ones, the **Re-Evaluate Parameters Conflict** dialog asks which to use:

- **Re-Eval From Deformer Parameters**: Each deformer keeps its own parameters. The UI is then filled with the parameters of the first one.
- **Re-Eval From UI Parameters**: Applies the parameters in the UI to every selected deformer.

Whiplash isn't a deformer, so its first button says **Re-Eval From Node Parameters**.

### Shift-Selected Frame Ranges

Each baked deformer saves the frame range it was made or last updated with, and Re-Bake + Re-Eval uses it. To change a deformer's range for good, use **Update Cache From Frame Range**.

With a range shift-selected on the time slider, a **Frame Range Selected** dialog asks whether to run on it instead:

- **Creating** a baked deformer, an Arc Rider, or a Bake-N-Blend, plus **Select High Frequency Vertices** and **Update Cache From Frame Range**: The selected range, or the Frame Range in the UI. A selected range is saved on the deformer as Custom.
- **Re-Bake + Re-Eval** and Arc Rider's **Re-Eval**: The selected range, or each deformer's saved range. Re-Eval on the other tools doesn't bake, so it doesn't ask.
- **Set**: Fills both Start and End with the selected range.

## Tear Off

A torn off tool opens in its own window, which can be resized and docked to the left or right side of Maya. It leaves a closed, faded toolbar in its place in the main UI. Tear a tool off from:

- The Tear Off button on its toolbar, or **Tear Off <Tool>** in its right-click menu.
- The AnimPolish shelf button's right-click menu, which lists every tool under ‘Deformers’ and ‘Workflows’.
- `ui.tear_off('Schmear')`. See [API](AnimPolish-API).

The window has the Common Buttons at the top, minus the ones that don't apply to that tool. Under them is a bar with the tool's name and its toolbar buttons, with **Reattach To Main UI** in place of Focus, +, and Tear Off.

Closing the window, or **Reattach <Tool> To Main UI**, puts the tool back in the main UI with current parameters. A torn off window stays open when the main UI closes, and reopens docked or floating where it was left.

## Settings and UI State

See [Settings and Menus](AnimPolish-Settings-and-Menus) for every setting.

- **Remember UI State**, in Settings > UI Behavior, saves the state of the UI (open tools, fields, and menus) when it closes, and restores it next time. Names, frame ranges, and vertex lists belong to one scene, so they aren't saved.
- **General > Reset UI State** also resets torn off tools, and leaves their windows open. Settings from the Settings window are not affected.
- To reset one tool, use the Reset button on its toolbar. To reset one field, right-click it and choose **Reset To Default**.
- **UI Drawing Style**, in Settings > Appearance: **Rounded Modern** uses AnimPolish's own fonts, colors, and rounded buttons. **Maya Classic** uses Maya's own look, with a few formatting fixes, the logo, and the toolbar buttons. **Safe Mode** is the UI almost exactly as Maya draws it, with no emojis or logo, and each tool's toolbar buttons moved inside the tool.

## Compatibility Wizard

The Compatibility Wizard (‘star’ icon) walks through the settings that speed up launching or fix display quirks, one step at a time. Open it from **Help > Compatibility Wizard**, the **Compatibility Wizard** button in the Settings window, or **Open Compatibility Wizard** on the loading screen.

- **Steps:** UI Drawing Style, Shade Open Sections, Emojis, Error/Warning Status Bar Colors, Viewport Messages, Launch Docked, and UI Scale and Font Scale. The UI Drawing Style step shows each style's launch time on your machine, measured from your launches or estimated.
- **Apply** saves that step's settings. Settings that change the look rebuild the UI. The button next to each setting opens it in the Settings window.
- Shade Open Sections, UI Scale, and Font Scale are only available in the Rounded Modern UI Drawing Style.

Two popups offer the wizard:

- **Long Launch Detected**: When the UI takes 10 seconds or more to launch, or every 10th launch when the last 10 launches average 10 seconds or more.
- **OS Compatibility Check**: The first time the UI opens on an operating system other than Windows 11.

**Don't Ask Again** closes the popup and turns it off. Turn them back on with **Long Launch Popup** and **OS Compatibility Popup** in Settings > UI Behavior. Launch times are saved in `launch_times.json` in the User Data Folder.

## The anipol_Grp Group

The duplicates, caches, and helper objects AnimPolish makes go in the `anipol_Grp` group at the top of the outliner, with a group per tool inside, like `anipol_smear_Grp` or `anipol_glue_Grp`. Most of these groups are hidden, since they only hold copies the tools read from. The Flutter, Arc Rider, and Sculpt groups stay shown, since they hold controls, arcs, and sculpt meshes.

To select a tool's group, use **Select <Tool> Transform Group** in its toolbar right-click menu. To select the hidden nodes of one deformer, use **Select Hidden Transforms From Selection** in the right-click menu of the Common Button, **Select All Polished Meshes**.
