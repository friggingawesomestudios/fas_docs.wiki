
Every AnimPolish deformer has a weight map, and so do Maya's own deformers. The **Paint Deformer Weights** shortcut button lists the deformers on the selected mesh and opens Maya's paint tool on the one you pick, and the **Weights** menu edits a map without painting.

## Paint Deformer Weights

Clicking Paint Deformer Weights always opens a list of the deformers on the selected mesh, even if there's only one, and paints the one you pick. It never paints right away. With more than one mesh selected, each mesh's deformers are listed under its name. It opens even with nothing selected or nothing to paint, so the options are always there. With Sticky Mods selected, it lists just those, even on different meshes. With no mesh selected, it lists the deformers on the mesh of the selected deformer, or the one picked in the channel box.

- AnimPolish deformers are listed by their attribute name, and each sculpt gets its own entry. Sticky Mods and other soft mods are listed by their handle's name.
- A deformer with more than one map gets a submenu, with its main weights map first.
- The map being painted has a check mark.
- Deformers Maya can't paint are greyed out. If AnimPolish can move them so Maya can paint them, the list has a **Fix Stack So Maya Can Paint Them** item.
- Right-click the button for the same list as a menu.

### Paint Options

These are at the bottom of the list, and in the Weights menu. Changing one saves it and closes the list. They're kept with the UI state. AnimPolish deformers and Sticky Mods are always listed, and the list shows how many deformers the options hid.

| Option | Default | Description |
| --- | --- | --- |
| Include Referenced Deformers | Off | Lists deformers from a referenced file, such as the rig's own. Once anything is added on top of a referenced mesh, Maya can't paint them anymore, so they're greyed out. |
| Include Pre-Skin Deformers | Off | Lists deformers below the skinCluster in the deformer stack, such as a rig's corrective blend shapes. |
| Include Non-AnimPolish Deformers | On | Lists deformers that AnimPolish and Sticky Mod didn't make, such as clusters and delta mushes. |
| Categorize | Off | Groups the list by deformer type, such as Blend Shape, Cluster, and Soft Mod. Each group follows the Sort order. |
| Sort | Deformation Order | **Deformation Order** goes from the top of the deformer stack down, like INPUTS in the channel box. **Alphabetical** goes by name. |

## Which Map

The Weights menu works on the deformer selected in the channel box. Any of these picks it:

- A tool's attribute on the mesh, like a sculpt or an Iron. A sculpt paints its own target weights, so parts of it can be painted out.
- A deformer opened under INPUTS in the channel box, or one of its attributes. A blendShape target picks that target's map.
- A deformer, Sticky Mod, or deformer handle selected in the scene.
- A sculpt mesh with a Blend Sculpt engaged.

While a map is being painted, the Weights menu works on that map instead.

## Weights Menu

| Item | Description |
| --- | --- |
| Paint Deformer Weights | Lists the deformers on the selected mesh to pick one to paint. Same as the shortcut button. See [Paint Deformer Weights](#paint-deformer-weights). |
| Paint Options | The options for that list. See [Paint Options](#paint-options). |
| Select Deformer From Paint Tool | Selects the deformer of the map being painted, and switches to the Select tool. |
| Invert | Inverts the map, so 0 becomes 1 and 1 becomes 0. |
| Copy | Copies the weights of the map. |
| Paste | Pastes the copied weights onto the map, combined according to Paste Mode. Works across meshes, as long as the vertex count matches, and across Maya sessions. |
| Paste Mode | How pasted or imported weights combine with the existing weights: Replace, Add, Subtract, Multiply, or Max. |
| Flood Selected: 0 / 1 | Sets the selected vertices to 0 or 1. |
| Flood Mesh: 0 / 1 | Sets the entire map to 0 or 1. |
| Flood Selected: 1 / Unselected: 0 | Sets the selected vertices to 1 and all others to 0, then smooths the map according to the Multi-Flood Smooth count. |
| Multi-Flood Smooth | Floods the Smooth operation on the map multiple times, then puts your brush settings back. The option box sets how many times. 10 by default. |
| Mirror | Mirrors the map from one side of the mesh to the opposite side, in the direction picked, IE: +X to -X. Works on symmetrical meshes, even while posed, since it matches vertices on the undeformed mesh. On a mesh read from a cache, it goes by the mesh's world space pose on the current frame, so it only comes out right on a frame where the mesh is symmetrical across the axis, and it warns. |
| Export Weights | Saves the weights of the map to a .json file. |
| Import Weights | Loads weights from a file onto the map, combined according to Paste Mode. The vertex count needs to match the mesh they were exported from. |
| Invert Component Selection | Inverts the vertex, edge, or face selection. If nothing is selected, selects all vertices. |
| Transfer Map To All Sculpt P2P Maps | Copies the map of the selected P2P sculpt onto all other P2P sculpts of the same P2P Lv on this mesh. |

Paste Mode and the Multi-Flood Smooth count are saved in Maya's prefs.

## Extra Tips

- Selecting vertices before creating a tool floods its map to those vertices for you, smoothed by the tool's Smooth Map. The Weights menu is for changing the map after.
- Copy and Paste work through a file in your temp folder, so a map copied in one Maya can be pasted in another.
- The paint tool only works with the mesh selected, not the deformer, so Select Deformer From Paint Tool leaves the paint tool.
