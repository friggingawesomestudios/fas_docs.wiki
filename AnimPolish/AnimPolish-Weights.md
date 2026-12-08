<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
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
<!-- /contents -->

# Overview

Every AnimPolish deformer has a weight map, and so do Maya's own deformers. The Common Button, **Paint Deformer Weights**, lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes, and opens Maya's paint tool on the one you choose. The **Weights** menu in the AnimPolish menu bar handles painting, editing, flooding, mirroring, and exporting/importing deformer weights, without painting by hand.

For most tools, selecting vertices before creating a deformer floods its map to those vertices, smoothed according to the tool's Smooth Map. Glue, Repel, Subdue, Schmear, and Blubber use their Flood Verts fields instead. The Weights menu is for editing the map afterwards.

# Technical Documentation

**API:** [Weights API](AnimPolish-API-Weights)

## Paint Deformer Weights

Lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes. Choose one from the list to paint it. Right-click the Common Button for the same list as a menu.

- With multiple meshes selected, each mesh's deformers are listed under its name. With Sticky Mods selected, only those are listed.
- With no mesh selected, it lists the deformers on the mesh of the selected deformer node, or of the deformer selected in the channel box.
- AnimPolish deformers are listed by their attribute name, and each sculpt gets its own entry. Sticky Mods and other soft mods are listed by the name of their handle.
- A deformer with multiple maps gets a submenu, with its main weights map first. Each Flutter system gets a submenu with its maps.
- Deformers that Maya can't paint are greyed out. If AnimPolish can move them so Maya can paint them, the list has a **Fix Stack So Maya Can Paint Them** item.

### Recent Maps

With one mesh selected, the top of the list shows the map last painted on it, with up to five more under **More Recent Maps**. They're saved per mesh on an `anipol_recentPaintMaps` node, so they're preserved with the scene. **Clear Recent Maps From Scene**, at the bottom of Paint Deformer Weights Options, clears them for the whole scene, and can't be undone.

### Paint Deformer Weights Options

The **Paint Deformer Weights Options** submenu, at the bottom of the list and in the Weights menu, determines which deformers Paint Deformer Weights lists, and in what order. AnimPolish deformers and Sticky Mods are always listed. The options are stored with the UI state.

| Option | Default | Description |
| --- | --- | --- |
| Native Map List | Off | Lists the maps the way Maya's own paint menu does, grouped by node type and named like ‘cluster1-weights’. Turns off AnimPolish's names, grouping, and Recent maps, along with the other Options. Not recommended except for advanced users. |
| Include Referenced Deformers | Off | Lists deformers from referenced meshes, such as skin clusters on a rig. Once a deformer is added on top of a referenced mesh, Maya can't paint them, so they're greyed out. |
| Include Pre-Skin Deformers | Off | Lists deformers below the skin cluster in the deformer stack, such as a rig's corrective blend shapes. |
| Include Non-AnimPolish Deformers | On | Lists deformers that AnimPolish and Sticky Mod didn't make, such as clusters and delta mushes. |
| Categorize | Off | Groups the list by deformer type, such as Blend Shape, Cluster, and Soft Mod. Each group follows the Sort order. |
| Sort | Deformation Order | The order of the deformers in the list. Deformation Order goes from the top of the deformer stack down, like INPUTS in the channel box. Alphabetical goes by name. |

## Which Map

The Weights menu runs on one map at a time. While a map is being painted, it runs on that map. Otherwise, any of these determines which map:

- A tool's attribute selected in the channel box, such as a Sculpt or Iron. A sculpt uses its own target weights, so parts of it can be painted out.
- A deformer node opened under INPUTS in the channel box, or one of its attributes. A blend shape target uses that target's map.
- A deformer node, Sticky Mod, or deformer handle selected in the scene.
- A sculpt mesh with a Blend Sculpt engaged.

## Weights Menu

The items are grouped under labeled dividers: Paint, Copy/Paste Weights, Flood, Mirror Across Symmetrical Meshes, Export/Import, and Misc.

