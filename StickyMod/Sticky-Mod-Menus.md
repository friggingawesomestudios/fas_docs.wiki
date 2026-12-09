<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [General menu](#general-menu)
  - [Common menu](#common-menu)
  - [Weights menu](#weights-menu)
  - [Help menu](#help-menu)
  - [Field right-click menu](#field-right-click-menu)
<!-- /contents -->

# Overview

The General, Common, Weights, and Help menus at the top of the UI, and the right-click menu on fields.

# Technical Documentation

## General menu

Settings, converting between SM1 and SM2, resetting the UI state, and exploring the Sticky Mod script folder.

| Item | Description |
| --- | --- |
| Settings | Opens the Sticky Mod Settings window. See [Settings](Sticky-Mod-Settings). |
| Convert SM2 To SM1 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 node setup. See [How It Works](Sticky-Mod-How-It-Works#sticky-mod-1-tech). |
| Convert SM1 To SM2 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 2 node setup. |
| Reset UI State | Clears the remembered UI state and reopens Sticky Mod with the window back at its defaults. Settings from the Sticky Mod Settings window are not affected. |
| Browse Sticky Mod Script Folder | Opens the folder Sticky Mod is installed in with your default OS file browser. |

## Common menu

The Common Buttons, in menu form. Only shown while [Common Button Placement](Sticky-Mod-Settings#common-buttons) in Settings is ‘Common Menu’. Paint Deformer Weights is left out, since it's always first in the Weights menu, and buttons with a right-click menu become submenus. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons).

## Weights menu

Runs on the deformer map being painted, or the one selected with Paint Deformer Weights. If components are selected on the mesh, every item except Copy, Export Weights, and Flood Selected: 1 / Unselected: 0 only changes those components.

| Item | Description |
| --- | --- |
| Paint Deformer Weights | Lists the paintable deformers on the selected meshes, channel box attributes, or Sticky Mods. See [Paint Deformer Weights](Sticky-Mod-Basic-Use#paint-deformer-weights). |
| Paint Deformer Weights Options | Determines which deformers Paint Deformer Weights lists, and in what order. See [Paint Deformer Weights Options](Sticky-Mod-Basic-Use#paint-deformer-weights-options). |
| Invert | Inverts the map, so 0 becomes 1 and 1 becomes 0. |
| Copy | Copies the weights of the map the selection points to. |
| Paste | Pastes the copied weights onto the map, combined according to Paste Mode. Works across meshes with the same vertex count. |
| Paste Mode | How pasted or imported weights combine with the existing weights: ‘Replace’, ‘Add’, ‘Subtract’, ‘Multiply’, or ‘Max’. |
| Flood: 0 and Flood: 1 | Sets the map to 0 or 1. |
| Flood Selected: 1 / Unselected: 0 | Sets the selected vertices to 1 and all others to 0. |
| Flood Curve Gradient 0-1 / 1-0 | Ramps the map along a Nurbs Curve, from 0 at the first CV to 1 at the last, or from 1 to 0. It goes by distance along the CVs, so uneven spacing still ramps evenly. |
| Smooth | Smooths the map. The option box sets how many times. |
| Mirror | Mirrors the map from one side of the mesh to the other, like ‘+X to -X’. Works on symmetrical meshes, even while posed. With components selected, only those vertices and the ones across from them change. |
| Export Weights | Saves the weights of the map to a .json file. |
| Import Weights | Loads weights from a file onto the map, combined according to Paste Mode. The vertex count needs to match the mesh they were exported from. |
| Invert Component Selection | Inverts the vertex, edge, or face selection on the selected mesh. If no components are selected, selects all vertices. |

## Help menu

| Item | Description |
| --- | --- |
| Documentation | Opens the Sticky Mod documentation, with detailed instructions. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks for a newer version of Sticky Mod. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Launch AnimPolish / Download AnimPolish | Opens AnimPolish if it's installed, otherwise its store page. |

The **❓ Help** section at the bottom of the UI has short instructions for the tool.

## Field right-click menu

Right-click any text or number field, in the UI or the Settings window, to **Reset To Default**, **Copy**, **Paste**, or **Clear** it. On number fields, **Zero** takes the place of Clear, and sets the field to 0, or as close as its range allows. Paste only works there when the clipboard holds a number.
