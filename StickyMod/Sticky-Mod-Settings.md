<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Using the Settings Window](#using-the-settings-window)
  - [General](#general)
  - [Appearance](#appearance)
  - [Common Buttons](#common-buttons)
  - [Help Messages](#help-messages)
  - [Docking](#docking)
  - [Settings Overrides](#settings-overrides)
<!-- /contents -->

# Overview

The Sticky Mod Settings window. **Settings** in the General menu opens it, and so does the Common Button **Settings**.

# Technical Documentation

## Using the Settings Window

Every setting is saved in Maya's prefs as an optionVar starting with `stickyMod_`.

- **Apply** saves and keeps the window open, **Okay** saves and closes it, and **Cancel** closes it without saving. Sticky Mod reloads if needed.
- **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay.
- **Export** saves every setting to a .json file, and **Import** loads one into the window.
- Settings that have no effect with your other choices are greyed out. Hover over one to see which setting is greying it out.

## General

| Setting | Default | Description |
| --- | --- | --- |
| Remember UI State | Off | Saves the state of the Sticky Mod UI (parameters and open sections) when it closes, and restores it next time. |
| Check For Updates | On | Checks for a newer version once a day when Sticky Mod opens. |
| Show AnimPolish Ad | On | Shows the AnimPolish section at the bottom of the UI, with a link to its store page. It only shows when AnimPolish isn't installed. |
| One-At-A-Time UI Focus | On | Opening a section closes the other sections, and scrolls the open one to the top. |
| Use Sticky Mod 1 Tech | Off | Builds new Sticky Mods with the Sticky Mod 1 node setup, for scenes that need to stay compatible with Sticky Mod 1. Existing Sticky Mods aren't changed. |

## Appearance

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

## Common Buttons

Where the Common Buttons go and how they look. The Common Buttons are the round buttons in the pill at the top of the UI. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons) for what each one does.

| Setting | Default | Description |
| --- | --- | --- |
| Common Button Placement | Pill At Top Of UI | Where the Common Buttons go: **Pill At Top Of UI**, **Common Menu** (a Common menu after General), or **Hide All**. |
| Allow Multiple Rows | On | Lets the pill wrap to two rows when the buttons get too wide for the window. With it off, the buttons shrink to fit on one row. |
| Pill Scale % | 100 | Scales the whole pill: the round buttons, the spacing between them, and the padding around them. |
| Button Scale % | 100 | Scales the round buttons only, without changing the spacing or padding. |
| Padding | 4 | The padding between the round buttons and the edge of the pill, in pixels at 100%. Compact Layout halves it. |
| Buttons | All on | One checkbox per button. Shows this button in the pill or the Common menu. |

## Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a Sticky Mod is created or changed. The same message always gets printed to the command line. **Position** determines where in the viewport it's shown. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades. |
| Help Messages On UI Hover | On | Shows tooltips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |
| Help Messages On Menu Hover | On | Shows tooltips when you hover over a menu item. With it off, the same text only shows in Maya's Help Line. |

## Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | Off | Opens Sticky Mod docked to the side of Maya. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya Sticky Mod docks to. |

## Settings Overrides

Any of these settings can be locked for everyone using an install with `settings_overrides.json`. Locked settings are greyed out, with "Locked in settings_overrides.json." in their tooltip. See [Studio Admin](Sticky-Mod-Studio-Admin).