| Item | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, Sticky Mods, or deformer nodes. See [Paint Deformer Weights](#paint-deformer-weights). |
| Paint Deformer Weights Options | Determines which deformers Paint Deformer Weights lists, and in what order. See [Paint Deformer Weights Options](#paint-deformer-weights-options). |
| Invert | Inverts the map, so 0 becomes 1 and 1 becomes 0. |
| Copy | Copies the weights of the map the selection points to. |
| Paste | Pastes the copied weights onto the map, combined according to Paste Mode. Works across meshes with the same vertex count, and across Maya sessions. |
| Paste Mode | How pasted or imported weights combine with the existing weights on the map: ‘Replace’, ‘Add’, ‘Subtract’, ‘Multiply’, or ‘Max’. |
| Flood: 0 / Flood: 1 | Sets the map to 0 or 1. |
| Flood Selected: 1 / Unselected: 0 | Sets the selected vertices to 1 and all others to 0. |
| Flood Curve Gradient 0-1 / 1-0 | Ramps the map along a curve, from 0 at the first CV to 1 at the last, or from 1 to 0. See [Flood Curve Gradient](#flood-curve-gradient). |
| Flood Gradient From Proximity | Opens a window that floods a root-to-tip gradient on meshes or curves. Useful for flooding root to tip on merged hair shell cards and such. See [Flood Gradient From Proximity](#flood-gradient-from-proximity). |
| Flood Gradient From Projection | Opens a window that floods a root to tip gradient from a projection control you place in the scene. Works on meshes and curves. See [Flood Gradient From Projection](#flood-gradient-from-projection). |
| Smooth | Smooths the map multiple times, set in the option box. The count defaults to 10. |
| Mirror | Mirrors the map from one side of the mesh to the opposite side, in the chosen direction, like ‘+X to -X’. Works on symmetrical meshes, even while posed. See [Mirror](#mirror). |
| Export Weights | Saves the weights of the map to a .json file. |
| Import Weights | Loads weights from a file onto the map, combined according to Paste Mode. The vertex count needs to match the mesh they were exported from. |
| Invert Component Selection | Inverts the vertex, edge, or face selection on the selected mesh. If no components are selected, selects all vertices. |

Paste Mode and the Smooth count are stored in Maya's prefs.

### Selected Components

With components selected on the mesh, Invert, Paste, Flood, Smooth, Mirror, and Import Weights only change those vertices. Copy and Export Weights always use the whole map.

### Flood Curve Gradient

It goes by distance along the CVs, so uneven spacing still ramps evenly. With CVs selected, only those change, and the ramp runs from the selected CV nearest the start of the curve to the one nearest the end. Maya can't paint weights on curves, so use the Flood items to edit a curve's maps.

### Gradient Window Map Menu

Both gradient windows take their map from a **Map** menu instead of the channel box or the paint tool. **Refresh** lists the maps on the selected meshes, curves, or Sticky Mods in the Map menu, the same way Paint Deformer Weights lists them. The window's **Map List Options** menu has the same [Paint Deformer Weights Options](#paint-deformer-weights-options).

The windows, titled Proximity Gradient and Projection Gradient, can be resized, and dragging one taller gives the graph more room.

### Flood Gradient From Proximity

The end of each mesh shell or curve closest to the Proximity Mesh is its root, and an end buried inside it counts as closer. Each vertex or CV gets its distance from the root along the card or curve, scaled so the tip is 1, and the graph turns that into the weight. It works on flat cards, tubes, and closed clumps.

| Control | Description |
| --- | --- |
| Map / Refresh | The map to flood, from what was selected at the last Refresh. See [Gradient Window Map Menu](#gradient-window-map-menu). |
| Proximity Mesh | The mesh to measure from, like the scalp or head. A whole body mesh works too. **Load** loads the selected mesh as the Proximity Mesh. |
| Preset | Starting curves for common maps: Smooth and Linear in both directions, Exclude Roots, and Roots Only and Tips Only, each Hard or Soft. Editing the graph switches this to ‘Custom’. |
| Graph | The weight from the root, on the left, to the tip, on the right. Click to add points and drag to move them. |
| Position / Value / Interpolation | Where the selected point sits between the root and the tip, the weight at that point, and how the curve gets from it to the next one: ‘None’, ‘Linear’, ‘Smooth’, or ‘Spline’. |
| Flip Curve | Mirrors the curve, so the root side becomes the tip side. |
| Reset Curve | Puts the selected preset's curve back. |
| Flood | Floods the gradient on the map selected in the Map menu. With vertices or CVs selected, only those change. |

Cards whose tips rest on the skin, such as bangs lying on the forehead, can come out backwards. Select a vertex on each one, use Select > Convert Selection > To Shell, click Flip Curve, and flood again.

### Flood Gradient From Projection

Floods a gradient that goes by where each vertex or CV sits in the scene, measured from a flat projection control, instead of along the mesh.

1. Select the meshes, curves, or vertices, and press **Create Projection Control**.
2. Choose the map in the Map menu.
3. Move, rotate, and scale the control to aim the gradient.
4. Press **Apply**.

Each vertex or CV gets 0 at the control's ROOT edge and 1 at its TIP edge, and the graph turns that into the weight. Past either edge, it holds that edge's value. The control stays after Apply, so it can be adjusted and applied again.

| Control | Description |
| --- | --- |
| Map / Refresh | The map to flood. See [Gradient Window Map Menu](#gradient-window-map-menu). |
| Create Projection Control | Creates a projection control around the selected meshes, curves, or vertices, and saves the selected vertices. There's one control at a time, named `gradientProjection_Guide`, so a new one replaces the old one. |
| Delete Projection Control | Deletes the projection control. |
| Preset, Graph, Position, Value, Interpolation, Flip Curve, Reset Curve | The same as in [Flood Gradient From Proximity](#flood-gradient-from-proximity), with ROOT on the left of the graph and TIP on the right. Each window keeps its own curve. |
| Apply | Floods the gradient from the projection control onto the map selected in the Map menu. With vertices selected, only those change. Otherwise only the vertices saved with the control change, or the whole map if none were saved. |

### Mirror

Mirror matches vertices on the undeformed mesh, which is why it works while the mesh is posed. With components selected, it changes those vertices and the ones across from them, so either side can be selected.

On a mesh read from a cache, it goes by the mesh's world space pose on the current frame, so it only comes out right on a frame where the mesh is symmetrical across the axis.
