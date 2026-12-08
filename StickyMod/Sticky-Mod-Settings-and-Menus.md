<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [General menu](#general-menu)
  - [Common menu](#common-menu)
  - [Weights menu](#weights-menu)
  - [Help menu](#help-menu)
  - [Field right-click menu](#field-right-click-menu)
  - [Settings window](#settings-window)
    - [General](#general)
    - [Appearance](#appearance)
    - [Common Buttons](#common-buttons)
    - [Help Messages](#help-messages)
    - [Docking](#docking)
    - [Settings Overrides](#settings-overrides)
<!-- /contents -->

# Overview

The General, Common, Weights, and Help menus at the top of the UI, the right-click menu on fields, and the Sticky Mod Settings window. **Settings** in the General menu opens the Sticky Mod Settings window, and so does the Common Button **Settings**.

# Technical Documentation

## General menu

Settings, converting between SM1 and SM2, resetting the UI state, and exploring the Sticky Mod script folder.

| Item | Description |
| --- | --- |
| Settings | Opens the Sticky Mod Settings window. |
| Convert SM2 To SM1 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 node setup. See [How It Works](Sticky-Mod-How-It-Works#sticky-mod-1-tech). |
| Convert SM1 To SM2 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 2 node setup. |
| Reset UI State | Clears the remembered UI state and reopens Sticky Mod with the window back at its defaults. Settings from the Sticky Mod Settings window are not affected. |
| Browse Sticky Mod Script Folder | Opens the folder Sticky Mod is installed in with your default OS file browser. |

## Common menu

The Common Buttons, in menu form. Only shown while Common Button Placement in Settings is ‘Common Menu’. Paint Deformer Weights is left out, since it's always first in the Weights menu, and buttons with a right-click menu become submenus. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons).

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

## Settings window

Every setting is saved in Maya's prefs as an optionVar starting with `stickyMod_`.

- **Apply** saves and keeps the window open, **Okay** saves and closes it, and **Cancel** closes it without saving. Sticky Mod reloads if needed.
- **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay.
- **Export** saves every setting to a .json file, and **Import** loads one into the window.
- Settings that have no effect with your other choices are greyed out. Hover over one to see which setting is greying it out.

### General

| Setting | Default | Description |
| --- | --- | --- |
| Remember UI State | Off | Saves the state of the Sticky Mod UI (parameters and open sections) when it closes, and restores it next time. |
| Check For Updates | On | Checks for a newer version once a day when Sticky Mod opens. |
| Show AnimPolish Ad | On | Shows the AnimPolish section at the bottom of the UI, with a link to its store page. It only shows when AnimPolish isn't installed. |
| One-At-A-Time UI Focus | On | Opening a section closes the other sections, and scrolls the open one to the top. |
| Use Sticky Mod 1 Tech | Off | Builds new Sticky Mods with the Sticky Mod 1 node setup, for scenes that need to stay compatible with Sticky Mod 1. Existing Sticky Mods aren't changed. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| Show Logo | On | Shows the Sticky Mod logo at the top of the UI. |
| Emojis | On | Shows emojis in toolbars and menus. Turn off if they show up as boxes or look wrong. |
| Black Text Outlines | Off | Outlines the text in toolbars in black, so it stands out from the colors behind it. |
| Black Emoji Outlines | On | Outlines the emojis in toolbars in black, so they stand out from the colors behind them. |
| Shade Open Sections | On | Fills each open section with a slightly darker gray, so it's easy to see where it ends. |
| Bold Font | Off | Makes all text in Sticky Mod bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width, including when docked. |
| Accurate Text Colors (Native) | On | Gives light colored icon buttons black text, and toolbars white text instead of Maya's gray. Only works while Native Maya Styling is on. |
| Color Palette | Colorful - Default | Colors for the toolbars and buttons. The UI reloads to show the new colors. **Choose With Preview** opens a window with a picture of every Color Palette. |
| Toolbar Text Color | Auto | The text color of toolbars. ‘Auto’ uses the Color Palette's text color. |
| UI Scale % | 100 | Scales the text, buttons, and fields together. |
| Font Scale % | 100 | Scales the text. 100 matches Maya's text size at your Interface Scaling. Raises Button Height when needed, so the text still fits. |
| Button Height % | 100 | Scales the height of buttons. It can't go below the height the text needs at the current Font Scale. |
| Compact Layout | Off | Reduces the spacing inside and between sections, so more fits on screen. |
| Only Use Short Buttons | Off | Makes the tall buttons the same height as the short ones. Always on while Compact Layout is enabled. |
| Native Maya Styling | Off | Uses Maya's native look instead of Sticky Mod's own fonts, colors, and rounded buttons. Turn on if the UI looks broken in your version of Maya. |

### Common Buttons

Where the Common Buttons go and how they look. The Common Buttons are the round buttons in the pill at the top of the UI. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons) for what each one does.

| Setting | Default | Description |
| --- | --- | --- |
| Common Button Placement | Pill At Top Of UI | Where the Common Buttons go: **Pill At Top Of UI**, **Common Menu** (a Common menu after General), or **Hide All**. |
| Allow Multiple Rows | On | Lets the pill wrap to two rows when the buttons get too wide for the window. With it off, the buttons shrink to fit on one row. |
| Pill Scale % | 100 | Scales the whole pill: the round buttons, the spacing between them, and the padding around them. |
| Button Scale % | 100 | Scales the round buttons only, without changing the spacing or padding. |
| Padding | 4 | The padding between the round buttons and the edge of the pill, in pixels at 100%. Compact Layout halves it. |
| Buttons | All on | One checkbox per button. Shows this button in the pill or the Common menu. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a Sticky Mod is created or changed. The same message always gets printed to the command line. **Position** determines where in the viewport it's shown. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades. |
| Help Messages On UI Hover | On | Shows tooltips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |
| Help Messages On Menu Hover | On | Shows tooltips when you hover over a menu item. With it off, the same text only shows in Maya's Help Line. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | Off | Opens Sticky Mod docked to the side of Maya. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya Sticky Mod docks to. |

### Settings Overrides

Any of these settings can be locked for everyone using an install with `settings_overrides.json`. Locked settings are greyed out, with "Locked in settings_overrides.json." in their tooltip. See [Studio Admin](Sticky-Mod-Studio-Admin).
