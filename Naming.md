# Naming

New Sticky Mods get a base name, a number, then the Suffix, like `arm_1_MOD`.

| Option | What it does |
| --- | --- |
| Custom Name | Used as the base name if it's filled. Otherwise the mesh name is used. Names that start with a number get `SM_` added to the front, since Maya names can't start with one. |
| Suffix | Added to the end, after the number. Default is `_MOD`. |
| Underscore Stripping | How many instances of `_text` to strip from the end of the mesh name. IE: When set to 1, `arm_GEO` becomes `arm`. Set it to 0 for Custom Stripping. |
| Custom Replace | Only used with Custom Stripping. Each bit of text here is stripped from anywhere in the mesh name. If multiple, separate them with spaces. Default is `_GEO _Geo`. |

The number is always the next free one for that base name and suffix, so `body` won't count `body_arm_1_MOD`.

## Rename Selected

Renames the selected Sticky Mods and all associated nodes using the current settings, and moves them to the group for their new name. Sticky Mods that already match the settings are left alone, so their numbers don't change. Referenced Sticky Mods can't be renamed.

## Node names

For a Sticky Mod named `arm_1_MOD`:

| Node | Name |
| --- | --- |
| Sticky Mod (softMod handle) | `arm_1_MOD` |
| softMod deformer | `arm_1_MOD_DFRM` |
| Offset | `arm_1_MOD_OFF` |
| Rivet | `arm_1_MOD_RIV` |
| Nurbs ctrl shapes | `arm_1_CRVShape`, `arm_1_SPHShape`, `arm_1_DIAShape` |
| Mesh group | `arm_MOD_GRP`, under `stickyMods_GRP` |

Sticky Mod 2 finds its Sticky Mods by the `stickyModVersion` attribute, not by name, so any Suffix works. Sticky Mods from 1.x are found by their `_MOD` ending.

With Remember UI State on in Settings, Suffix, Custom Replace and Underscore Stripping are stored in memory.
