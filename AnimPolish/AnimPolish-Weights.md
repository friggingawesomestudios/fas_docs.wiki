<!-- contents -->
**Contents**

- [Paint Deformer Weights](#paint-deformer-weights)
  - [Recent Maps](#recent-maps)
  - [Paint Deformer Weights Options](#paint-deformer-weights-options)
- [Which Map](#which-map)
- [Weights Menu](#weights-menu)
  - [Selected Components](#selected-components)
  - [Flood Curve Gradient](#flood-curve-gradient)
  - [Gradient Window Map Menu](#gradient-window-map-menu)
  - [Flood Gradient From Proximity](#flood-gradient-from-proximity)
  - [Flood Gradient From Projection](#flood-gradient-from-projection)
  - [Mirror](#mirror)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Every AnimPolish deformer has a weight map, and so do Maya's own deformers. The Common Button **Paint Deformer Weights** lists the deformers on the selected meshes and opens Maya's paint tool on the one you choose, and the **Weights** menu edits a map without painting.

## Paint Deformer Weights

Paint Deformer Weights lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes. Choose one from the list to paint it. The list always opens, even if there's only one deformer.

- With multiple meshes selected, each mesh's deformers are listed under its name.
- With Sticky Mods selected, only those are listed, even if they're on different meshes.
- With no mesh selected, it lists the deformers on the mesh of the selected deformer node, or of the deformer selected in the channel box.
- AnimPolish deformers are listed by their attribute name, and each sculpt gets its own entry. Sticky Mods and other soft mods are listed by the name of their handle.
- A deformer with multiple maps gets a submenu, with its main weights map first.
- Each Flutter system gets a submenu with its maps in panel order. Flutter, Flap, and Turbulence each have one map that all of their deformers share, and the other sections have one map each, such as Twist.
- The map being painted has a check mark.
- Deformers that Maya can't paint are grayed out. If AnimPolish can move them so Maya can paint them, the list has a **Fix Stack So Maya Can Paint Them** item.
- Right-click the Common Button for the same list as a menu.

### Recent Maps

With one mesh selected, the top of the list shows the map last painted on it from these menus, with up to five more under **More Recent Maps**. They're saved per mesh on an `anipol_recentPaintMaps` node in the scene, so they're there the next time the scene opens. **Clear Recent Maps From Scene**, at the bottom of Paint Deformer Weights Options, clears them for the whole scene. It can't be undone. Native Map List doesn't show Recent maps.

### Paint Deformer Weights Options

These options are in the **Paint Deformer Weights Options** submenu at the bottom of the list, and in the Weights menu. They determine which deformers Paint Deformer Weights lists, and in what order. AnimPolish deformers and Sticky Mods are always listed, and the list shows how many deformers the options hid. Changing an option closes the list. The options are stored with the UI state.

| Option | Default | Description |
| --- | --- | --- |
| Native Map List | Off | Lists the maps the way Maya's own paint menu does: a submenu per node type, with maps named like ‘cluster1-weights’. Turns off AnimPolish's names, grouping, and Recent maps, and greys out the other options. With Sticky Mods selected, it lists their meshes. Not recommended except for advanced users. |
| Include Referenced Deformers | Off | Lists deformers from referenced files, such as skin clusters on a rig. Once a deformer is added on top of a referenced mesh, Maya can't paint them, so they're grayed out. |
| Include Pre-Skin Deformers | Off | Lists deformers below the skinCluster in the deformer stack, such as a rig's corrective blend shapes. |
| Include Non-AnimPolish Deformers | On | Lists deformers that AnimPolish and Sticky Mod didn't make, such as clusters and Delta Mushes. |
| Categorize | Off | Groups the list by deformer type, such as Blend Shape, Cluster, and Soft Mod. Each group follows the Sort order. |
| Sort | Deformation Order | The order of the deformers in the list. **Deformation Order** goes from the top of the deformer stack down, like INPUTS in the channel box. **Alphabetical** goes by name. |

## Which Map

The Weights menu runs on one map at a time. Any of these determines which map:

- A tool's attribute selected in the channel box, such as a Sculpt or Iron. A sculpt uses its own target weights, so parts of it can be painted out.
- A deformer node opened under INPUTS in the channel box, or one of its attributes. A blendShape target uses that target's map.
- A deformer node, Sticky Mod, or deformer handle selected in the scene.
- A sculpt mesh with a Blend Sculpt engaged.

While a map is being painted, the Weights menu runs on that map instead.

## Weights Menu

The items are grouped under labeled dividers: Paint, Copy/Paste Weights, Flood, Mirror Across Symmetrical Meshes, Export/Import, and Misc.

| Item | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes. Same as the Common Button. See [Paint Deformer Weights](#paint-deformer-weights). |
| Paint Deformer Weights Options | The options for that list. See [Paint Deformer Weights Options](#paint-deformer-weights-options). |
| Invert | Inverts the map, so 0 becomes 1 and 1 becomes 0. |
| Copy | Copies the weights of the map. |
| Paste | Pastes the copied weights onto the map, combined according to Paste Mode. Works across meshes with the same vertex count, and across Maya sessions. |
| Paste Mode | How pasted or imported weights combine with the existing weights on the map: ‘Replace’, ‘Add’, ‘Subtract’, ‘Multiply’, or ‘Max’. |
| Flood: 0 / Flood: 1 | Sets the map to 0 or 1. |
| Flood Selected: 1 / Unselected: 0 | Sets the selected vertices to 1 and all others to 0. |
| Flood Curve Gradient 0-1 / 1-0 | Ramps the map along a Nurbs Curve, from 0 at the first CV to 1 at the last, or from 1 to 0. See [Flood Curve Gradient](#flood-curve-gradient). |
| Flood Gradient From Proximity | Opens a window that floods a root to tip gradient on hair cards combined into one mesh, or on Nurbs Curves, shaped by a curve graph. The end closest to the Proximity Mesh is the root. See [Flood Gradient From Proximity](#flood-gradient-from-proximity). |
| Flood Gradient From Projection | Opens a window that floods a root to tip gradient from a projection control placed in the scene, shaped by a curve graph. Works on meshes and Nurbs Curves. See [Flood Gradient From Projection](#flood-gradient-from-projection). |
| Smooth | Smooths the map multiple times. The count is set in the option box, and defaults to 10. |
| Mirror | Mirrors the map from one side of the mesh to the opposite side, in the chosen direction, like ‘+X to -X’. Works on symmetrical meshes, even while posed. See [Mirror](#mirror). |
| Export Weights | Saves the weights of the map to a .json file. |
| Import Weights | Loads weights from a file onto the map, combined according to Paste Mode. The vertex count needs to match the mesh they were exported from. |
| Invert Component Selection | Inverts the vertex, edge, or face selection on the selected mesh. If no components are selected, selects all vertices. |

Paste Mode and the Smooth count are stored in Maya's prefs.

### Selected Components

With components selected on the mesh, Invert, Paste, Flood, Smooth, Mirror, and Import Weights only change those vertices. With no components selected, they change the whole map. Copy and Export Weights always use the whole map.

### Flood Curve Gradient

The ramp goes by distance along the CVs, so uneven spacing still ramps evenly. With CVs selected, only those change, and the ramp runs from the selected CV nearest the start of the curve to the one nearest the end.

Maya can't paint weights on curves, so use the Flood items to edit a curve's maps.

### Gradient Window Map Menu

Both gradient windows take their map from a **Map** menu instead of the channel box or the paint tool. **Refresh** lists the maps on the selected meshes, curves, or Sticky Mods, the same way Paint Deformer Weights lists them. Opening a window lists what's selected, or keeps the last list if nothing is. Submenus become items like ‘Hurricane Flutter: Flap’, and mesh names and Categorize groups show as headers like ‘- pSphere1 -’.

The window's **Map List Options** menu has the same [Paint Deformer Weights Options](#paint-deformer-weights-options), so Native Map List and the rest change the Map menu too. With Native Map List on, each blendShape target is its own item, and maps that aren't deformer weights, like vertex colors, are left out.

The windows, titled Proximity Gradient and Projection Gradient, can be resized. Dragging one taller gives the graph more room, and each window reopens at the size it was left at.

### Flood Gradient From Proximity

On a mesh, each shell counts as one card, so vertex order doesn't matter. The end of each card closest to the Proximity Mesh is its root, and an end buried inside it counts as closer. The whole root edge of a flat card, or the whole open end of a tube, starts at 0. Each vertex gets its distance along the card's edges from the root, scaled so the tip is 1, and the curve turns that into the weight. It works on flat cards, tubes, and closed clumps.

On a Nurbs Curve, the whole curve is one strand, and the end closest to the Proximity Mesh is its root. Each CV gets its distance along the CVs from the root, scaled so the tip is 1.

| Control | Description |
| --- | --- |
| Map / Refresh | The map to flood. See [Gradient Window Map Menu](#gradient-window-map-menu). |
| Proximity Mesh | The mesh used to find each card's root, like the scalp or head. A whole body mesh works too. **Load** puts the selected mesh in the field. Required. |
| Preset | Starting curves: Smooth (0-1), Linear (0-1), Smooth (1-0), Linear (1-0), Exclude Roots (only the root vertices get 0), Roots Only - Hard and Soft (1 near the roots, 0 elsewhere), and Tips Only - Hard and Soft (1 near the tips, 0 elsewhere). Editing the graph switches it to ‘Custom’. |
| Graph | The weight from the root, on the left, to the tip, on the right. Click to add a point, drag to move one, and click the box under a point to delete it. |
| Position / Value / Interpolation | The selected point's place along the card, its weight, and how the curve gets to the next point: None, Linear, Smooth, or Spline. |
| Flip Curve | Mirrors the curve, so the root side becomes the tip side. |
| Reset Curve | Puts the selected preset's curve back. |
| Flood | Floods the gradient on the map selected in the Map menu. With vertices or CVs selected, only those change. |

The window's settings are stored in Maya's prefs.

Cards whose tips rest on the skin, such as bangs lying on the forehead, can come out backwards. To fix those, select a vertex on each one, use Select > Convert Selection > To Shell, click Flip Curve, and flood again. Only the selected cards change.

### Flood Gradient From Projection

Floods a gradient that goes by where each vertex or CV sits in the scene, measured from a flat projection control, instead of along the mesh. Works on meshes and Nurbs Curves.

1. Select the meshes, curves, or vertices.
2. Press **Create Projection Control**. A flat Nurbs square is made around the selection, facing front, with ROOT on its top edge and TIP on its bottom edge. The Map menu lists the selection's maps.
3. Choose the map in the Map menu.
4. Move, rotate, and scale the control to aim the gradient.
5. Press **Apply**.

Each vertex or CV gets how far it is from ROOT toward TIP, 0 at ROOT and 1 at TIP, and the curve turns that into the weight. Past either edge, it holds that edge's value. How far to the side it sits doesn't matter.

| Control | Description |
| --- | --- |
| Map / Refresh | The map to flood. See [Gradient Window Map Menu](#gradient-window-map-menu). |
| Create Projection Control | Makes the control around the selected meshes, curves, or vertices, as tall as the selection, on the front of its bounding box. It saves the selected vertices. There's one control at a time, named `gradientProjection_Guide`, so a new one replaces the old one. |
| Delete Projection Control | Deletes the control. |
| Preset, Graph, Position, Value, Interpolation, Flip Curve, Reset Curve | The same as in [Flood Gradient From Proximity](#flood-gradient-from-proximity), with ROOT on the left of the graph and TIP on the right. Each window keeps its own curve. |
| Apply | Floods the gradient on the map selected in the Map menu. With vertices selected, only those change. Otherwise only the vertices saved with the control change, or the whole map if none were saved. |

Since the vertices are saved on the control, Apply still works after the control is selected and moved. The control stays after Apply, so it can be adjusted and applied again.

### Mirror

Mirror matches vertices on the undeformed mesh, which is why it works while the mesh is posed. With components selected, it changes those vertices and the ones across from them, so either side can be selected.

On a mesh read from a cache, it goes by the mesh's world space pose on the current frame, so it only comes out right on a frame where the mesh is symmetrical across the axis.

## Extra Tips

- For most tools, selecting vertices before creating a deformer floods its map to those vertices, smoothed according to the tool's Smooth Map. Glue, Repel, Subdue, Smear, and Jiggle use their Flood Verts fields instead. The Weights menu is for editing the map afterwards.
