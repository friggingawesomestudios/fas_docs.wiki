<!-- contents -->
**Contents**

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
- [The anipol_Grp Group](#the-anipol_grp-group)
<!-- /contents -->

The AnimPolish UI opens docked to the side of Maya. From the top down, it has the menus (**General**, **Weights**, **Utilities**, **Attrs**, and **Help**), the Common Buttons pill, then two tabs: **Deformers**, for tools that create deformers on meshes, and **Workflows**, for workflows that support the deformation tools. Each tool opens and closes from its toolbar, which has small icon buttons for that tool's UI, utilities, and help. Any tool can also be opened in its own window.

## Tooltips and Help

- Hover over any button, field, menu item, or toolbar icon to see what it does. The same text shows in Maya's Help Line at the bottom of the window. **Help Messages On UI Hover** and **Help Messages On Menu Hover**, in Settings, turn the popups off.
- Each tool's basic use and extra tips are in its **Quick Help** window. Open it with **Open <Tool> Quick Help**, from the ? icon on the tool's toolbar or the toolbar's right-click menu. The window can be resized taller.
- **Help > Getting Started** opens the window of essential tips that shows the first time AnimPolish opens. It shows one tip and picture at a time, with arrows to step through them. **Watch Walkthrough Video** opens the walkthrough video, with instructions for each tool.
- A **Random Tip** shows on the loading screen while AnimPolish opens. **New Tip** shows another, and **Open In New Window** opens it in its own window. **Help > Random Tip** opens that window at any time, starting on the last tip from the loading screen the first time.
- Middle-click any button to print its Python command in the Script Editor, for shelf buttons and scripts. See [API](AnimPolish-API).

## Toolbars

Each tool's toolbar opens and closes it. Many tool-specific utilities are available by clicking the wrench button on its toolbar, if applicable. Each toolbar contains other buttons for manipulating that tool's UI and accessing help documentation. These features can also be accessed by right-clicking the toolbars.

The toolbar of an open tool shows eight icon buttons, and a closed one shows them while the mouse is over it. Every toolbar shows all eight. Ones that don't apply to a tool are grayed out, and their tooltip ends in ‘(N/A to this tool)’.

| Button | Description |
| --- | --- |
| Toolbar Menu | On the left end. Opens this toolbar's options. They're also at the bottom of its right-click menu. |
| Focus | Opens this tool and closes the others on this tab. |
| + | **Force Open (Ignore OOAT Focus)**. Opens this tool without closing others, even with One-At-A-Time UI Focus on. Grayed out while the tool is open. |
| Tear Off | Opens this tool in its own window, which can be docked. See [Tear Off](#tear-off). |
| Reset | **Reset <Tool> To Defaults**. Puts this tool's parameters back to their defaults, apart from its mode buttons. Nothing in the scene changes. |
| Load Parameters From Selection | The eyedropper. Fills this tool's parameters from the channel box selection, or from a relevant selected transform. Sub-tools keep their parameters, since they have their own Load Parameters buttons. Grayed out on Deformer Overview, Shader Colors, Bake-n-Blend, and Cache Pipeline. |
| Utilities | The wrench. Opens this tool's utilities. Only Sculpt, Sticky Mod, and Flutter have them. |
| ? | Opens **Open <Tool> Quick Help**, **Open <Tool> Documentation Page** (its page in this wiki), and **Open <Tool> API Page**. |

**Buttons On Active Toolbars**, in Settings and in the Toolbar menu, shows or hides the icon buttons on every toolbar. With the UI Drawing Style on ‘Maya Native - Emulated’, all eight sit on the right end of the toolbar. With ‘Maya Native - True’, the buttons sit in a row at the top of each open tool instead, and right-clicking that row opens the toolbar's menu.

### Toolbar Right-Click Menu

Right-click a tool's toolbar for every icon button's menu in one place:

- **Utilities**: The tool's utilities, for Sculpt, Sticky Mod, and Flutter.
- **Toolbar**: **Reset <Tool> To Defaults**, **Load Parameters From Selection**, **Select <Tool> Transform Group** (grayed out when the scene doesn't have one), **Expand Sub-Tools**, **Collapse Sub-Tools**, **Focus <Tool>**, **Force Open (Ignore OOAT Focus)**, **Tear Off <Tool>**, the **One-At-A-Time UI Focus** submenu, and **Buttons On Active Toolbars**.
- **Help**: The same three items as the ? button.

**Expand Sub-Tools** opens the tool and every sub-tool in it, and **Collapse Sub-Tools** closes every sub-tool in it. Right-click a tab for **Expand All Tools** and **Collapse All Tools**.

### Sub-Toolbars

The sub-tools inside a tool, such as Naming or Frame Range, have smaller toolbars with four icon buttons: Focus and + on the left, and Reset and Load Parameters From Selection on the right. Their right-click menu has the same four items.

- **Focus** opens the sub-tool and closes the others in this tool. Other tools stay as they are.
- **Reset** and **Load Parameters From Selection** only change that sub-tool's parameters, and leave the rest of the tool as it is. They're grayed out on sub-tools with nothing to reset or load, such as Sticky Mod's Naming and Flutter's Presets.
- **Load Parameters From Selection** reads from what that sub-tool works on: the deformer selected in the channel box for Frame Range and Naming, the blend on a selected sculpt mesh for Blend Sculpt, a selected lattice or the mesh it's on for Silhouette Lattice, the selected arc for Arc Display, and the selected Flutter system for Constraint.

### One-At-A-Time UI Focus

Set in Settings, or in the One-At-A-Time UI Focus submenu of any toolbar's right-click menu. Opening a toolbar closes the others at its level, and scrolls the open one to the top.

- **Main Toolbars**: Works on the tools on each tab.
- **Sub-Toolbars**: Works on the sub-tools inside a tool.
- **Both**: Works on both. This is the default.
- **None**: Turns it off.

Force Open, the + button, opens a tool or sub-tool without closing the others.

## Channel Box Selection

Many tools rely on selecting keyable AnimPolish attributes in the channel box, such as painting deformer weights. Every deformer tool adds a keyable attribute to the mesh, usually from 0 to 1, like ‘Sculpt | Fr 12 1’, ‘Iron 1’, or ‘Smear 1’. That attribute is how you control the tool:

- Key it to blend the deformation in and out, or lower it to reduce it.
- Select it in the channel box to paint its weights, mute it, delete it, duplicate it, rename it, Re-Eval it, or jump to its tool in the UI.
- Set the channel box to show ‘Nice’ names (**Channel Box > Edit > Channel Names > Nice**) to see the full names.

Sticky Mods, Flutters, and Arc Trackers are the exceptions. They have something to select in the viewport, such as the Sticky Mod, a Flutter control, or the arc, instead of an attribute.

### One Tool On the Mesh

Buttons that work on the channel box selection, such as Re-Eval, Rename, Update Blend/Hold, Re-Glue, and Load From Selected Deformer, also run with just the mesh selected when it has only one of that tool. With multiple on the mesh, nothing runs until one is selected in the channel box. A selected custom attribute that doesn't belong to that tool stops it too. Delete buttons, including the Common Button **Delete AnimPolish Systems**, only run on what's selected in the channel box or the scene, so selecting a mesh alone never deletes a tool.

## Button Colors

Button colors follow a loose logic:

- **Green**: Primary. The main feature of a tool.
- **Blue**: Secondary. Featured buttons used often in their tool.
- **Tan**: Tertiary/Utilities.
- **Purple**: Modifying fields or data, such as loading fields, selecting files, and renaming.
- **Orange**: Bulk actions and muting.
- **Pink**: Unique features.
- **Red**: Deleting.

A Colorblind palette, ‘Colorful - Colorblind Safe’, is available in the Color Palette menu in Settings.

## Common Buttons

The Common Buttons are the round buttons in the pill at the top of the UI, so they're available on both tabs. They run on whatever is selected in the channel box or the scene, no matter which tool is open. Some Common Buttons have small arrows on the right, indicating they can be right-clicked for extra features. Every one can be right-clicked for its own action.

The **Common Buttons** section of Settings hides the pill (**Show Common Buttons**), hides any of the buttons, scales them, and lets them wrap to two rows. Torn off tool windows always show them, though they leave out buttons not relevant to that tool, such as Jump To Associated UI Section.

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes, to quickly jump between maps. Right-click for the same list as a menu, with **Paint Deformer Weights Options**. See [Weights](AnimPolish-Weights). |
| Sculpt Geometry Tool | Activates Maya's Sculpt Geometry Tool. Right-click for Maya's sculpt brushes. |
| Delete AnimPolish Systems | Deletes the AnimPolish deformers selected in the channel box, along with their keys and associated nodes. Also works on selected AnimPolish transforms (Sticky Mods, Flutter controls, Arc Trackers, etc.). Delete sculpts on their own, without other attributes selected. A P2P Envelope selected in the channel box deletes its whole P2P level. |
| Toggle Show/Hide Data | Shows or hides the data nodes of AnimPolish deformers in the channel box, attribute editor, and node editor, for the selected meshes, or the selected Sticky Mods and Flutters. If deformers are selected in the channel box, only those get toggled. With nothing selected, it runs on every AnimPolish deformer, Sticky Mod, and Flutter in the scene. See the right-click menu below. |
| Duplicate Deformer/s | Copies the deformers selected in the channel box, such as a Sculpt, Smear, or Iron, or the selected Sticky Mods, Flutters, clusters, soft mods, and nonlinears. Each copy gets the same parameters, keys, and painted maps, and is placed at the top of the deformer stack. See [Duplicate Deformer/s](#duplicate-deformers). |
| Toggle Mute Deformer/s | Mutes or unmutes all AnimPolish deformers on the selected meshes, or on all meshes if nothing is selected. Pre-existing deformers, and anything muted by Bake-n-Blend, are not affected. Also works on selected AnimPolish transforms (Sticky Mods, Flutter controls, etc.). Right-click for **Mute** and **Unmute**, which don't toggle. |
| Jump To Associated UI Section | For the deformer selected in the channel box, or the selected AnimPolish transform, focuses the UI on the tool that created it. |
| Select All Polished Meshes | Selects all meshes with AnimPolish deformers on them. See the right-click menu below. |
| Settings | Opens the [Settings](AnimPolish-Settings-and-Menus) window. |

**Toggle Show/Hide Data** right-click menu:

- **Show Data** and **Hide Data**: Show or hide the data nodes for the selected meshes or deformers, without toggling.
- **All Hide Data Checkboxes: On** and **Off**: Tick or untick every tool's Hide Data checkbox.
- **Never Hide Data**: The same setting as in Settings. Every AnimPolish tool leaves its data nodes visible, and the Hide Data checkboxes get grayed out.

**Select All Polished Meshes** right-click menu:

- **Select Deformer/s From Attribute**: Selects the deformer nodes associated with the attribute selected in the channel box, or of the selected Sticky Mods or Flutter controls.
- **Select Hidden Transforms From Selection**: Selects the hidden copies and groups AnimPolish keeps in `anipol_Grp` for the attributes selected in the channel box, or for a selected mesh with only one valid target. Grayed out when there's nothing to select.
- **Select Meshes With Non-Referenced Deformers**: Selects all meshes with deformers added in this scene, rather than ones that came in with a reference.
- **Select Sticky Mods On Selected Meshes**: Selects all Sticky Mods on the selected meshes.

To copy, paste, blend, and zero attribute values, use the [Attrs menu](AnimPolish-Attrs-Menu).

### Duplicate Deformer/s

Duplicates Sculpts, Irons, Inflates, Glues, Repels, Subdues, Smears, Jiggles, Transform Jiggles, Sticky Mods, Flutter systems, and Maya's clusters, soft mods, and nonlinears. Deformers selected in the channel box come first. With none selected there, it duplicates the selected Sticky Mods, Flutter controls, and Maya deformers. The copies are selected when it's done.

- A Sculpt copy is made on the same frame, or the same P2P level. If other deformers sit on top of that P2P level, it asks to **Move To Top** first, since a level can't be split, and moving it can change the mesh.
- A Glue To Mesh copy is glued to the same mesh, on the frame the original was made on.
- Smear, Subdue, Repel, and Jiggle copies reuse the original's bake, so nothing is baked again.
- Transform Jiggle copies are baked again, on top of the original.
- Sticky Mod copies sit on the same vertex, use the Naming parameters from the Sticky Mod tool, and bring their Transform Jiggles with them.
- A Flutter copy is the whole system, even with only one section's control selected. It's named with the next number, like ‘flutter2’, and gets the same meshes, placement, attribute values, keys, maps, and constraint.

A Smear, Subdue, Repel, or Advanced Jiggle copy goes on top of the deformer stack, and its cache holds the whole mesh as it was when baked. If other deformers sit on top of the original, it asks to **Continue** or **Cancel**, since the copy would override them.

## Common Controls

Most tools share these.

| Control | Description |
| --- | --- |
| Smooth Map | When a tool runs on selected vertices, or on the vertices in its fields, all other vertices are flooded to 0, and the map is smoothed this many times. 0 leaves a hard edge. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. Grayed out while Never Hide Data is on. |
| Evaluated Verts | Repel, Subdue, Smear, and Jiggle only. Optional. If filled, only these vertices get worked on, and all other vertices get flooded to 0. These tools run on selected meshes, so load vertices here instead of selecting them. |
| Flood Verts | Optional. If filled, the new deformer's map is flooded to 1 on these vertices and smoothed by Smooth Map. On Repel, Subdue, Smear, and Jiggle, an empty field floods the Evaluated Verts instead. Glue's is called Source Flood Verts. |
| Field buttons | **Load** loads the selected vertices into the field. Selected edges and faces load their vertices, and a selected mesh or curve loads all of its vertices or CVs. The arrow button next to it opens **Select In Scene**, **Load From Selected Deformer** (the vertices saved on the deformer selected in the channel box), and **Clear**. |
| Field right-click menu | Right-click any text or number field to **Reset To Default**, **Copy**, **Paste**, and **Clear**. In number fields, Paste only takes a number, and Clear sets the field to 0, or as close as it allows. |
| Required and Recommended | Empty fields that the current Mode needs show **Required** in red. Fields that are optional but speed things up show **Recommended** in yellow. |
| Update Evaluated Verts On Re-Eval | Subdue, Smear, and Jiggle. If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on the deformer. If they changed, the weights get flooded again, which replaces painted weights. Repel's is called Update Components On Re-Eval. |
| Naming | A sub-tool with the Name field. Names new deformers with this text instead of a number, so ‘tail’ makes ‘subdue_tail’. **Rename** applies it to the deformers selected in the channel box, and **Clear** empties the field. |
| Frame Range | A sub-tool. **Playback Range** uses the time slider's range, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. **Set** sets that field to the current frame. Cached tools also have **Blend Start/End**, which keys the envelope in and out over that many frames. |
| Load Parameters From Selection (Frame Range) | The eyedropper on the Frame Range sub-toolbar. Sets the Frame Range and Blend Start/End to the ones the deformer selected in the channel box was made or last updated with. With Script Jobs on, this also happens when the selection changes. |
| Update Cache From Frame Range | At the bottom of the Frame Range sub-tool of cached tools. Updates the deformers selected in the channel box to fit the Frame Range above. Frames outside it get dropped, and if possible, only new frames get evaluated from the animation. Subdue evaluates the whole range again. |
| Re-Bake + Re-Eval and Re-Eval | Repel, Subdue, Smear, Jiggle, and Transform Jiggle. See [Re-Bake + Re-Eval](#re-bake--re-eval). |

### Re-Bake + Re-Eval

Repel, Subdue, Smear, Jiggle, and Transform Jiggle bake the animation when they're created, so they have two buttons for updating them:

- **Re-Bake + Re-Eval** bakes the animation again and re-evaluates the deformation with the current parameters, such as after the animation changes.
- **Re-Eval** applies new parameters without baking the animation again, so it's faster. It doesn't pick up animation changes. On Smear and Transform Jiggle, it only works on Advanced ones, so it's hidden in Simple mode.

Both run on the deformers selected in the channel box, or on the selected mesh's only one of that tool. Keys, names, and painted weights are preserved. Arc Tracker has one **Re-Eval** button, which updates the selected Arc Trackers to match the current animation, or all of them with none selected.

If the deformer you're re-evaluating was created with different parameters than the UI's current state, the **Re-Evaluate Parameters Conflict** dialog asks which parameters to use:

- **Re-Eval From Deformer Parameters**: Each deformer keeps its own parameters. The UI is then filled with the parameters of the first one.
- **Re-Eval From UI Parameters**: Applies the parameters in the UI to every selected deformer.

### Shift-Selected Frame Ranges

When creating or Re-Baking baked deformers, or when setting Start and End in Frame Range sub-tools, shift-selected time slider ranges are respected. Each baked deformer saves the frame range it was made or last updated with, and Re-Bake + Re-Eval uses it unless a range is shift-selected. To change a deformer's range for good, use **Update Cache From Frame Range**.

With a range shift-selected on the time slider, a **Frame Range Selected** dialog asks whether to run on it instead. Closing the dialog cancels, and nothing is asked if the selected range already matches.

- **Creating** a baked deformer, an Arc Tracker, or a Bake-n-Blend, plus **Select High Frequency Vertices** and **Update Cache From Frame Range**: The selected range, or the Frame Range in the UI. A selected range is saved on the deformer as Custom.
- **Re-Bake + Re-Eval** and Arc Tracker's **Re-Eval**: The selected range, or each deformer's saved range. Re-Eval on the other tools doesn't bake, so it doesn't ask.
- **Set**: Fills both Start and End with the selected range, or just sets that field to the current frame.

## Tear Off

Right-click the AnimPolish shelf button to open any tool in its own window, without opening the main UI. You can also detach any tool from the main UI with the Tear Off button on its toolbar. The window can be resized, and docked to the left or right side of Maya. A torn off tool leaves a closed, faded toolbar in its place in the main UI. Tear a tool off from:

- The Tear Off button on its toolbar.
- **Tear Off <Tool>** in its toolbar's right-click menu.
- The AnimPolish shelf button's right-click menu, which lists every tool under ‘Deformers’ and ‘Workflows’.
- `ui.tear_off('Smear')`. See [API](AnimPolish-API).

The window has the Common Buttons at the top, without Jump To Associated UI Section and Select All Polished Meshes, and with Sculpt Geometry Tool only on Sculpt. Under them is a bar with the tool's name and its toolbar buttons: Toolbar Menu, **Reattach To Main UI**, and Reset on the left, and Load Parameters From Selection, Utilities, and ? on the right. Right-click the bar for the whole toolbar menu.

Closing the window, or **Reattach <Tool> To Main UI**, puts the tool back in the main UI with current parameters. Reattach also opens the main UI if it isn't open. A torn off window stays open when the main UI closes, and reopens docked or floating where it was left.

## Settings and UI State

Under Settings, you can change the UI scale, font size, docking side, state memory, and more. See [Settings and Menus](AnimPolish-Settings-and-Menus).

- **Remember UI State** (on by default) saves the state of the UI (open tools, fields, and menus) when it closes, and restores it next time. Names, frame ranges, and vertex lists belong to one scene, so they aren't saved.
- Want to close all toolbars and reset fields? Use **General > Reset UI State**. Torn off tools are reset too, and their windows stay open. Settings from the Settings window are not affected.
- To reset one tool, use the Reset button on its toolbar. To reset one field, right-click it and choose **Reset To Default**.
- **UI Drawing Style**, in Settings > Appearance, sets how the UI gets drawn. **Rounded Modern** uses AnimPolish's own fonts, colors, and rounded buttons. **Maya Native - Emulated** uses Maya's own look, with a few formatting fixes like centered buttons, and toolbar buttons. **Maya Native - True** is the UI exactly as Maya draws it, with each tool's toolbar buttons moved to a row inside the tool. If the UI takes a long time to launch, try a Maya Native style. However, this will make the UI much less pretty.

## The anipol_Grp Group

The duplicates, caches, and helper objects AnimPolish makes go in the `anipol_Grp` group at the top of the outliner, with a group per tool inside, like `anipol_smear_Grp` or `anipol_glue_Grp`. Most of these groups are hidden, since they only hold copies the tools read from. The Flutter, Arc Tracker, and Sculpt groups stay shown, since they hold controls, arcs, and sculpt meshes.

Nothing in `anipol_Grp` is hidden from the outliner, so it can be opened to see what's in a scene, or just left closed. Hide Data doesn't change it. To select a tool's group, right-click its toolbar and choose **Select <Tool> Transform Group**, like **Select Smear Transform Group**. To select the hidden nodes of one deformer, use **Select Hidden Transforms From Selection** in the right-click menu of the Common Button **Select All Polished Meshes**.
