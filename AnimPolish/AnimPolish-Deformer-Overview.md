<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Filters](#filters)
- [Buttons](#buttons)
- [List Settings](#list-settings)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Lists the deformers on the meshes in the scene, grouped by mesh in deformer stack order. That includes everything AnimPolish added (Sculpts, Sticky Mods, Glues, Repels, Irons, Inflates, Subdues, Smears, Jiggles, and Flutter systems), plus other deformers such as clusters, lattices, and skin clusters. From the list, you can select and reorder deformers, and the Common Buttons at the top of the UI delete, mute, or paint whatever is selected.

## Basic Use

1. Open the section with some meshes selected, or set Meshes to **All Polished** to list every polished mesh.
2. Click a row to select it in the scene. Shift-click or Ctrl-click to select multiple. Double-click a mesh to select all of its deformers.
3. Use the arrows below the list to reorder the selected deformers, or the Common Buttons to delete, mute, or paint them.

Each mesh is a row, with its deformers listed under it, the last one evaluated at the top. Each deformer shows its type in parentheses, like ‘(Iron)’, ‘(Sticky Mod)’, or ‘(Skin Cluster)’. Muted deformers show in gray, and deformers that are keyed and above 0 on the current frame show in yellow.

Sculpts aren't deformers of their own, so they're listed by their blendShape, with one row for each standard sculpt blendShape and one row for each P2P level, like ‘Standard Sculpts’ and ‘P2P Lv1 Sculpts’, or ‘P2P Lv1 Jaw Sculpts’ on a named level. If a mesh has multiple standard sculpt blendShapes, the rows are numbered, with the first one made as 1. Selecting one of those rows selects every sculpt on it, along with the P2P level's Envelope. P2P poses with nothing sculpted, such as Zero poses and Holds of them, stay in their level's row. Individual sculpts never get a row of their own. Turn on List Sculpts Individually to see each one under its blendShape row.

Each Flutter system gets one row under every mesh it deforms, with its maps listed under it in panel order, such as Flutter X and Flap Vertical, if List Flutter Maps Individually is on. A system with only one section is a single row.

Clicking a deformer selects its mesh and its attribute in the channel box, so the Common Buttons and the tool sections run on it right away. Sticky Mods, clusters, and lattices select their handle instead. A Flutter system selects its bounds cube, and a Flutter map selects its section's control.

## Filters

| Control | Description |
| --- | --- |
| Meshes | Determines which meshes the list shows. **All** lists every mesh. **All Deformed** lists every mesh with deformers, except meshes whose only deformers are hidden by the List Settings, such as skin clusters. **All Polished** lists every mesh with AnimPolish deformers or Sticky Mods. **Selected** lists the selected meshes, and is the default. |
| Deformers | Determines which type of deformer the list shows. **All** shows every type, and is the default. **All AP** shows only AnimPolish deformers, and **Non-AP** shows all others, such as skin clusters, pre-existing deformers, and plugin deformers. The other choices show a single type, such as Sculpt or Sticky Mod. |
| Filter Meshes | Only shows meshes with this text in their name. |
| Filter Deformers | Only shows deformers with this text in their name or type. |

With Script Jobs on in Settings, **Selected** follows the scene selection while the section is open. Selecting rows in the list doesn't change which meshes are listed. With Script Jobs off, press **Refresh List** to update it.

## Buttons

| Button | Description |
| --- | --- |
| Up / Down arrows | Moves the selected deformers one spot up or down their mesh's deformer stack. |
| Move To Top | Moves the selected deformers to the top of their mesh's deformer stack, so they're evaluated last. The order of multiple selected deformers is preserved. |
| Jump To Selected | Refreshes the list, then selects and scrolls to the rows of the meshes and Sticky Mods selected in the scene. |
| Launch Maya's List All Inputs Window | Opens Maya's List of input operations window for the first selected mesh, where deformers can also be dragged into a new order. Deformers with hidden data don't show in it. |
| Sort Channel Box From Deformation Order | Sorts the AnimPolish attributes in the channel box of the selected meshes to match the order of the list, so the top one is the last deformer evaluated. Runs on a selected mesh row, or any of its deformers. |

The arrows and Move To Top run on deformer rows, not mesh rows. When reordering:

- Multiple selected deformers keep their order, and never pass each other.
- Sculpts on the same blendShape always move together, since they're one deformer.
- Referenced deformers can't be moved, nothing can be moved below them, and deformers below a referenced mesh can't be reordered.
- Deformers that read their own input, such as an Iron or a Sticky Mod's rivets, are hooked back up at their new spot, so they keep working.
- A Flutter map moved below its section's other maps is put back above them, since that order keeps playback fast.

Deleting, muting, painting, and showing or hiding data are done with the [Common Buttons](AnimPolish-Basic-Use#common-buttons) at the top of the UI, which run on the rows selected in the list. Deformers muted by Bake-n-Blend are skipped by the Common Button **Toggle Mute Deformer/s**, and stay muted until Bake-n-Blend unmutes them.

## List Settings

The checkboxes are grouped under Contents, Appearance, and Behavior.

| Setting | Default | Description |
| --- | --- | --- |
| Show Referenced Deformers | Off | Shows deformers from referenced files, such as the skin clusters and blendShapes on a referenced rig. |
| Show Skin Clusters | Off | Shows skin clusters. |
| Show Pre-Skin Blend Shapes | Off | Shows blendShapes below a skin cluster in the deformer stack, such as a rig's corrective blend shapes. BlendShapes with no skin cluster above them always show, as do AnimPolish sculpts. |
| List Sculpts Individually | Off | Lists each sculpt in italics under its sculpt blendShape row. Those rows are for display only, and can't be selected. A P2P level's Envelope goes with the blendShape row, above its poses. Grayed out while Re-Order Grouped Deformers Together is off. |
| List Flutter Maps Individually | Off | Lists each Flutter system's maps in italics under it, such as Flap Vertical, in the same order as its control panel. Clicking one selects it, but moving one moves the whole system. Grayed out while Re-Order Grouped Deformers Together is off. |
| Use Nice Names | On | Shows deformers by their channel box names, such as ‘Iron 1’ instead of ‘iron_1_envelope’. Turn it off to see the real attribute and node names. |
| Show Deformer Type | On | Shows each deformer's type after its name, such as (Iron) or (Skin Cluster). |
| Show Keyed Range | On | Shows the first and last key of each deformer after its name, such as (1001-1024). AnimPolish deformers use their attribute on the mesh. Sticky Mods and Non-AP deformers use their envelope. |
| Show Namespaces On Name Conflict | On | Shows the namespace on names that would otherwise look identical, such as the same rig loaded twice. |
| Always Show Namespaces | Off | Shows the namespace on every name. |
| Gray Out Muted Deformers | On | Shows muted deformers in gray. |
| Highlight Active On Current Frame | On | Shows deformers in yellow when they're keyed and above 0 on the current frame. With Script Jobs on in Settings, it updates when the frame changes, and when playback stops. |
| Select In List Selects In Scene | On | Clicking rows in the list also selects them in the scene. Turn it off to select rows for the buttons without changing your scene selection. |
| Select In List Selects In Channel Box | On | Clicking rows in the list also selects their attributes in the channel box. Only works while Select In List Selects In Scene is on. |
| Select Deformer Transforms When Available | On | Clicking a deformer selects its transform if it has one, such as a Sticky Mod, cluster handle, or lattice. When off, it selects the deformer node and its envelope in the channel box. |
| Sort Channel Box On Re-Order | Off | Sorts the channel box of a mesh whenever its deformers are reordered with the arrows or Move To Top. |
| Re-Order Grouped Deformers Together | On | Lists and moves each Flutter system, and each sculpt blendShape, as one row. Off lists every deformer flat, so each Flutter map gets its own row and can be moved on its own, and each sculpt gets its own row, with its P2P level's Envelope right above that level's poses. Sculpts on the same blendShape still move together. |
| Sort Meshes | Alphabetical | **Alphabetical** sorts the meshes by name. **Hierarchy** sorts them in outliner order. |
| List Height | Medium | How tall the list is. Short is half the height of Medium, and Tall is one and a half times the height. |

**Defaults** resets the List Settings to their defaults. With Remember UI State on in Settings, they're stored between sessions.

## Extra Tips

- The list refreshes when the section is opened, and after most AnimPolish actions. Press **Refresh List** after changing the scene in other ways.
- The Show checkboxes for referenced deformers, skin clusters, and pre-skin blendShapes only affect Non-AP deformers.
