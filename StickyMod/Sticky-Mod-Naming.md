<!-- contents -->
**Contents**

- [Rename Selected](#rename-selected)
- [Node Names](#node-names)
<!-- /contents -->

New Sticky Mods get a name, a number, then the suffix, like ‘arm_1_Stky’. The **Naming** section determines how new Sticky Mods get named, and renames existing ones. Mirror and Copy To New Vertex use it too.

| Parameter | Description |
| --- | --- |
| Custom Name | The name of new Sticky Mods, without the number and suffix. If empty, the mesh name is used, stripped by Underscore Stripping. Names that start with a number get ‘SM_’ added to the start, since Maya names can't start with a number. Labelled **Name** in AnimPolish. |
| Suffix | Added to the end of new Sticky Mod names, after the number. Default is ‘_Stky’. |
| Underscore Stripping | How many instances of ‘text between underscores’ to remove at the end of the mesh name before the suffix is added, so with 1, ‘arm_GEO’ becomes ‘arm’. If set to 0, this method is swapped for Custom Stripping. |
| Custom Stripping | Stripped from anywhere in the mesh name when Underscore Stripping is set to 0. If multiple, separate them with spaces. Default is ‘_GEO _Geo’. |
| Rename Selected | Renames the selected Sticky Mods and associated nodes, using the Naming parameters. See [Rename Selected](#rename-selected). |

The number is always the next unused one for that name and suffix. Only exact matches count, so ‘body’ doesn't count ‘body_arm_1_Stky’.

With Remember UI State on in Settings, Suffix, Custom Stripping, and Underscore Stripping are stored in memory.

## Rename Selected

Renames the selected Sticky Mods and all associated nodes, using the Naming parameters, and moves them to the group for their new name. Sticky Mods that already match the Naming parameters are skipped, so their numbers don't change. Referenced Sticky Mods can't be renamed.

## Node Names

For a Sticky Mod named `arm_1_Stky`:

| Node | Name |
| --- | --- |
| Sticky Mod (softMod handle) | `arm_1_Stky` |
| softMod deformer | `arm_1_Stky_Dfrm` |
| Offset | `arm_1_Stky_Off` |
| Rivet | `arm_1_Stky_Riv` |
| Nurbs Curve shape | `arm_1_Stky_CrvShape` |
| Mesh group | `arm_Stky_Grp`, under `stickyMods_Grp` |

Sticky Mods made in Sticky Mod 2 are found by their `stickyModVersion` attribute, not by name, so any suffix works. Sticky Mods made in Sticky Mod 1 are found by their `_MOD` suffix.
