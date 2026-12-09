<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [General menu](#general-menu)
  - [Help menu](#help-menu)
  - [Settings window](#settings-window)
    - [General](#general)
    - [UI Behavior](#ui-behavior)
    - [Appearance](#appearance)
    - [Common Buttons](#common-buttons)
    - [Help Messages](#help-messages)
    - [Docking](#docking)
    - [User Data](#user-data)
    - [Settings Overrides (Advanced)](#settings-overrides-advanced)
<!-- /contents -->

# Overview

The AnimPolish menu bar has five menus, and each one can be torn off. Hover over a menu item to see its help message, or read it in Maya's Help Line.

- **General:** Settings, resetting the UI state, and exploring AnimPolish folders.
- **Weights:** Painting, editing, flooding, mirroring, and exporting/importing deformer weights. See [Weights](AnimPolish-Weights).
- **Utilities:** Extra general use tools. See [Utilities Menu](AnimPolish-Utilities-Menu).
- **Attrs:** Copies, pastes, blends, zeroes, and does math on attribute values. See [Attrs Menu](AnimPolish-Attrs-Menu).
- **Help:** Learn how to use AnimPolish.

The Settings window opens from General > Settings, or the Common Button, **Settings**. It holds the settings for how AnimPolish behaves and looks, how its window docks, and where your settings, saved UI state, copied attributes, scene caches, and Flutter presets are saved.

# Technical Documentation

**API:** [Settings API](AnimPolish-API-Utilities#settings)

## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. See [Settings window](#settings-window). |
| Reset UI State | Clears the remembered UI state and reopens AnimPolish with every section, field, and menu back at its default. Settings from the Settings window are not affected. |
| Relink Moved Caches | Relinks missing Smear, Subdue, Repel, Blubber, and Bake-N-Blend caches at the same files in this scene's Scene Data folder, such as after a shot folder was moved or copied to another drive. If a file is gone, Repel, Subdue, Smear, and Blubber can be fixed with Re-Bake + Re-Eval, but a Bake-N-Blend has to be baked again. |
| Explore AnimPolish Script Folder | Opens the folder AnimPolish is installed in with your default OS file browser. |
| Explore User Data Folder | Opens your User Data Folder where your settings, remembered UI state, copied attributes and weights, and other user data are saved, with your default OS file browser. |
| Explore Scene Data Folder | Opens the current scene's AnimPolish Scene Data Path, where caches are stored, with your default OS file browser. The scene has to be saved, and the folder is made by the first bake. |
| Explore Scene Folder | Opens the folder the current scene file is saved in with your default OS file browser. The scene has to be saved. |
| Reload Current Scene | Opens the current scene file again. If it has unsaved changes, you can **Save**, **Save As**, **Don't Save**, or **Cancel** first. |
| UI Scale | Quickly makes the whole AnimPolish UI bigger or smaller. Same as UI Scale % in the Settings window. **Larger** and **Smaller** step it by 5%, or select a preset from 75% to 150%. **View In Settings** opens the Settings window on the Appearance toolbar. |

When a scene with moved caches opens, a warning says how many there are.

## Help menu

| Item | Description |
| --- | --- |
| Getting Started | Opens the Getting Started window, which also shows the first time AnimPolish runs. |
| Compatibility Wizard | Opens the Compatibility Wizard window, which walks through the settings that speed up launching or fix display quirks, one step at a time. It's also on the Settings window, and the Long Launch and OS Compatibility popups offer it. |
| Random Tip | Opens a window with a random AnimPolish tip, and a **New Tip** button for another. |
| Walkthrough Video | Opens the walkthrough video, with instructions for each tool. |
| Documentation | Opens the AnimPolish documentation, with detailed instructions for each tool. |
| API | Opens the AnimPolish [API](AnimPolish-API), for running the tools with Python commands. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks for a newer version of AnimPolish. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Download Standalone Sticky Mod 2 | Opens the download page for the free standalone Sticky Mod tool. |

## Settings window

Every setting is saved in `settings.json` in the User Data Folder.

- **Apply** saves and keeps the window open, and **Okay** saves and closes it. AnimPolish reloads if needed.
- **Restore Defaults** resets every setting in this window to its default. Nothing changes until you press Apply or Okay.
- **Export** saves everything in this window to a .json file, to keep or share with others. **Import** loads settings from an exported .json file into this window, and anything missing from the file goes back to its default. Press Apply or Okay to save them.
- **Compatibility Wizard**, above the bottom buttons, opens the Compatibility Wizard, to speed up launching or fix display quirks.
- Each number has up and down arrows, and a **Default** button that resets it to its default.
- Every number and path field can be right-clicked to Reset To Default, Copy, Paste, and Clear (Zero on number fields).
- Settings that have no effect with your other choices are greyed out, and their tooltip says which setting is greying it out. Locked settings are greyed out, and their tooltips start with "Locked in settings_overrides.json."

### General

| Setting | Default | Description |
| --- | --- | --- |
| Script Jobs | On | Lets AnimPolish watch the scene and selection, so its UI updates automatically. Turn off if your studio doesn't allow script jobs, and use the Refresh buttons instead. Sculpt's Update Sculpt Names On Key Shift and the cleanup of unused cache files on save also need it. |
| Check For Updates | On | Checks for a newer version once a day when AnimPolish opens. |
| Pause Viewport On Bakes | On | Pauses the viewport while a tool steps through frames, such as bakes and alembic exports, for speed. |
| Use Sticky Mod 1 Tech | Off | Builds new Sticky Mods with the Sticky Mod 1 node setup. Existing Sticky Mods aren't changed. **Convert SM2 To SM1** and **Convert SM1 To SM2** in the Sticky Mod Utilities menu convert them. |
| Cache Flow: Always Export Normals | Off | Cache Flow always exports `geometry_normals.abc` with normals baked in, and the Export Normals checkbox gets greyed out. For studios whose renders or other software read the caches directly. |
| Never Hide Data | Off | Every AnimPolish tool leaves its data nodes visible in the channel box, and the Hide Data checkboxes get greyed out. The Common Button, **Toggle Show/Hide Data**, can then only show data. The same checkbox is at the bottom of that button's right-click menu. |
| Cache Flow: Always Export Subframes | Off | Cache Flow always exports subframes, and the Use Subframes checkbox gets greyed out. Its **Per Frame** still sets how many. |
| Use Subframes For In-Scene Caches | Off | In-scene caches also get samples between each frame, for smoother motion blur in renders. **Per Frame** sets how many, from 1 to 9. More subframes take longer to cache and make bigger files. |
| Auto-Envelope Key Tangent | Auto-Tangent | The tangent type of auto-applied envelope keys, such as Blend Start/End keys: ‘Auto-Tangent’, ‘Linear’, or ‘Stepped’. Also the default of Sculpt's Key Curves menu. |
| Cache Handle Frames | 2 | Extra frames cached before and after the frame range, for tools that bake caches, up to 100. Set it to your shot handles so the caches cover the frames outside the cut. |

### UI Behavior

How the AnimPolish UI behaves, like what it remembers, which popups show, and where the toolbar buttons go.

| Setting | Default | Description |
| --- | --- | --- |
| Remember UI State | On | Saves the state of the AnimPolish UI (open tools, fields, etc.) when it closes, and restores it next time. Reset UI State in the General menu reverts to the default state. |
| Long Launch Popup | On | Shows the Long Launch Detected popup, which offers the Compatibility Wizard, when the UI takes 10 seconds or more to launch. **Don't Ask Again** on the popup turns this off. |
| OS Compatibility Popup | On | Shows the OS Compatibility Check popup, which offers the Compatibility Wizard, the first time the UI opens on an operating system other than Windows 11. **Don't Ask Again** on the popup turns this off. |
| One-At-A-Time UI Focus | Both | Opening a toolbar closes the others at its level, and scrolls the open one to the top. ‘Main Toolbars’ works on the tools on each tab, ‘Sub-Toolbars’ on the sub-tools inside a tool, and ‘Both’ on both. ‘None’ turns it off. Each toolbar's right-click menu has the same choices. |
| Toolbar Button Location | On Active Toolbars | Where each tool's toolbar buttons go. ‘On Active Toolbars’ shows them on each toolbar while its tool is open, or while the mouse is over its toolbar. ‘Inside Tools’ puts them in a bar at the top of each tool. ‘Off’ hides them, and the toolbar right-click menu still has them all. In Safe Mode, ‘On Active Toolbars’ puts them inside the tools. Each toolbar's right-click menu has the same choices. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| UI Drawing Style | Rounded Modern | How the UI gets drawn, which also sets how fast it opens. See [UI Drawing Style](#ui-drawing-style). |
| Show Logo | On | Shows the AnimPolish logo at the top of the UI. |
| Emojis | On | Shows emojis in toolbars, tabs, and menus. Turn off if they show up as boxes or look wrong, or if you don’t enjoy whimsy! |
| Black Text Outlines | Off | Outlines the text in toolbars and tabs in black, so it stands out from the background. |
| Black Emoji Outlines | On | Outlines the emojis in toolbars and tabs in black, so they stand out from the background. |
| Shade Open Sections | On | Instead of standard separator lines, each section of UI elements is encased in a darkened background, with rounded corners. |
| Bold Font | Off | Makes all text in the UI bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width, including when docked. |
| Accurate Text Colors (Native) | On | Gives light colored icon buttons black text, the way older versions of Maya did, and toolbars white text instead of Maya's gray. Only relevant when the UI uses Maya's native look. |
| Force Colored Warnings | Off | Makes warnings yellow and errors red in Maya's command line. In Maya 2025+, those colors otherwise only show while the command line has focus. |
| Color Palette | Colorful - Default | Colors for the toolbars, tabs, and buttons. ‘Colorful - Colorblind Safe’ uses colors that stay distinct for the common kinds of colorblindness, and ‘Grayscale - Native’ matches Maya's own grays. **Choose With Preview** opens a window with a picture of every Color Palette, which you can click to apply. |
| Toolbar Text Color | Auto | The text color of toolbars. ‘Auto’ uses the Color Palette's text color, and ‘Black’ always uses black. |
| Mode Picker Style | Modern Pill | How the mode pickers look, like Repel's and Schmear's. ‘Modern Pill’ shows them as one rounded bar, and ‘Classic Radio’ shows plain radio buttons. Maya Classic and Safe Mode always use ‘Classic Radio’. |
| UI Scale % | 100 | Scales the entire UI, from 75 to 150. The UI Scale submenu in the General menu changes it too. |
| Font Scale % | 100 | Scales the text, from 75 to 150. 100 matches Maya's text size. Raising it also raises Button Height when needed, so the text still fits. UI Scale % and Font Scale % limit each other, so the window doesn't get too wide. |
| Padding Scale % | 100 | Scales the padding between UI elements, from 25 to 200. |
| Button Height % | 100 | Scales the height of buttons, from 60 to 200. It can't go below the height the text needs at the current Font Scale. |
| Darken Sub-Sections % | 0 | Darkens the toolbars of sub-sections, so they're easier to tell apart from the section they're in. 0 is off, up to 60. |
| Rounded Edges - Buttons % | 50 | How round the corners of buttons and menus are. 0 is square. |
| Rounded Edges - Misc % | 50 | How round the corners of tabs, toolbars, mode pickers, and section shading are. 0 is square. |
| Compact Layout | Off | Shrinks and compacts many elements of the UI, to save space. Useful on small monitors and lower resolutions. It also halves the Common Buttons Padding. |
| Only Use Short Buttons | Off | Makes the tall buttons the same height as the short ones. Always on while Compact Layout is enabled. |

#### UI Drawing Style

- **Rounded Modern (Slow Launch, Recommended):** AnimPolish's own fonts, colors, and rounded buttons, with every Settings option, including UI Scale.
- **Maya Classic (Faster Launch):** Maya's own look, with a few formatting fixes like centered buttons, the logo, and toolbar buttons. UI Scale, Font Scale, Button Height, Shade Sections, and Lock Horizontal Resizing are off. Launches faster, but is less pretty.
- **Safe Mode (Fastest Launch, High Compatibility):** The UI almost exactly as Maya draws it, with no emojis or logo. The same settings as Maya Classic are off, including UI Scale. Use it if the UI looks broken in your version of Maya. Launches very fast, but is much less pretty.

Maya Classic and Safe Mode grey out the settings they don't use, like the outlines, shading, scales, and rounded edges, and Safe Mode also greys out Emojis and Show Logo. Accurate Text Colors (Native) is greyed out with ‘Rounded Modern’.

### Common Buttons

Whether the [Common Buttons](AnimPolish-Basic-Use#common-buttons) show, and which are enabled. UI Scale and Compact Layout scale them along with the rest of the UI, but Button Height doesn't, so use these settings instead.

| Setting | Default | Description |
| --- | --- | --- |
| Show Common Buttons | On | Shows the Common Buttons in a pill at the top of the UI. Torn off tool windows always show them, though they omit buttons not relevant to the torn-off tool. With it off, the rest of this section is greyed out. |
| Allow Multiple Rows | On | Lets the pill wrap to two rows when the buttons get too wide for the window. With it off, the buttons shrink to fit. |
| Pill Scale % | 100 | Scales the whole pill: the round buttons, the spacing between them, and the padding around them. From 50 to 200. |
| Button Scale % | 100 | Scales the buttons, without changing the spacing or padding. From 50 to 200. |
| Padding | 4 | The padding between the round buttons and the edge of the pill, in pixels, up to 20. Compact Layout halves it. |
| Rounded Edges % | 100 | How round the Common Buttons and the pill behind them are. 0 is square. |
| Buttons | All on | One checkbox per Common Button: Paint Deformer Weights, Sculpt Geometry Tool, Delete AnimPolish Systems, Show/Hide Data, Duplicate Deformers, Mute Deformers, Jump To Section, Select Polished Meshes, and Settings. Each shows this button in the pill. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a tool finishes. The same message always gets printed to the command line. |
| Position | Top Center | Where in the viewport the messages show up. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades, from 1 to 10. |
| Help Messages On UI Hover | On | Shows these tooltips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |
| Help Messages On Menu Hover | On | Shows these tooltips when you hover over a menu item, in the menu bar and right-click menus. With it off, the same text only shows in Maya's Help Line. Only works while Help Messages On UI Hover is on. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | On | Opens AnimPolish docked to the side of Maya. With it off, it opens as a floating window. |
| Dock Side | Right | Which side of Maya AnimPolish docks to. |

### User Data

Each path has three icon buttons next to it: **Browse** selects a folder, **Explore** opens it with your default OS file browser, and **Reset** puts it back to its default. The line under each field shows the real folder the path points to.

Every path can use `{anipol_user}`, environment variables like `%SHOT%` or `$SHOT`, and `~`. Scene Data Path and Flutter Presets Folder can also use `{anipol_userDataFolder}`, and Scene Data Path can use `{anipol_sceneFolder}`, `{anipol_sceneName}`, and `{anipol_sceneFile}`. Each path can be locked in `settings_overrides.json`. See [Settings Overrides](AnimPolish-Settings-Overrides).

| Setting | Default | Description |
| --- | --- | --- |
| User Data Folder | `animPolish/userData` in your Maya application folder | Where your settings, remembered UI state, copied attributes, and copied weights are saved. Your files get copied to a new folder when you press Apply or Okay. Clear the field to go back to the default folder. |
| Scene Data Path | `{anipol_sceneFolder}/animPolish` | Where each scene's caches go, for Repel, Subdue, Schmear, Advanced Blubber, and Bake-N-Blend. Auto uses an ‘animPolish’ folder next to the scene file, and the Maya project isn't used. Each scene gets its own folder there, with a folder per tool inside. |
| Flutter Presets Folder | `{anipol_userDataFolder}/flutterPresets` | Where Flutter presets are saved and read, such as a shared network folder. The default moves with the User Data Folder. |

### Settings Overrides (Advanced)

Tools for locking settings for everyone using this install, with `settings_overrides.json` in the `animPolish2` folder. It covers every setting in this window, the Weights menu's Paint Deformer Weights Options, Paste Mode, and Smooth count, and every tool's parameters in the UI. See [Settings Overrides](AnimPolish-Settings-Overrides).

| Button | Description |
| --- | --- |
| Adjust Settings Overrides JSON Visually | Opens a window for locking settings in `settings_overrides.json`, for everyone using this install. It lists everything in the file, nested the same way, with a **Lock** checkbox and a **Value** for each one. |
| Open Settings Overrides JSON | Opens `settings_overrides.json` in your default text editor. |
| Reset Settings Overrides | Sets everything in `settings_overrides.json` back to null, so nothing is locked. |

In the window Adjust Settings Overrides JSON Visually opens:

- **Filter** only shows entries with every word in the Filter field, in any order. The Clear icon next to it clears the Filter field.
- **Filter For Common Studio Settings** filters the list to only show the settings commonly locked for a group of users, or shows all of them again. These match [Common Studio Settings](AnimPolish-Settings-Overrides#common-studio-settings).
- The checkbox in the **Lock** header locks or unlocks every setting in the list. Nothing is saved until you press Commit.
- **Open Settings Overrides JSON** and **Reset Settings Overrides** work the same as the buttons in the Settings window.
- **Refresh Values From Current UI State** resets every value in this window to the current state of the main AnimPolish window.
- **Update Main UI From Overrides UI** applies the values to the main UI and the Settings window, so you can try them out first.
- **Commit** saves the locked settings to `settings_overrides.json`, and sets the rest back to `null`.

Set `settings_overrides.json` to read-only once it's set up, to grey out these buttons for everyone.
