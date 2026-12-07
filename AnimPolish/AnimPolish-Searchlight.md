<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [The List](#the-list)
    - [Whiplashes](#whiplashes)
  - [Filters](#filters)
  - [Buttons](#buttons)
  - [List Settings](#list-settings)
<!-- /contents -->

# Overview

Lists the deformers on the meshes in the scene, grouped by mesh in deformer stack order. Whiplashes are listed at the end.

## Basic Use

1. Select meshes to see them in the list, or change the **Meshes** menu to another mode. Note that the script jobs for selection refresh may slow your interaction down if in a mode that lists many meshes.
2. Click a mesh or deformer in the list to select it in the scene. Shift-click or Ctrl-click to select multiple.
3. Use the arrows below the list to reorder the selected deformers, or the Common Buttons to delete, mute, or paint them (these go based on scene selection, not list selection, so be aware if they get out of sync).

## Extra Tips

- Double-click a mesh row to select all the deformers under it.
- Turn on **Show Keyed Range** and **Highlight Active On Current Frame** in List Settings to see which deformers are active on the current frame.
- **Filter Deformers** matches types too, so ‘sculpt’ lists only sculpts.

# Technical Documentation

**API:** [Searchlight API](AnimPolish-API-Searchlight)

## The List

Each mesh is a row, with its deformers under it and the last one evaluated at the top. The list includes every AnimPolish deformer and Sticky Mod, plus other deformers such as clusters, lattices, and skin clusters. Whiplashes get their own part at the end (see [Whiplashes](#whiplashes)).

- **Sculpts** are listed by their blend shape, with one row for each Standard sculpt blend shape and one for each P2P level, like ‘Standard Sculpts’ or ‘P2P Lv1 Jaw Sculpts’. Selecting one selects every sculpt on it, along with the P2P level's Envelope.
- **Flutter systems** get one row under every mesh they deform. A system with only one mode is a single row.
- **Clicking a deformer** selects its mesh and its attribute in the channel box, so the Common Buttons and the tool sections run on it right away. Sticky Mods, clusters, and lattices select their handle instead, a Flutter system selects its bounds cube, and a Flutter map selects its mode's control.

### Whiplashes

Whiplashes go on transforms, not meshes, so they're listed after the meshes under a ‘Whiplashes’ row, in the same order as the Whiplash List. Each Whiplash is a row with its type, (Whiplash) or (Advanced Whiplash). A chain root without a Whiplash of its own shows as just its name.

- Clicking a Whiplash row selects its transform and its `whiplash_N` attribute in the channel box. Clicking the ‘Whiplashes’ row selects all of them.
- In ‘Selected’ mode, only the Whiplashes on the selected transforms are listed. Selecting any transform in a chain also lists the chain's root.
- **List Whiplash Chain Children** and **Use Whiplash Control Names** in List Settings change how these rows are listed and named.
- Whiplashes aren't in a mesh's deformer stack, so they can't be reordered. Sort Channel Box From Deformation Order and Launch Maya's List All Inputs Window skip them.

## Filters

| Control | Description |
| --- | --- |
| Refresh List | Rescans the scene for deformed meshes. |
| Meshes | Which meshes the list shows. ‘All’ lists every mesh, ‘All Deformed’ lists every mesh with deformers, ‘All Polished’ lists every mesh with AnimPolish deformers or Sticky Mods, and ‘Selected’ lists the selected meshes and Whiplashes. ‘Selected’ is the default. The other modes list every Whiplash. |
| Deformers | Which type of deformer the list shows. ‘All AP’ shows only AnimPolish deformers, and ‘Non-AP’ shows all others. The other choices show a single type, such as Sculpt, Sticky Mod, or Whiplash. |
| Filter Meshes | Only shows meshes and Whiplash transforms with this text in their name. **Clear** clears the field. |
| Filter Deformers | Only shows deformers with this text in their name or type. **Clear** clears the field. |

With Script Jobs on in [Settings](AnimPolish-Settings-and-Menus), ‘Selected’ follows the scene selection while the section is open, and the list refreshes after most AnimPolish actions. Selecting rows in the list doesn't change which meshes are listed. Press **Refresh List** after changing the scene in other ways.

## Buttons

| Button | Description |
| --- | --- |
| Up / Down arrows | Moves the selected deformers one spot up or down their mesh's deformer stack. |
| Move To Top | Moves the selected deformers to the top of their mesh's deformer stack, so they're evaluated last. |
| Jump To Selected | Refreshes the list and scrolls to the selected meshes, Sticky Mods, and Whiplashes. |
| Launch Maya's List All Inputs Window | Opens Maya's List of input operations window for the first mesh selected in the list. Deformers with hidden data don't show in it. |
| Sort Channel Box From Deformation Order | Sorts the AnimPolish attributes in the channel box to match the order of the list, for the meshes selected in the list. |

The arrows and Move To Top run on deformer rows, not mesh rows. When reordering:

- Multiple selected deformers keep their order, and never pass each other.
- Sculpts on the same blend shape always move together, since they're one deformer.
- Referenced deformers can't be moved, and nothing can be moved below them.
- Deformers that read their own input, such as an Iron or a Sticky Mod's rivets, are hooked back up at their new spot.

The [Common Buttons](AnimPolish-Basic-Use#common-buttons) run on the scene selection, which the list sets while Select In List Selects In Scene is on. Deformers muted by Bake-N-Blend are skipped by the Common Button, **Toggle Mute Deformer/s** (‘no’ icon).

## List Settings

The checkboxes are grouped under Contents, Appearance, and Behavior. **Defaults** resets the List Settings to their defaults.

| Setting | Default | Description |
| --- | --- | --- |
| Show Referenced Deformers | Off | Shows deformers from referenced meshes, such as skin clusters on a rig. |
| Show Skin Clusters | Off | Shows skin clusters in the list. |
| Show Pre-Skin Blend Shapes | Off | Shows blend shapes below the skin cluster in the deformer stack, such as a rig's corrective blend shapes. AnimPolish sculpts always show. |
| List Sculpts Individually | Off | Lists each sculpt in italics under its sculpt blend shape. They're for display only, and can't be selected. Grayed out while Re-Order Grouped Deformers Together is off. |
| List Flutter Maps Individually | Off | Lists each Flutter system's maps in italics under it, such as Flap Vertical. Clicking one selects it, but moving one moves the whole system. Grayed out while Re-Order Grouped Deformers Together is off. |
| List Whiplash Chain Children | Off | Shows each Whiplash chain's transforms under its ‘root’, indented by their place in the chain. Otherwise, only ‘roots’ and transforms not in a chain are listed. |
| Use Nice Names | On | Shows deformers by their channel box names, such as ‘Iron 1’ instead of ‘iron_1_envelope’. |
| Use Whiplash Control Names | Off | Names Whiplash rows after their transforms instead of their channel box names, such as ‘tail_1’ instead of ‘Whiplash 1 (Adv)’. A transform with multiple Whiplashes shows both, like ‘tail_1 \| Whiplash 1 (Adv)’. |
| Show Deformer Type | On | Shows each deformer's type after its name, such as (Sculpt) or (Skin Cluster). |
| Show Keyed Range | On | Shows the first and last key of each deformer after its name, such as (1001-1024). AnimPolish deformers use their attribute on the mesh, and other deformers use their envelope. |
| Show Namespaces On Name Conflict | On | Shows the namespace on names that would otherwise look identical, such as the same rig referenced twice. |
| Always Show Namespaces | Off | Shows namespaces in the list. |
| Gray Out Muted Deformers | On | Muted deformers show in gray. |
| Highlight Active On Current Frame | On | Shows deformers in yellow when they're keyed and above 0 on the current frame. |
| Select In List Selects In Scene | On | Clicking rows in the list also selects them in the scene. |
| Select In List Selects In Channel Box | On | Clicking rows in the list also selects their attributes in the channel box. Only works while Select In List Selects In Scene is on. |
| Select Deformer Transforms When Available | On | Clicking a deformer in the list selects its transform if it has one, such as a Sticky Mod, cluster handle, or lattice. When off, it selects the deformer node. |
| Sort Channel Box On Re-Order | Off | Sorts the channel box of a mesh whenever its deformers are reordered with the arrows or Move To Top. |
| Re-Order Grouped Deformers Together | On | Moves each Flutter system as one block when reordering. When off, each Flutter map gets its own row and can be moved on its own, and each sculpt gets its own row. |
| Sort Meshes | Alphabetical | ‘Alphabetical’ sorts the meshes by name. ‘Hierarchy’ sorts them in Outliner order. |
| List Height | Medium | How tall the list is: ‘Short’, ‘Medium’, or ‘Tall’. |

The Show checkboxes for referenced deformers, skin clusters, and pre-skin blend shapes only affect Non-AP deformers.
