
Lists the deformers on the meshes in the scene, grouped by mesh in deformer stack order, so you can see what's on a shot at a glance. That's everything AnimPolish added (sculpts, Sticky Mods, Wraps, Subdues, Smears, Grow/Shrinks, and Irons) plus other deformers like clusters, lattices, and skin clusters. From here you can mute, select, reorder, or delete any of it without digging through the channel box.

## Basic Use

1. Open the section, or press **Refresh List**.
2. Click a row to select it in the scene. Shift-click or Ctrl-click to select multiple. Double-click a mesh to pick everything under it.
3. Use the buttons below the list on the picked rows.

Each mesh is a row, with its deformers listed under it, the last one evaluated at the top. Each deformer shows its type in parentheses, IE: `(Sculpt)`, `(Baked Iron)`, or `(Skin Cluster)`. Muted deformers show in gray, and deformers that are keyed and on at the current frame show in yellow.

Clicking a deformer selects its mesh and picks its attribute in the channel box, so the shortcut buttons and the tool sections work on it right away. Sticky Mods, clusters, and lattices select their handle instead.

## Filters

| Control | Description |
| --- | --- |
| Meshes | **All** lists every mesh, even ones with nothing on them. **All Deformed** lists every deformed mesh, leaving out meshes whose only deformers are hidden by the list options, like skin clusters. **All Polished** is every mesh with AnimPolish or Sticky Mod deformers on it. **Selected** shows the meshes that were selected when you last pressed Refresh List. |
| Deformers | Shows only one type of deformer. **All AP** shows only AnimPolish deformers. **Non-AP** shows every other deformer on the meshes, like skin clusters, rig deformers, and plugin deformers. |
| Filter Meshes | Only shows meshes with this text in their name. |
| Filter Deformers | Only shows deformers with this text in their name or type. |

## Buttons

| Button | Description |
| --- | --- |
| Up / Down arrows | Moves the picked deformers one spot up or down their mesh's deformer stack. |
| Move To Top | Moves the picked deformers to the top of their mesh's deformer stack, so they're evaluated last. Multiple picked deformers keep their order, and sculpts sharing a blendShape move together. |
| Delete | Deletes the picked deformers and attributes, with all their nodes. A Non-AP deformer that also deforms other meshes is only taken off this mesh. |
| Sort Channel Box From Deformation Order | Puts the AnimPolish attributes on the picked meshes in the channel box in the same order as the list, so the top one is the last deformer evaluated. Pick a mesh row or any of its deformers. |
| Mute / Unmute | Mutes the picked deformers, or unmutes them if they're all muted already. Sculpts on the same mesh share a blendShape, so they mute together. |
| Mute / Unmute All | Mutes or unmutes everything in the list. With text in a Filter, only the deformers shown are affected. |
| Jump To Section | Opens the Deformers tab section of the first picked deformer. |
| Select Deformers | Selects the deformer nodes behind the picked rows. |
| Show Data / Hide Data | Shows or hides the extra nodes of the picked AnimPolish deformers in the channel box and outliner, the same as each tool's Hide Data checkbox. |
| Launch Maya's List All Inputs Window | Opens Maya's List of input operations window for the first picked mesh, where deformers can also be dragged into a new order. Deformers with their data hidden don't show in it. |

Deformers muted by Bake-n-Blend are left alone by the mute buttons, so they stay muted until Bake-n-Blend unmutes them.

## Deformer List Options

| Option | Default | Description |
| --- | --- | --- |
| Show Deformer Type | On | Shows what each deformer is after its name, like (Sculpt) or (Skin Cluster). |
| Show Keyed Range | Off | Shows the first and last key of each deformer in a second set of parentheses, like (1001-1024). AnimPolish deformers use their attribute on the mesh. Sticky Mods and Non-AP deformers use their envelope. |
| Show Referenced Deformers | Off | Shows deformers that come from a referenced file, like the skin clusters and blend shapes in a referenced rig. |
| Show Skin Clusters | Off | Shows skin clusters. |
| Show Front-Of-Chain Blend Shapes | Off | Shows blendShapes that have a skin cluster after them in the stack, like a rig's face shapes. BlendShapes with no skin cluster after them always show, as do AnimPolish sculpts. |
| Show Namespaces On Name Conflict | On | Shows the namespace on names that would look the same without it, like the same rig loaded twice. |
| Always Show Namespaces | Off | Shows namespaces on everything. |
| Gray Out Muted Deformers | On | Muted deformers show in gray. |
| Highlight Active On Current Frame | On | Deformers that are keyed and above 0 on the current frame show in yellow. Updates when the frame changes, and when playback stops. |
| Select In List Selects In Scene | On | Clicking rows also selects them in the scene. Turn it off to pick rows for the buttons without changing your selection. |
| Select In List Selects In Channel Box | On | Clicking rows also picks their attributes in the channel box. Only works while Select In List Selects In Scene is on. |
| Select Deformer Transforms When Available | On | Clicking a deformer selects its handle when it has one, like Sticky Mod handles, cluster handles, and lattices. When it's off, it selects the deformer and picks its envelope in the channel box. |
| Sort Channel Box On Re-Order | Off | Sorts the channel box on the meshes you re-order with the arrows or Move To Top. |
| Sort Meshes | Alphabetical | **Alphabetical** sorts the meshes by name. **Hierarchy** lists them in the order the Outliner shows them. |
| List Height | Medium | How tall the list is. Short is half of Medium, and Tall is half again. |

**Defaults** puts the options back to how they start. The options are remembered between sessions with Remember UI State.

## Extra Tips

- The list refreshes when the section is opened and after most AnimPolish actions. Press **Refresh List** after changing the scene in other ways, or to pick up the current selection for the Selected menu choice.
- The Show checkboxes for referenced, skin, and front-of-chain deformers only affect Non-AP deformers.
- Deleting with undo on puts everything back in one step.
