<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming Parameters](#naming-parameters)
  - [Rename Selected](#rename-selected)
  - [Node Names](#node-names)
<!-- /contents -->

# Overview

New Sticky Mods get a name, a number, then the suffix, like arm_1_Stky.

**Custom Name** is used if it's filled, with the number and **Suffix** still on the end. If not, the mesh name gets used, stripped by **Underscore Stripping**. With Underscore Stripping set to 0, the text in the **Custom Stripping** field gets taken out of it instead, separated by spaces.

**Rename Selected** renames existing Sticky Mods and associated nodes, using the Naming parameters.

With **Remember UI State** on, Suffix, Custom Stripping, and Underscore Stripping are stored in memory.

# Technical Documentation

**API:** [Sticky Mod API](Sticky-Mod-API#naming-parameters)

## Naming Parameters

Mirror and Copy To New Vertex use these too.

| Parameter | Description |
| --- | --- |
| Custom Name | The name of new Sticky Mods, without the number and suffix. Names that start with a number get ‘SM_’ added to the start. Labelled **Name** in AnimPolish. |
| Suffix | Added to the end of new Sticky Mod names, after the number. Default is ‘_Stky’. |
| Underscore Stripping | How many instances of ‘text between underscores’ to remove at the end of the mesh name before the suffix is added, so with 1, ‘arm_GEO’ becomes ‘arm’. Set to 0 to use Custom Stripping instead. |
| Custom Stripping | Stripped from anywhere in the mesh name when Underscore Stripping is set to 0. If multiple, separate them with spaces. Default is ‘_GEO _Geo’. |
| Rename Selected | Renames the selected Sticky Mods and associated nodes, using the Naming parameters. See [Rename Selected](#rename-selected). |

The number is always the next unused one for that name and suffix. Only exact matches count, so ‘body’ doesn't count ‘body_arm_1_Stky’.

## Rename Selected

Also moves the Sticky Mods to the group for their new name. Sticky Mods that already match the Naming parameters are skipped, so their numbers don't change. Referenced Sticky Mods can't be renamed.

## Node Names

For a Sticky Mod named `arm_1_Stky`:

| Node | Name |
| --- | --- |
| Sticky Mod (`softMod` handle) | `arm_1_Stky` |
| `softMod` deformer | `arm_1_Stky_Dfrm` |
| Offset | `arm_1_Stky_Off` |
| Rivet | `arm_1_Stky_Riv` |
| Nurbs Curve shape | `arm_1_Stky_CrvShape` |
| Mesh group | `arm_Stky_Grp`, under `stickyMods_Grp` |

Sticky Mods made in Sticky Mod 2 are found by their `stickyModVersion` attribute, not by name, so any suffix works. Sticky Mods made in Sticky Mod 1 are found by their `_MOD` suffix.
