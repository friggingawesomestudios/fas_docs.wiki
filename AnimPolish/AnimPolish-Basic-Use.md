
The AnimPolish window opens docked to the side of Maya. It has shortcut buttons pinned above the tabs, then two tabs: **Deformers** for the tools that change the mesh, and **Workflows** for the tools that manage a shot. Each tool is a section that opens and closes, with its own Help section at the bottom.

## Channel Box Attributes

Every tool adds a keyable attribute to the mesh, from 0 to 1, IE: `Sculpt | Fr1001_1`, `Iron 1`, or `Smear 1`. That attribute is how you control the tool:

- Key it to blend the fix in and out, or lower it to reduce the fix.
- Select it in the channel box to paint its weights, mute it, delete it, rename it, re-evaluate it, or jump to its section in the UI.
- Set the channel box to show 'Nice' names (**Channel Box > Edit > Channel Names > Nice**) to see the full names.

Sticky Mods are the one exception. They have a handle in the viewport, so select the Sticky Mod instead of an attribute.

## Common Buttons

The common buttons are the shortcut buttons pinned above the tabs, so they're available on both. They run on whatever is selected in the channel box or the scene, no matter which section is open. Right-click the ones with an arrow for more options. In Settings, **Common Buttons** can move them into a Common menu, hide any of them, and scale them. See [Settings and Menus](AnimPolish-Settings-and-Menus#common-buttons).

| Button | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, so you can select one to paint. Right-click for the same list as a menu. See [Paint Deformer Weights](AnimPolish-Weights#paint-deformer-weights). More weight tools are in the [Weights](AnimPolish-Weights) menu. |
| Sculpt Geometry Tool | Activates Maya's Sculpt Geometry Tool. Right-click for Maya's sculpting brushes. |
| Delete Deformer/s | Deletes the deformers selected in the channel box, along with their keys, and any selected Sticky Mods. Delete sculpts separately, without other attributes selected. |
| Toggle Mute Deformer/s | Mutes or unmutes every AnimPolish deformer and Sticky Mod on the selected meshes, or on all meshes if nothing is selected. Rig deformers, and anything muted by Bake-n-Blend, are not affected. |
| Toggle Show/Hide Data | Shows or hides the data nodes of the AnimPolish deformers selected in the channel box or on the selected meshes, and of the selected Sticky Mods, in the channel box and outliner. With nothing selected, it runs on every AnimPolish deformer and Sticky Mod in the scene. Right-click for **Show Data** and **Hide Data**, which don't toggle. |
| Jump To Associated UI Section | Opens the section of the deformer selected in the channel box, or of the selected Sticky Mod, and closes the others. |
| Select Deformer/s From Attribute | Selects the deformer node of the attribute selected in the channel box. |
| Select All Polished Meshes | Selects every mesh with AnimPolish deformers or Sticky Mods on it. Right-click to select meshes with non-referenced deformers instead, or the Sticky Mods on the selected meshes. |
| Close All UI Sections | Closes every section on both tabs. |
| Settings | Opens the [Settings](AnimPolish-Settings-and-Menus) window. |

## Common Controls

Most tools share these.

| Control | Description |
| --- | --- |
| Smooth Map | When a tool runs on selected vertices, all other vertices are flooded to 0, and the map is smoothed this many times. 0 leaves a hard edge. |
| Hide Data | Hides the tool's extra nodes from the outliner, channel box, and attribute editor. They can be shown again with the **Toggle Show/Hide Data** common button. |
| Custom Name | Names the new deformer with this text instead of a number. IE: `tail` makes `subdue_tail`. **Rename** applies it to the deformers selected in the channel box. |
| Flood Verts / Flood Vertices | **Load** puts the selected vertices in the field. If it's filled, only those vertices get weight on the new deformer's map, smoothed by Smooth Map. **Clear** empties it. |
| Frame Range | **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. **Set** puts the current frame in a field. |
| Re-Evaluate | Rebuilds a cached deformer (Subdue, Smear, or a Baked Smooth Iron) from the current animation. Its weights, keys, and name are preserved. |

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
