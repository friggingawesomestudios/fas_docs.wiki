<!-- contents -->
**Contents**

- [General menu](#general-menu)
- [Weights menu](#weights-menu)
- [Utilities menu](#utilities-menu)
- [Attrs menu](#attrs-menu)
- [Help menu](#help-menu)
- [Settings window](#settings-window)
  - [General](#general)
  - [Appearance](#appearance)
  - [Common Buttons](#common-buttons)
  - [Help Messages](#help-messages)
  - [Docking](#docking)
  - [User Data](#user-data)
  - [Settings Overrides (Advanced)](#settings-overrides-advanced)
<!-- /contents -->

The AnimPolish menu bar has five menus: General, Weights, Utilities, Attrs, and Help. Each one can be torn off. Hover over a menu item to see its help message, or read it in Maya's Help Line.

## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. See [Settings Window](#settings-window). |
| Reset UI State | Clears the remembered UI state and reopens AnimPolish with every section, field, and menu back at its default. Settings from the Settings window are not affected. |
| Relink Moved Caches | Relinks missing Repel, Subdue, Smear, Jiggle, and Bake-n-Blend caches to the same files in the current scene's Scene Data folder, such as after a shot folder was moved or copied to another drive. If a file is gone, Repel, Subdue, Smear, and Jiggle can be fixed with Re-Bake + Re-Eval, but a Bake-n-Blend has to be baked again. |
| Explore AnimPolish Script Folder | Opens the folder AnimPolish is installed in with your default OS file browser. |
| Explore User Data Folder | Opens your User Data Folder, where your settings, remembered UI state, and copied attributes are saved, with your default OS file browser. |
| Explore Scene Data Folder | Opens the current scene's folder in the Scene Data Path, where its caches are stored, with your default OS file browser. The scene has to be saved, and the folder is made by the first bake. |
| Explore Scene Folder | Opens the folder the current scene file is saved in with your default OS file browser. The scene has to be saved. |
| Reload Current Scene | Opens the current scene file again. If it has unsaved changes, you can **Save**, **Save As**, or **Cancel** first. |
| UI Scale | Quickly makes the whole UI bigger or smaller, and shows the current UI Scale %. **Larger** and **Smaller** step it by 5%, or select a preset from 75% to 150%. **View In Settings** opens the Settings window on the Appearance toolbar. Same as changing UI Scale % in Settings and pressing Apply. |

Smear and Subdue also relink their caches when they're re-evaluated or retimed. When a scene with moved caches opens, a warning says how many there are.

## Weights menu

See [Weights](AnimPolish-Weights).

## Utilities menu

See [Utilities Menu](AnimPolish-Utilities-Menu).

## Attrs menu

Copies, pastes, blends, zeroes, and does math on attribute values. See [Attrs Menu](AnimPolish-Attrs-Menu).

## Help menu

| Item | Description |
| --- | --- |
| Getting Started | Opens the Getting Started window, which also shows the first time AnimPolish runs. **Watch Walkthrough Video**, next to Close, opens the walkthrough video. |
| Random Tip | Opens a window with a random AnimPolish tip, and a **New Tip** button for another. The first time after launch, it starts on the last tip the loading screen showed. |
| Walkthrough Video | Opens the walkthrough video, with instructions for each tool. |
| Documentation | Opens this documentation. |
| API | Opens the [API](AnimPolish-API) documentation, for running the tools with Python commands. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks for a newer version of AnimPolish. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Download Standalone Sticky Mod 2 | Opens the download page for the free standalone Sticky Mod tool, with its own UI. |

## Settings window

Opens from General > Settings, or the Common Button **Settings**. Every setting is saved in `settings.json` in the User Data Folder.

- **Apply** saves and keeps the window open, and **Okay** saves and closes it. AnimPolish reloads if needed.
- **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay.
- **Export** saves every setting to a .json file, to keep or share with other animators, and **Import** loads one. Anything missing from the file goes back to its default.
- Each number has up and down arrows and a reset button next to it. Every number and path field can be right-clicked to Reset To Default, Copy, Paste, and Clear.
- Settings that have no effect with your other choices are greyed out. Hover over one to see which setting is greying it out.
- Locked settings are greyed out, and their tooltips start with "Locked in settings_overrides.json." See [Settings Overrides (Advanced)](#settings-overrides-advanced).

### General

| Setting | Default | Description |
| --- | --- | --- |
| Script Jobs | On | Lets AnimPolish watch the scene and selection, so its UI updates automatically, sculpt attributes are renamed when their keys are moved, and unused cache files are deleted on save. Turn it off if your studio doesn't allow script jobs, and use the Refresh buttons instead. |
| Remember UI State | On | Saves the state of the UI (open sections, fields, and menus) when it closes, and restores it next time. Reset UI State in the General menu goes back to the defaults. |
| Check For Updates | On | Checks for a newer version once a day when AnimPolish opens. You can also check from Help > Check For Updates. |
| Buttons On Active Toolbars | On | Shows the small icon buttons on each toolbar while its tool is open, or while the mouse is over its toolbar: the toolbar menu, Focus, Force Open, and Tear Off on the left, and Reset, Load Parameters From Selection, Utilities, and Help on the right. Sub-toolbars get Focus, Force Open, Reset, and Load Parameters. Also in any toolbar's right-click menu. When off, use the toolbar's right-click menu for them. With ‘Maya Native - True’, they sit in a row at the top of each open tool instead, and this shows or hides that row. |
| Pause Viewport On Bakes | On | Pauses the viewport while a tool steps through frames, such as Smear, Subdue, Bake-n-Blend, Quick-Bake, and Alembic exports, for speed. |
| Use Sticky Mod 1 Tech | Off | Builds new Sticky Mods with the Sticky Mod 1 node setup, for scenes that need to stay compatible with Sticky Mod 1. Existing Sticky Mods aren't changed. **Convert SM2 To SM1** and **Convert SM1 To SM2** in the Sticky Mod Utilities menu (the wrench on its toolbar) convert them. |
| Cache Pipeline: Always Export Normals | Off | Cache Pipeline's Export always writes `geometry_normals.abc` with normals baked in, and the Export Normals checkbox is greyed out. For studios whose renders or other software read the caches directly. Import Normals is not affected. |
| Never Hide Data | Off | Every AnimPolish tool leaves its data nodes visible in the channel box. The Hide Data checkboxes are greyed out, and the Common Button **Toggle Show/Hide Data** can only show data. The same checkbox is at the bottom of that button's right-click menu. |
| Cache Pipeline: Always Export Subframes | Off | The Cache Pipeline always exports subframes, for motion blur in renders, and its Use Subframes checkbox is greyed out. Its **Per Frame** still sets how many. The caches are bigger and take longer to export. |
| Use Subframes For In-Scene Caches | Off | Smear, Subdue, Repel, and Jiggle also cache samples between each frame, for smoother motion blur in renders. **Per Frame** sets how many, from 1 to 9: 1 adds one halfway, and 3 adds one every quarter frame. More subframes take longer to cache and make bigger files. |
| One-At-A-Time UI Focus | Both | Opening a toolbar closes the others at its level, and scrolls the open one to the top. ‘Main Toolbars’ works on the tools on each tab, ‘Sub-Toolbars’ on the sub-toolbars inside a tool, and ‘Both’ on both. ‘None’ turns it off. Also in any toolbar's right-click menu. |
| Mode Picker Style | Modern Pill | How the mode pickers look, like Repel's and Smear's. ‘Modern Pill’ shows them as one rounded bar, and ‘Classic Radio’ shows plain radio buttons. The Maya Native UI Drawing Styles always use ‘Classic Radio’, so it's greyed out with them. |
| Auto-Envelope Key Tangent | Linear | The tangent type of auto-applied envelope keys, such as the Blend Start/End keys on Smear and Subdue: ‘Linear’, ‘Spline’, ‘Ease In/Out’, or ‘Stepped’. Also the default of Sculpt's Key Curves menu. |
| Cache Handle Frames | 0 | Extra frames cached before and after the frame range by Repel, Subdue, Smear, Jiggle, Transform Jiggle, and Bake-n-Blend, up to 100. Set it to your shot handles so the caches cover the frames outside the cut. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| UI Drawing Style | Rounded Modern | How the UI gets drawn, which also sets how fast it opens. The settings a style doesn't use are greyed out. See [UI Drawing Style](#ui-drawing-style). |
| Show Logo | On | Shows the AnimPolish logo at the top of the UI. Turn it off to save space. |
| Emojis | On | Shows emojis in toolbars, tabs, and menus. Turn it off if they show up as boxes or look wrong, or if you don't enjoy whimsy. |
| Black Text Outlines | Off | Outlines the text in toolbars and tabs in black, so it stands out from the background. |
| Black Emoji Outlines | On | Outlines the emojis in toolbars and tabs in black, so they stand out from the background. Greyed out while Emojis is off. |
| Shade Open Sections | On | Instead of standard separator lines, each section of UI elements is encased in a darkened background, with rounded corners. |
| Bold Font | Off | Makes all text in the UI bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width, including when docked. |
| Force Black Button Text (Native) | On | Only works with a Maya Native UI Drawing Style. Newer versions of Maya draw light gray text on icon buttons, even light colored ones. This gives light colored buttons black text, the way older versions of Maya did. |
| Force Colored Warnings | Off | Makes warnings yellow and errors red in Maya's command line. In Maya 2025+, those colors otherwise only show while the command line has focus. |
| Color Palette | Colorful - Default | Colors for the toolbars, tabs, and buttons. Rainbow Gradient palettes run in hue order down the Deformers tab, palettes named after a color use it for every toolbar, Gradient palettes change color from one toolbar to the next, ‘Colorful - Colorblind Safe’ uses colors that stay distinct for the common kinds of colorblindness, and ‘Grayscale - Native’ matches Maya's own grays. **Choose With Preview** opens a window with a picture of every palette, and clicking one uses it right away. |
| Toolbar Text Color | Auto | The text color of toolbars. ‘Auto’ uses the Color Palette's text color, which is white for most palettes. ‘Black’ always uses black. |
| UI Scale % | 100 | Scales the text, buttons, fields, and tabs together, from 75 to 150. The UI Scale submenu in the General menu changes it too. |
| Font Scale % | 100 | Scales the text, from 75 to 150. 100 matches Maya's text size at your Interface Scaling. Raising it also raises Button Height when needed, so the text still fits in the buttons. |
| Padding Scale % | 100 | Scales the gaps and margins around everything, from 25 to 200, on top of UI Scale %. |
| Button Height % | 100 | Scales the height of buttons, from 60 to 200. It can't go below the height the text needs at the current Font Scale. |
| Darken Sub-Sections % | 0 | Darkens the toolbars of sub-sections, from 0 to 60, so they're easier to tell apart from the section they're in. 0 is off. |
| Rounded Edges - Buttons % | 50 | How round the corners of buttons and menus are, from 0 to 100. 0 is square, and 100 is fully round. |
| Rounded Edges - Misc % | 50 | How round the corners of tabs, toolbars, and section shading are, from 0 to 100. 0 is square. |
| Compact Layout | Off | Shrinks and compacts many elements of the UI, to save space. Useful on small monitors and lower resolutions. It also halves the Common Buttons Padding. |
| Only Use Short Buttons | Off | Makes the tall buttons the same height as the short ones. Always on while Compact Layout is on. |

#### UI Drawing Style

- **Rounded Modern (Slow Launch, Recommended)**: AnimPolish's own fonts, colors, and rounded buttons.
- **Maya Native - Emulated (Faster Launch)**: Maya's own look, with a few formatting fixes like centered buttons, and toolbar buttons. Launches faster, but is less pretty.
- **Maya Native - True (Fastest Launch, High Compatibility)**: The UI exactly as Maya draws it. Use it if the UI looks broken in your version of Maya. Toolbar buttons move to a row at the top of each open tool, and the toolbar's right-click menu still has them. Launches very fast, but is much less pretty.

Both Maya Native styles hide the logo, and grey out Show Logo, both outline settings, Shade Open Sections, Bold Font, Lock Horizontal Resizing, Toolbar Text Color, Mode Picker Style, UI Scale, Font Scale, Padding Scale, Button Height, and both Rounded Edges settings. Force Black Button Text (Native) is greyed out with ‘Rounded Modern’.

### Common Buttons

Whether the [Common Buttons](AnimPolish-Basic-Use#common-buttons) show, and how they look. UI Scale and Compact Layout scale them along with the rest of the UI. Button Height doesn't affect them, so use these settings instead.

| Setting | Default | Description |
| --- | --- | --- |
| Show Common Buttons | On | Shows the Common Buttons in a pill at the top of the UI, above the tabs. Torn off tool windows always show them, though they leave out buttons not relevant to that tool, such as Jump To Associated UI Section. With it off, the rest of this section is greyed out. |
| Allow Multiple Rows | On | Lets the pill wrap to two rows when the buttons get too wide for the window. With it off, the buttons shrink to fit. |
| Pill Scale % | 100 | Scales the whole pill, from 50 to 200: the round buttons, the spacing between them, and the padding around them. |
| Button Scale % | 100 | Scales the round buttons only, from 50 to 200, without changing the spacing or padding. |
| Padding | 4 | The padding between the round buttons and the edge of the pill, in pixels at 100%, up to 20. Compact Layout halves it. |
| Rounded Edges % | 100 | How round the Common Buttons and the pill behind them are, from 0 to 100. 0 is square, and 100 is fully round. |
| Buttons | All on | One checkbox per Common Button: Paint Deformer Weights, Sculpt Geometry Tool, Delete AnimPolish Systems, Show/Hide Data, Duplicate Deformers, Mute Deformers, Jump To Section, Select Polished Meshes, and Settings. Unchecked buttons are hidden from the pill. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a tool finishes, colored like its section. The same message always gets printed to the command line. |
| Position | Top Center | Where in the viewport the messages show up. Greyed out while Viewport Messages is off. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades, from 1 to 10. |
| Help Messages On UI Hover | On | Shows the tooltips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |
| Help Messages On Menu Hover | On | Shows the tooltips when you hover over a menu item, in the menu bar's menus and in right-click menus. With it off, the same text only shows in Maya's Help Line. Greyed out while Help Messages On UI Hover is off. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | On | Opens AnimPolish docked to the side of Maya. Turn it off to open it as a floating window. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya AnimPolish docks to. Greyed out while Launch Docked is off. |

### User Data

Each path has three icon buttons next to it: **Browse** selects a folder, **Explore** opens it with your default OS file browser, and **Reset** puts it back to its default. The line under each field shows the real folder the path points to, and the small refresh icon before it updates it, such as after you save or open a scene with this window open.

Every path can use `{anipol_user}`, environment variables like `%SHOT%` or `$SHOT`, and `~`. Scene Data Path and Flutter Presets Folder can also use `{anipol_userDataFolder}`, and Scene Data Path can use `{anipol_sceneFolder}`, `{anipol_sceneName}`, and `{anipol_sceneFile}`.

| Setting | Default | Description |
| --- | --- | --- |
| User Data Folder | `animPolish/userData` in your Maya application folder | Where your settings, remembered UI state, copied attributes, and copied weights are saved. Type a new folder or browse to one, and your files are copied there when you press Apply or Okay. Clear the field to go back to the default folder. |
| Scene Data Path | `{anipol_sceneFolder}/animPolish` | Where each scene's caches go, for Repel, Subdue, Smear, Jiggle, and Bake-n-Blend. Each scene gets its own folder there, with a folder per tool inside. The default, ‘Auto’, is an `animPolish` folder next to the scene file, and the Maya project isn't used. The line under it shows where the current scene's caches will go, once the scene is saved. |
| Flutter Presets Folder | `{anipol_userDataFolder}/flutterPresets` | Where Flutter presets are saved and read, such as a shared network folder. The default moves with the User Data Folder. |

Each one can be locked in `settings_overrides.json`. See [Settings Overrides](AnimPolish-Settings-Overrides).

### Settings Overrides (Advanced)

Use this section to force and lock any setting, mode picker, checkbox, field, and such for everyone using this install, with `settings_overrides.json` in the `animPolish2` folder. It covers every setting in this window, the Weights menu's Paint Deformer Weights Options, Paste Mode, and Smooth count, and every tool's parameters in the UI.

| Button | Description |
| --- | --- |
| Adjust Settings Overrides JSON Visually | Opens a window for locking settings in `settings_overrides.json`. It lists everything in the file, nested the same way, with a **Lock** checkbox and a **Value** for each one. |
| Open Settings Overrides JSON | Opens `settings_overrides.json` in your default text editor. |
| Reset Settings Overrides | Sets everything in `settings_overrides.json` back to null, so nothing is locked. |

In the window Adjust Settings Overrides JSON Visually opens:

- **Commit** saves the locked settings to `settings_overrides.json`, and unlocks the rest.
- **Refresh Values From Current UI State** resets every value to the current state of your UI.
- **Update Main UI From Overrides UI** applies the values to the UI and the Settings window, so you can try them out first. Locked settings keep their locked values.
- The checkbox in the **Lock** header locks or unlocks everything. Nothing is saved until you press Commit.
- **Filter** only shows the settings with every word you type in their names, in any order.
- **Open Settings Overrides JSON** and **Reset Settings Overrides** are there too, and work the same as in the Settings window.

Set `settings_overrides.json` to read-only once it's set up, so the locks can't be changed from here. These buttons are greyed out while it's read-only. See [Settings Overrides](AnimPolish-Settings-Overrides).
