
The AnimPolish window opens docked to the side of Maya. It has shortcut buttons pinned above the tabs, then two tabs: **Deformers** for the tools that change the mesh, and **Workflows** for the tools that manage a shot. Each tool is a section that opens and closes, with its own Help section at the bottom.

## Channel Box Attributes

Every deformer tool adds a keyable attribute to the mesh, usually from 0 to 1, IE: `Sculpt | Fr1001_1`, `Iron 1`, or `Smear 1`. That attribute is how you control the tool:

- Key it to blend the fix in and out, or lower it to reduce the fix.
- Select it in the channel box to paint its weights, mute it, delete it, duplicate it, rename it, re-evaluate it, or jump to its section in the UI.
- Set the channel box to show 'Nice' names (**Channel Box > Edit > Channel Names > Nice**) to see the full names.

Sticky Mods, Flutters, and Arc Trackers are the exceptions. They have something to select in the viewport, such as the Sticky Mod, a Flutter control, or the arc, instead of an attribute.

## Common Buttons

The common buttons are the shortcut buttons pinned above the tabs, so they're available on both. They run on whatever is selected in the channel box or the scene, no matter which section is open. Right-click the ones with an arrow for more options. In Settings, **Common Buttons** can move them into a Common menu, hide any of them, and scale them. See [Settings and Menus](AnimPolish-Settings-and-Menus#common-buttons).

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, so you can select one to paint. Right-click for the same list as a menu. See [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights). More weight tools are in the [Weights](AnimPolish-Weights) menu. |
| Sculpt Geometry Tool | Activates Maya's Sculpt Geometry Tool. Right-click for Maya's sculpting brushes. |
| Delete AnimPolish Systems | Deletes the deformers selected in the channel box, such as Sculpts, Glues, Repels, Jiggles, and Bake-n-Blends, along with their keys and associated nodes. Also deletes any selected Sticky Mods, Flutters, and Arc Trackers. Delete sculpts on their own, without other attributes selected, and a P2P Envelope deletes its whole P2P Lv. A selected Flutter control deletes its section, and the panel, bounds cube, or envelope attribute deletes the whole system. |
| Toggle Show/Hide Data | Shows or hides the data nodes of the AnimPolish deformers on the selected meshes, and of the selected Sticky Mods and Flutter systems, in the channel box. If deformers are selected in the channel box or scene, those become the targets instead. With nothing selected, it runs on every AnimPolish deformer, Sticky Mod, and Flutter system in the scene. Right-click for **Show Data** and **Hide Data**, which don't toggle. |
| Duplicate Deformer/s | Copies the deformers selected in the channel box, or the selected Sticky Mods, Flutter systems, clusters, soft mods, and nonlinears. Each copy gets the same settings, keys, and painted maps. See [Duplicate Deformer/s](#duplicate-deformers). |
| Toggle Mute Deformer/s | Mutes or unmutes every AnimPolish deformer, Sticky Mod, and Flutter system on the selected meshes, or on all meshes if nothing is selected. Rig deformers, and anything muted by Bake-n-Blend, are not affected. Right-click for **Mute** and **Unmute**, which don't toggle. |
| Jump To Associated UI Section | Opens the section of the deformer selected in the channel box, or of the selected Sticky Mod or Flutter control, and closes the others. |
| Select All Polished Meshes | Selects every mesh with AnimPolish deformers, Sticky Mods, or Flutter systems on it. Right-click for **Select Deformer/s From Attribute**, **Select Meshes With Non-Referenced Deformers**, and **Select Sticky Mods On Selected Meshes**. |
| Modify Attributes | Copies, pastes, blends, zeroes, and does math on attribute values. Click or right-click for its menu. See [Modify Attributes](#modify-attributes). |
| Settings | Opens the [Settings](AnimPolish-Settings-and-Menus) window. |

**Select Deformer/s From Attribute** selects the deformer node of the attribute selected in the channel box, or of the selected Sticky Mods. Selected Flutter controls select their deformers.

### Duplicate Deformer/s

Duplicates Sculpts, Irons, Inflates, Glues, Repels, Subdues, Smears, Jiggles, Transform Jiggles, Sticky Mods, Flutter systems, and Maya's clusters, soft mods, and nonlinears. Deformers selected in the channel box come first. With none selected there, it duplicates the selected Sticky Mods, Flutter controls, and Maya deformers. The copies are selected when it's done.

- A Sculpt copy is made on the same frame, or the same P2P level.
- A Glue To Mesh copy is glued to the same mesh, on the frame the original was made on.
- Smear, Subdue, Repel, and Jiggle copies reuse the original's bake, so nothing is baked again.
- Transform Jiggle copies are baked again, on top of the original.
- Sticky Mod copies sit on the same vertex, use the naming options from the Sticky Mod section, and bring their Transform Jiggles with them.
- A Flutter copy is the whole system, even with only one section's control selected. It's named with the next number, IE: `flutter2`, and gets the same meshes, placement, values, keys, maps, and constraint.

A Smear, Subdue, Repel, or Advanced Jiggle copy goes on top of the deformer stack, and its cache holds the whole mesh as it was when baked. If other deformers sit on top of the original, a note asks to **Continue** or **Cancel**, since the copy would override them.

### Modify Attributes

The copied values are saved to a file in the User Data Folder (see Settings), so they work across Maya sessions. If attributes are selected in the channel box, every item only uses those. With Auto Key on, attributes that already have keys get keyed, the same as Maya's Auto Key.

| Item | Description |
| --- | --- |
| Copy | Saves the attribute values of the selected object. Runs on one selected object. |
| Copy Keyable | The same, with only the keyable attributes. |
| Paste | Pastes the copied values onto the selected objects. Attributes that an object doesn't have are skipped. |
| Paste Add | Adds the copied values to the current values on the selected objects. Only works on numeric attributes. |
| Paste Subtract | Subtracts the copied values from the current values on the selected objects. Only works on numeric attributes. |
| Paste Multiply | Multiplies the current values on the selected objects by the copied values. Only works on numeric attributes. |
| Paste Tween | Opens a slider that blends the selected objects from their current values toward the copied values. Type past 0 or 100 in the field to overshoot. |
| Multi-Object Copy | Saves the keyable attribute values of every selected object, so Multi-Object Paste can put them on other objects. |
| Multi-Object Paste | Pastes the attributes saved with Multi-Object Copy onto the selected objects, matched by the Multi-Object Paste Mode. |
| Multi-Object Paste Mode | **By Names** pastes onto selected objects with the same names, ignoring namespaces, so it works across rigs. With nothing selected, it pastes back onto the objects they came from. **By Selection Order** pastes the first copied object onto the first selected one, and so on. |
| Zero | Resets the keyable attributes on the selected objects to their default values. |
| Invert | Flips the sign of the attributes selected in the channel box. |
| Round | Rounds the attributes selected in the channel box to whole numbers. |
| Average | Sets the attributes selected in the channel box to their average across the selected objects. With one object, its selected attributes are averaged together, like evening out scale. |
| Attribute Math Tools | Opens a window that does math on the attributes of the selected objects. See [Attribute Math Tools](#attribute-math-tools). |

AnimPolish's own cache tags and tool links are not copied or pasted.

#### Attribute Math Tools

Changes the attributes selected in the channel box, or every keyable number attribute when none are selected, on the selected objects. Each **Apply** is one undo. Switches, enums, and locked or connected attributes are skipped. With Auto Key on, attributes that already have keys get keyed.

| Control | Description |
| --- | --- |
| Mode | **Replace** sets the attributes to the Value. **Multiply** and **Divide** multiply or divide them by it. **Add** and **Subtract** add or subtract it. Each mode remembers its own Value and Amount. |
| Value | The number the Mode uses. The buttons under it set it to a common number, from -1 to 2. The reset button next to it puts the current mode's Value and Amount back to its default. |
| Amount | How much of the result to apply, from 0 to 200%, blending from the current values. 50 goes halfway, and **Default** sets it back to 100. |
| Apply | Does the math on the selected objects. |
| Extra > Reset All Modes | Puts every mode back to its default: Replace 0, Multiply 2, Divide 2, Add 0.25, and Subtract 0.25, all at 100%. |
| Extra > the rest | Everything in the Modify Attributes menu, like Zero, Invert, Round, and Average. They don't use the Value or Amount. |

## Common Controls

Most tools share these.

| Control | Description |
| --- | --- |
| Smooth Map | When a tool runs on selected vertices, or on the vertices in its fields, all other vertices are flooded to 0, and the map is smoothed this many times. 0 leaves a hard edge. |
| Hide Data | Hides the tool's extra nodes from the channel box and attribute editor. They can be shown again with the **Toggle Show/Hide Data** common button. |
| Evaluated Verts | Repel, Subdue, Smear, and Jiggle only. Optional. If filled, only these vertices get worked on, which is much faster on a big mesh, and the rest of the map is flooded to 0. These tools run on selected meshes, so load vertices here instead of selecting them. |
| Flood Verts | Optional. If filled, the new deformer's map is flooded to 1 on these vertices and smoothed by Smooth Map. On Repel, Subdue, Smear, and Jiggle, an empty field floods the Evaluated Verts instead. Glue's is called Source Flood Verts. |
| Field buttons | **Load** puts the selected vertices in the field, and selected edges and faces load their vertices. The arrow button next to it has **Select In Scene**, **Load From Selected Deformer** (the vertices saved on the deformer selected in the channel box), and **Clear**. |
| Update Evaluated Verts On Re-Evaluate | Off by default, so Re-Evaluate reuses the vertices saved on each deformer. On, it uses the current fields, and if they changed, the map is flooded again, which replaces painted weights. |
| Naming | A sub-section with the Name field. Names the new deformer with this text instead of a number. IE: `tail` makes `subdue_tail`. **Rename** applies it to the deformers selected in the channel box, and **Clear** empties the field. |
| Frame Range | A sub-section. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. **Set** puts the current frame in a field. Cached tools also have **Blend Start/End**, which keys the envelope in and out over that many frames. |
| Load Frame Range From Selected Deformer | The eyedropper next to Frame Range. Sets the Frame Range to the one the deformer selected in the channel box was made or last updated with. With Script Jobs on, it also happens when the selection changes. |
| Update Cache From Frame Range | At the bottom of the Frame Range sub-section of cached tools. Changes the deformers selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. Subdue works out the whole range again. |
| Re-Evaluate | Rebuilds a cached deformer (Repel, Subdue, Smear, Jiggle, or Transform Jiggle), or an Arc Tracker, from the current animation. Its weights, keys, name, and frame range are preserved. |

### Frame Ranges On Re-Evaluate

Each cached deformer saves the frame range it was made or last updated with, and Re-Evaluate always uses it. To re-evaluate over a different range, shift-select it on the timeline first. A dialog then asks whether to use the **Selected Range** or the **Saved Range**. To change a deformer's range for good, use **Update Cache From Frame Range**.

## The anipol_Grp Group

The duplicates, caches, and helper objects AnimPolish makes go in the `anipol_Grp` group at the top of the outliner, with a group per tool inside, IE: `anipol_smear_Grp` or `anipol_glue_Grp`. Most of these groups are hidden, since they only hold copies the tools read from. The Flutter, Arc Tracker, and Sculpt groups stay shown, since they hold controls, arcs, and sculpt meshes.

Nothing in `anipol_Grp` is hidden from the outliner, so it can be opened to see what's in a scene, or just left closed. Hide Data doesn't change it. To select a tool's group, right-click its toolbar and choose its Transform Group item, IE: **Select Smear Transform Group**.

## Button Colors

The button colors follow a loose logic. Green is the main feature of a tool. Blue is a featured button used often in its section. Tan is a utility. Purple manages data, such as loading fields, selecting files, and renaming. Orange mutes, toggles, or selects everything at once. Pink is a unique, one-off feature. Red deletes.

## Help

- Hover over any control for its instructions. The same text shows in Maya's Help Line at the bottom of the window.
- Each tool has a **Help** section at the bottom of its section, with basic use and extra tips.
- **Help > Quick Tips** opens the tips window that shows the first time AnimPolish runs.
- Middle-click any button to print its Python command in the Script Editor, for shelf buttons and scripts. See [API](AnimPolish-API).

## UI State

With Remember UI State on in Settings (the default), the open sections, field values, and menu choices are saved when the window closes, and restored the next time it opens. Names, frame ranges, and vertex lists belong to one scene, so they aren't saved. **General > Reset UI State** restores the defaults.

With One-At-A-Time UI Focus on, opening a tool's section closes the other sections on that tab and scrolls it to the top.

Right-click a tool's title bar for:

- **Reset <Tool> To Defaults**: Puts that tool's options back to their defaults. Nothing in the scene changes.
- **Load Settings From Selected Deformer**: Fills that tool's options from the one selected in the channel box, or on a selected object with only one of that tool.
- **Expand Sub-Tools** and **Collapse Sub-Tools**: Opens or closes every sub-section in it.
- **Focus <Tool>**: Opens it and closes the others on its tab.
- **One-At-A-Time UI Focus**: The same checkbox as in Settings.
- **Open <Tool> Documentation Page**: Opens its page in this wiki.

Right-click a tab for **Expand All Tools** and **Collapse All Tools**.
