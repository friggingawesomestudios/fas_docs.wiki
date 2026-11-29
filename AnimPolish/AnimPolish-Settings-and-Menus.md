
## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. |
| Reset UI State | Clears the remembered UI state and reopens AnimPolish with every section, field, and menu at its default. Settings from the Settings window are not affected. |
| Explore AnimPolish Script Folder | Opens the folder AnimPolish is installed in. |
| Explore User Data Folder | Opens your User Data Folder, where your settings, remembered UI state, and copied attributes are saved. |
| Explore Scene Data Folder | Opens the current scene's folder in the Scene Data Path, where its caches are saved. The scene has to be saved, and the folder is created by the first bake. |
| UI Scale | Shows the current UI Scale % and changes it right away: **Larger** and **Smaller** step it by 5%, or select a preset from 75% to 150%. **View In Settings** opens the Settings window on the Appearance toolbar. Same as changing UI Scale % in Settings and pressing Apply. |

## Common menu

Only shown while Common Button Placement in Settings is 'Common Menu'. It has the same buttons as the [common buttons](AnimPolish-Basic-Use#common-buttons) at the top of the window, with their icons, in the same order, except Paint Deformer Weights, which is always first in the Weights menu. Buttons with a right-click menu become submenus: The click action first, then the right-click items under a divider. Modify Attributes has no click action, so its submenu is just its menu.

## Weights menu

See [Weights](AnimPolish-Weights).

## Utilities menu

See [Utilities Menu](AnimPolish-Utilities-Menu).

## Help menu

| Item | Description |
| --- | --- |
| Getting Started | Opens the Getting Started window, which also shows the first time AnimPolish runs. **Watch Walkthrough Video**, next to Close, opens the walkthrough video. |
| Random Tip | Opens a window with a random AnimPolish tip, and a **New Tip** button for another. The first time after launch, it starts on the last tip the loading screen showed. |
| Walkthrough Video | Opens the walkthrough video, with instructions for each tool. |
| Documentation | Opens this wiki. |
| API | Opens the [API](AnimPolish-API) docs, for running the tools with Python commands. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page, for the standalone version. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks for a newer version of AnimPolish. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Download Standalone Sticky Mod 2 | Opens the store page for the standalone Sticky Mod tool, with its own UI. |

## Settings window

Every setting is saved in `settings.json` in the User Data Folder.

- **Apply** saves and keeps the window open, and **Okay** saves and closes it. AnimPolish reloads if needed.
- Never Hide Data, the two Cache Pipeline: Always Export settings, Lock Horizontal Resizing, Help Messages On UI Hover, and Help Messages On Menu Hover apply to the open UI without a reload.
- **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay.
- **Export** saves every setting to a .json file, to keep or share with other animators, and **Import** loads one. Anything missing from the file goes back to its default.
- Each number has up and down arrows and a reset button next to it. Number and path fields also have a right-click menu with Reset To Default, Copy, Paste, and Clear.

Settings that have no effect with your other choices are greyed out. Hover over one to see which setting is disabling it.

### General

| Setting | Default | Description |
| --- | --- | --- |
| Script Jobs | On | Lets AnimPolish watch the scene, so its lists update automatically, sculpt attributes are renamed when their keys are moved, and unused cache files are deleted on save. Turn it off if your studio doesn't allow script jobs, and use the Refresh buttons instead. |
| Remember UI State | On | Saves the state of the UI (open sections, fields, and menus) when it closes, and restores it the next time it opens. |
| Check For Updates | On | Checks for a newer version once a day when AnimPolish opens. |
| Buttons On Active Toolbars | On | Shows the small icon buttons on each tool's toolbar while it's open or the mouse is over it: the toolbar menu, Focus, Force Open, and Tear Off on the left, and Reset, Load Settings, Utilities, and Help on the right. Sub-toolbars get Focus, Force Open, Reset, and Load Settings. You can also turn it on or off from any toolbar's right-click menu. Greyed out with 'Maya Native - True', which has no toolbar icons. |
| Pause Viewport On Bakes | On | Stops the viewport from redrawing while a tool steps through frames, such as Smear, Subdue, Bake-n-Blend, Quick-Bake, and Alembic exports. Much faster on heavy scenes. |
| Use Sticky Mod 1 Tech | Off | Builds new Sticky Mods with the Sticky Mod 1 node setup, for scenes that have to stay compatible with Sticky Mod 1. Existing Sticky Mods are not affected. **Convert SM2 To SM1** and **Convert SM1 To SM2** in the Sticky Mod Utilities menu (the wrench on its toolbar) convert them. |
| Cache Pipeline: Always Export Normals | Off | Cache Pipeline's Export always writes `geometry_normals.abc` with normals baked in, and the Export Normals checkbox is greyed out. For studios whose renders or other software read the caches directly. Import Normals is not affected. |
| Never Hide Data | Off | Every AnimPolish tool leaves its data nodes visible in the channel box. The Hide Data checkboxes are greyed out, and the Toggle Show/Hide Data common button can only show data. The same checkbox is at the bottom of that button's right-click menu. |
| Cache Pipeline: Always Export Subframes | Off | Cache Pipeline's Export always samples a quarter frame before and after every frame, for motion blur in renders, and the Export Subframes checkbox is greyed out. The caches are about 3 times bigger and take about 3 times as long to export. |
| Use Subframes For In-Scene Caches | Off | Smear, Subdue, Repel, and Jiggle also cache samples between each frame, for smoother motion blur in renders. **Per Frame** sets how many, from 1 to 9: 1 adds one halfway, and 3 adds one every quarter frame. Each one adds about as much caching time and file size as a whole frame. |
| One-At-A-Time UI Focus | Both | Opening a toolbar closes the others at its level, and scrolls the open one to the top. 'Main Toolbars' works on the tools on each tab, 'Sub-Toolbars' on the sub-toolbars inside a tool, and 'Both' on both. 'None' turns it off. You can also change it from any toolbar's right-click menu. |
| Mode Picker Style | Modern Pill | How the mode pickers look, such as Repel's and Smear's. 'Modern Pill' shows them as one rounded bar, and 'Classic Radio' shows plain radio buttons. The Maya Native UI Drawing Styles always use 'Classic Radio'. |
| Auto-Envelope Key Tangent | Linear | The tangents of the envelope keys AnimPolish sets automatically, such as the Blend Start/End keys on Smear and Subdue. Also the default for Sculpt's Key Curves menu. |
| Cache Handle Frames | 0 | Extra frames cached before and after the frame range by Repel, Subdue, Smear, Jiggle, Transform Jiggle, and Bake-n-Blend. Set it to your shot handles so the caches cover the frames outside the cut. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| UI Drawing Style | Rounded Modern | How the UI is drawn, which also sets how fast it opens. The settings a style doesn't use are greyed out. See [UI Drawing Style](#ui-drawing-style). |
| Show Logo | On | Shows the AnimPolish logo at the top of the UI. Turn it off to save space. |
| Emojis | On | Shows emojis in toolbars, tabs, and menus. Turn it off if they show up as boxes or look wrong. |
| Black Text Outlines | Off | Outlines the text in toolbars and tab names in black. |
| Black Emoji Outlines | On | Outlines the emojis in toolbars and tab names in black. |
| Shade Open Sections | On | Fills each open section with a slightly darker gray, so it's easy to see where it ends. |
| Bold Font | Off | Makes all text bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width. When docked, it locks the dock's width too. |
| Force Black Button Text (Native) | On | Only applies with a Maya Native UI Drawing Style. Newer versions of Maya draw light gray text on icon buttons, even light colored ones. This gives them black or white text the way older versions of Maya did, so light buttons get black text. |
| Force Colored Warnings | Off | Makes warnings yellow and errors red in the command line at the bottom of Maya. In Maya 2025+, those colors otherwise only show while the command line has focus. |
| Color Palette | Colorful - Default | The colors of the toolbars and buttons. Rainbow Gradient palettes run in hue order down the Deformers tab, palettes named after a color use it for every toolbar, Gradient palettes change color from one toolbar to the next, 'Colorful - Colorblind Safe' uses colors that stay distinct for the common kinds of colorblindness, and 'Grayscale - Native' matches Maya's own grays. **Choose With Preview** shows a picture of every palette, and clicking one applies it right away. |
| Toolbar Text Color | Auto | The text color on the toolbars. 'Auto' uses the Color Palette's own text color, which is white for most palettes. 'Black' always uses black. |
| UI Scale % | 100 | Scales the text, buttons, fields, and tabs together, from 75 to 150. The UI Scale submenu in the General menu changes it too. |
| Font Scale % | 100 | Scales the text, from 75 to 150. 100 matches Maya's text size at your Interface Scaling. Raising it also raises Button Height when needed, so the text still fits in the buttons. |
| Padding Scale % | 100 | Scales the gaps and margins around everything, from 25 to 200. It grows with UI Scale too, and this scales it on top of that. |
| Button Height % | 100 | Scales the height of buttons, from 60 to 200. It can't go below the height the text needs at the current Font Scale, which is higher with Compact Layout on. |
| Darken Sub-Sections % | 0 | Darkens the sub-toolbars inside each tool, from 0 to 60, so they're easier to tell apart from the toolbar they're in. Some palettes darken them already, and whichever is darker is used. |
| Rounded Edges - Buttons % | 50 | How round the corners of buttons and menus are, from 0 to 100. 0 is square, and 100 is fully round. |
| Rounded Edges - Misc % | 50 | How round the corners of tabs, toolbars, and section shading are, from 0 to 100. 0 is square. |
| Compact Layout | Off | Reduces the spacing inside sections and around the separators between them, so more fits on screen. |
| Only Use Short Buttons | Off | Makes the tall buttons the same height as the short ones. Always on while Compact Layout is on. |

#### UI Drawing Style

- **Rounded Modern (Slow Launch, Recommended)**: AnimPolish's own fonts, colors, and rounded buttons.
- **Maya Native - Emulated (Faster Launch)**: Maya's own look, with a few fixes, such as centered buttons and toolbar icons.
- **Maya Native - True (Fastest Launch, High Compatibility)**: The UI exactly as Maya draws it, with no toolbar icons. Use it if the UI looks broken in your version of Maya.

Both Maya Native styles hide the logo, and grey out Show Logo, the outline settings, Shade Open Sections, Bold Font, Lock Horizontal Resizing, Toolbar Text Color, Mode Picker Style, UI Scale, Font Scale, Padding Scale, Button Height, and both Rounded Edges settings.

### Common Buttons

Where the [common buttons](AnimPolish-Basic-Use#common-buttons) go, and how they're sized. UI Scale and Compact Layout scale them along with the rest of the UI. Button Height doesn't affect them, so use these settings instead.

| Setting | Default | Description |
| --- | --- | --- |
| Common Button Placement | Pill At Top Of UI | 'Pill At Top Of UI' pins the buttons above the tabs, under the logo. 'Common Menu' puts the same buttons in a Common menu after General, with their right-click items as submenus. 'Hide All' removes them. The tools are still available in the sections and menus they come from. |
| Allow Multiple Rows | On | Lets the buttons wrap to two rows when they're too wide for the window. Off keeps one row and shrinks the buttons to fit. |
| Pill Scale % | 100 | Scales the buttons, the spacing between them, and the padding around them together, from 50 to 200. |
| Button Scale % | 100 | Scales only the buttons, from 50 to 200. The spacing and padding are not affected. |
| Padding | 4 | The space between the buttons and the edge of their background, in pixels at 100%. Compact Layout halves it. |
| Rounded Edges - Common Buttons % | 100 | How round the common buttons and their background are, from 0 to 100. 0 is square, and 100 is fully round. |
| Buttons | All on | One checkbox per button. Unchecked buttons are hidden from the top of the UI and from the Common menu. Paint Deformer Weights is greyed out with 'Common Menu', since it's never in that menu. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a tool finishes, colored like its section. The same message is always printed to the command line. |
| Position | Top Center | Where in the viewport the messages are shown. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades, from 1 to 10. |
| Help Messages On UI Hover | On | Shows the popup tips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |
| Help Messages On Menu Hover | On | Shows the popup tips when you hover over a menu item, in the menu bar's menus and in right-click menus. With it off, the same text only shows in Maya's Help Line. Greyed out while Help Messages On UI Hover is off. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | On | Opens AnimPolish docked to the side of Maya. Turn it off to open it as a floating window. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya AnimPolish docks to. |

### User Data

Each path has three icon buttons next to it: **Browse** selects a folder, **Explore** opens it with your default OS file browser, and **Reset** puts it back to its default. The line under each field shows the real folder the path points to, and the small refresh icon before it updates it, such as after you save or open a scene with this window open.

Every path can use `{anipol_user}`, environment variables such as `%SHOT%` or `$SHOT`, and `~`. Scene Data Path and Flutter Presets Folder can also use `{anipol_userDataFolder}`, and Scene Data Path can use `{anipol_sceneFolder}`, `{anipol_sceneName}`, and `{anipol_sceneFile}`.

| Setting | Default | Description |
| --- | --- | --- |
| User Data Folder | `animPolish/userData` in your Maya application folder | Where your settings, remembered UI state, copied attributes, and copied weights are saved. Type a new folder or browse to one, and your files are copied there when you press Apply or Okay. Clear the field to go back to the default. |
| Scene Data Path | `{anipol_sceneFolder}/animPolish` | Where each scene's caches go, for Repel, Subdue, Smear, Jiggle, and Bake-n-Blend. Each scene gets its own folder there, with a folder per tool inside. The default is an `animPolish` folder next to the scene file, and the Maya project isn't used. |
| Flutter Presets Folder | `{anipol_userDataFolder}/flutterPresets` | Where Flutter presets are saved and read. Point everyone at the same network folder to share presets. The default moves with the User Data Folder. |

Each one can be locked in `settings_overrides.json`. See [Studio Admin](AnimPolish-Studio-Admin).

### Settings Overrides (Advanced)

Locks settings for everyone using this install, with `settings_overrides.json` in the `animPolish2` folder. It covers these settings, the Weights menu's options, and every tool's options in the main window.

| Button | Description |
| --- | --- |
| Adjust Settings Overrides JSON Visually | Opens a window that lists everything in the file, nested the same way, with a **Lock** checkbox and a value for each setting. |
| Open Settings Overrides JSON | Opens the file in your default text editor. |
| Reset Settings Overrides | Sets everything in the file back to null, so nothing is locked. |

In the window Adjust Settings Overrides JSON Visually opens:

- **Commit** saves the locked settings, and sets the rest back to null.
- **Refresh Values From Current UI State** fills the values in from your UI.
- **Update Main UI From Overrides UI** applies the values to the UI and rebuilds it, so you can try them out first.
- The checkbox in the **Lock** header locks or unlocks everything.
- **Filter** shows only the settings with every word you type in their names, in any order.
- **Open Settings Overrides JSON** and **Reset Settings Overrides** are there too, and work the same as in the Settings window.

Make the file read-only once it's set up, so the locks can't be changed from here. These buttons are greyed out while it's read-only. See [Studio Admin](AnimPolish-Studio-Admin).

