
The AnimPolish window opens docked to the side of Maya. It has a pill of common buttons at the top, then two tabs: **Deformers** for the tools that change the mesh, and **Workflows** for the tools that manage a shot. Each tool is a section that opens and closes, with its own Help section at the bottom.

## Channel Box Attributes

Every tool adds a keyable attribute to the mesh, from 0 to 1, IE: `Sculpt | Fr1001_1`, `Iron 1`, or `Smear 1`. The attribute is the handle for that tool:

- Key it to blend the fix in and out, or turn it down to dial the fix back.
- Select it in the channel box to paint its weights, mute it, delete it, rename it, re-evaluate it, or jump to its section in the UI.
- Set the channel box to show Nice names (**Channel Box > Edit > Channel Names > Nice**) to see the full names.

Sticky Mods are the one exception. They're a handle in the viewport, so select the handle instead of an attribute.

## Common Buttons

The common buttons are the pill of round buttons above the tabs, so they're there on both. They work on whatever is selected in the channel box or the scene, no matter which section is open. Right-click the ones with an arrow for more. In Settings, **Common Buttons** can put them in a Common menu instead, hide any of them, and size the pill. See [Settings and Menus](AnimPolish-Settings-and-Menus#common-buttons).

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the deformers on the selected meshes to pick one to paint, even if there's only one. Right-click for the same list as a menu. See [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights). More weight tools are in the [Weights](AnimPolish-Weights) menu. |
| Sculpt Geometry Tool | Activates Maya's Sculpt Geometry Tool. Right-click for Maya's sculpting brushes, which also opens their tool settings. |
| Delete Deformer/s | Deletes the deformers selected in the channel box, along with their keys, plus any selected Sticky Mods. Delete sculpts on their own, without other attributes picked. |
| Mute Deformer/s | Mutes every AnimPolish deformer and Sticky Mod on the selected meshes, or on all meshes if nothing is selected. Click again to unmute. Rig deformers, and anything muted by Bake-n-Blend, are left alone. |
| Show/Hide Data | Hides the data nodes of the AnimPolish deformers picked in the channel box, or on the selected meshes, plus the selected Sticky Mods, from the channel box and outliner. With nothing selected, every AnimPolish deformer and Sticky Mod in the scene. If they're all hidden already, shows them again. Right-click for **Show Data** and **Hide Data**, which don't toggle. |
| Jump To Associated UI Section | Opens the section of the deformer selected in the channel box, or of the selected Sticky Mod, and closes the others. |
| Select Deformer/s From Attribute | Selects the deformer node behind the attribute selected in the channel box. |
| Select All Polished Meshes | Selects every mesh with AnimPolish deformers or Sticky Mods on it. Right-click to select meshes with non-referenced deformers instead, or the Sticky Mods on the selected meshes. |
| Close All UI Sections | Closes every section on both tabs. |
| Settings | Opens the [Settings](AnimPolish-Settings-and-Menus) window. |

## Common Controls

Most tools share these.

| Control | Description |
| --- | --- |
| Smooth Map | When a tool runs on selected vertices, all other vertices get flooded to 0, and the map gets smoothed this many times. Each pass averages every vertex with its neighbors. 0 leaves a hard edge. |
| Hide Data | Keeps the tool's extra nodes out of the outliner, channel box, and attribute editor. They can still be found through the node editor, and shown again with the **Show/Hide Data** common button. |
| Custom Name | Names the new deformer with this instead of a number. IE: `tail` makes `subdue_tail`. **Rename** gives it to the deformers selected in the channel box. |
| Flood Verts / Flood Vertices | **Load** puts the selected vertices in the field. If it's filled, only those vertices get weight on the new deformer's map, smoothed according to Smooth Map. **Clear** empties it. |
| Frame Range | **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. **Set** puts the current frame in a field. |
| Re-Evaluate | Rebuilds a cached deformer (Subdue, Smear, or a Baked Smooth Iron) from the current animation, keeping its weights, keys, and name. |

## Button Colors

The button colors follow a loose logic. Green is the main feature of a tool. Blue is a featured button used often in its section. Tan is a utility. Purple manages data, such as loading fields, picking files, and renaming. Orange mutes, toggles, or selects everything at once. Pink is a unique, one-off feature. Red deletes.

## Help

- Hover over any control for its instructions. The same text shows in Maya's Help Line at the bottom of the window.
- Each tool has a **Help** section at the bottom of its section, with basic use and extra tips.
- **Help > Quick Tips** opens the tips window that shows the first time AnimPolish runs.
- Middle-click any button to print its Python command in the Script Editor, for shelf buttons and scripts. See [API](AnimPolish-API).

## UI State

With Remember UI State on in Settings (the default), the open sections, field values, and menu choices are saved when the window closes, and put back next time. Names, frame ranges, and vertex lists belong to one scene, so they aren't saved. **General > Reset UI State** puts everything back to the defaults.

With One-At-A-Time UI Focus on, opening a tool's section closes the other sections on that tab and scrolls it to the top.
