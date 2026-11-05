
## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. |
| Reset UI State | Clears the remembered UI state and reopens AnimPolish with every section, field, and menu back at its default. Settings are not affected. |
| Browse AnimPolish Script Folder | Opens the folder AnimPolish is installed in. |
| Explore User Data Folder | Opens your User Data Folder, where your settings, remembered UI state, and copied attributes are saved. |
| Explore Scene Data Folder | Opens the current scene's folder in the Scene Data Path, where its caches are. The scene has to be saved, and the first bake makes the folder. |

## Common menu

Only there while Common Button Placement in Settings is Common Menu. It has the same buttons as the pill of [common buttons](AnimPolish-Basic-Use#common-buttons) at the top of the window, with their icons, in the same order. Buttons with a right-click menu become submenus: the click action first, then the right-click items under a line.

## Weights menu

See [Weights](AnimPolish-Weights).

## Utilities menu

See [Utilities Menu](AnimPolish-Utilities-Menu).

## Help menu

| Item | Description |
| --- | --- |
| Quick Tips | Opens the Quick Tips window, which also shows the first time AnimPolish runs. |
| Walkthrough Video | Opens the walkthrough video, with instructions for each tool. |
| Documentation | Opens this wiki. |
| AnimPolish Store Page | Opens the AnimPolish store page, where new versions are downloaded. |
| Sticky Mod Store Page | Opens the Sticky Mod store page, for the standalone version. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks online for a newer version of AnimPolish. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Download Standalone Sticky Mod 2 | Opens the store page for the standalone Sticky Mod tool, with its own UI. |

## Settings window

Every setting is saved in `settings.json` in the User Data Folder. **Apply** saves and keeps the window open, **Okay** saves and closes it, and AnimPolish reloads if needed. **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay. Settings that do nothing with your other choices are greyed out right away, and hovering over one says which setting is greying it out. **Export** saves everything in the window to a .json file, to keep or share with other animators, and **Import** fills the window from one. Anything missing from the file goes back to its default.

### General

| Setting | Default | Description |
| --- | --- | --- |
| Script Jobs | On | Lets AnimPolish watch the scene, so its lists update automatically, sculpt attributes get renamed when their keys are moved, and unused cache files get cleaned up on save. Turn off if your studio doesn't allow script jobs, and use the Refresh buttons instead. |
| Remember UI State | On | Saves the state of the UI (open sections, fields, and menus) when it closes, and restores it next time. |
| Check For Updates | On | Checks online for a newer version once a day when AnimPolish opens. |
| Show Help Sections | On | Shows the Help section at the bottom of each tool. |
| One-At-A-Time UI Focus | On | Opening a tool's section closes the other sections on that tab, and scrolls the open one to the top. |
| Use Sticky Mod 1 Tech | Off | New Sticky Mods get built with the Sticky Mod 1 node setup, for scenes that have to stay compatible with Sticky Mod 1. Existing ones aren't changed. **Utilities > Sticky Mod > Convert SM2 To SM1** and **Convert SM1 To SM2** switch them. |
| Pause Viewport On Bakes | On | Stops the viewport from redrawing while a tool steps through frames, like Smear, Subdue, Iron Bake, Bake-n-Blend, Quick-Bake, and Alembic exports. Much faster on heavy scenes. Turn it off to watch the bake happen. |
| Cache Pipeline: Always Export Normals | Off | The Cache Pipeline's Export always writes `geometry_normals.abc` with normals baked in, and the Export Normals checkbox gets grayed out. For studios whose renders or other software read the caches directly. Import Normals isn't affected. |
| Cache Pipeline: Always Export Subframes | Off | The Cache Pipeline's Export always samples a quarter frame before and after every frame, for motion blur in renders, and the Export Subframes checkbox gets grayed out. The caches get about 3 times bigger and take about 3 times as long to export. |
| Cache Handle Frames | 0 | Extra frames cached before and after the frame range by Smear, Subdue, Baked Smooth Iron, and Bake-n-Blend. Set it to your shot handles so the caches cover the frames outside the cut too. |
| Auto-Envelope Key Tangent | Linear | The tangents used on the envelope keys AnimPolish sets for you, like the blend in and out keys on Smear and Subdue. Also what Sculpt's Key Curves menu starts on. Iron Bake's on and off keys always stay stepped. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| Show Logo | On | Shows the AnimPolish logo at the top of the UI. Turn off to save space. |
| Emojis | On | Shows emojis in section titles, tabs, and menus. Turn off if they show up as boxes or look wrong. |
| Black Text Outlines | Off | Outlines the text in section titles and tab names in black. |
| Black Emoji Outlines | On | Outlines the emojis in section titles and tab names in black. |
| Shade Open Sections | On | Fills each open section with a slightly darker gray, so it's easy to see where it ends. |
| Bold Font | Off | Makes all text bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width. When docked, it locks the dock's width too. |
| Native Maya Styling | Off | Uses Maya's native look instead of AnimPolish's own fonts, colors, and rounded buttons. Turn on if the UI looks broken in your version of Maya. The settings it doesn't use get greyed out, and the logo is hidden. |
| Force Black Button Text (Native) | On | Only works while Native Maya Styling is on. Newer versions of Maya draw light gray text on icon buttons, even light colored ones. This gives them black or white text the way older versions of Maya did, so light buttons get black text. |
| Force Colored Warnings | On in 2025+ | Makes warnings yellow and errors red in the command line at the bottom of Maya. In Maya 2025 and up, those colors otherwise only show while the command line has focus. |
| Color Palette | Rainbow - Default | Colors for the section headers and buttons. Palettes named after a color use it for every section header, Gradient palettes change color from one section to the next, Rainbow - Colorblind Safe uses colors that stay apart for the common kinds of colorblindness, and Grayscale - Native matches Maya's own grays. **Choose With Preview** opens pictures of every palette, and clicking one uses it right away. |
| Section Header Text Color | Auto | The text color on the colored section bars. Auto uses the Color Palette's own text color, which is white for most palettes. Black always uses black. |
| UI Scale % | 100 | Scales the text, buttons, fields, and tabs together, from 75 to 200. UI Scale times Font Scale can't go over 250%, so the window doesn't get too wide. |
| Font Scale % | 100 | Scales the text, from 75 to 200. 100 matches Maya's text size at your Interface Scaling. Raising it raises Button Height too when needed, so the text still fits in the buttons. |
| Button Height % | 100 | Scales the height of buttons, from 60 to 200. It can't go below 60% of Font Scale, or 80% with Compact Layout on, so the text still fits. |
| Darken Sub-Sections % | 0 | Makes the bars of sections inside other sections darker than the one they're in. Some palettes darken them already, and whichever is darker gets used. |
| Compact Layout | Off | Less empty room inside sections and around the lines between them, so more fits on screen. |

### Common Buttons

Where the [common buttons](AnimPolish-Basic-Use#common-buttons) go and how the pill looks. UI Scale and Compact Layout size the pill along with the rest of the UI. Button Height doesn't; these settings do.

| Setting | Default | Description |
| --- | --- | --- |
| Common Button Placement | Pill At Top Of UI | **Pill At Top Of UI** keeps the round buttons under the logo. **Common Menu** puts the same buttons in a Common menu after General instead, with their right-click items as submenus. **Hide All** takes them away. The tools are still in the sections and menus they come from. |
| Allow Multiple Rows | On | Lets the pill go to two rows when the buttons get too wide for the window. Off keeps one row and shrinks the buttons to fit. |
| Pill Scale % | 100 | Makes the whole pill bigger or smaller: the buttons, the room between them, and the padding around them, from 50 to 200. |
| Button Scale % | 100 | Makes the buttons bigger or smaller on their own, from 50 to 200, leaving the room between them and the padding as they are. |
| Padding | 4 | The room between the buttons and the edge of the pill, in pixels at 100%. Compact Layout halves it. |
| Buttons | All on | One checkbox per button. Unticked ones don't show in the pill or the Common menu. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a tool finishes, colored like its section. The same message always gets printed to the command line too. |
| Position | Top Center | Where in the viewport the messages show up. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades, from 1 to 10. |
| Help Messages On UI Hover | On | Shows the popup tips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | On | Opens AnimPolish docked to the side of Maya. Turn off to open it as a floating window. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya AnimPolish docks to. |

### User Data

**User Data Folder** is where your settings, remembered UI state, and copied attributes are saved. By default it's an `animPolish/userData` folder in your Maya application folder, next to your prefs. Type or **Browse** to a new folder, and your files get copied there when you press Apply or Okay. Clear it to go back to the default. **Open** opens it. It can be locked with `user_data_folder` in `settings_overrides.json`.

**Scene Data Path** is where each scene's caches go, for Smear, Subdue, Baked Smooth Iron, and Bake-n-Blend. Each scene gets its own folder there, with a folder per tool inside. **Browse** picks a folder, and **Auto** puts it back to `{sceneFolder}/animPolish`, an `animPolish` folder next to the scene file. The path can use `{sceneFolder}`, `{sceneName}`, `{sceneFile}`, and `{user}`, and environment variables like `%SHOT%` or `$SHOT`, so a studio can send caches wherever its pipeline wants them. The line under it shows where the open scene's caches go. **Refresh** updates it after you save or open a scene with this window up. Nothing here uses the Maya project.

### Settings Overrides (Advanced)

Locks settings for everyone using this install, with `settings_overrides.json` in the `animPolish2` folder. It covers these settings, the Weights menu's options, and every section's options in the main window.

| Button | Description |
| --- | --- |
| Adjust Settings Overrides JSON Visually | Opens a window that lists everything in the file, nested the same way, with a **Lock** tick and a value for each one. **Commit** saves the locked ones, and sets the rest back to null. **Refresh Values From Current UI State** fills the values in from your UI, and **Update Main UI From Overrides UI** puts them on the UI and rebuilds it, so you can try them out first. The tick in the **Lock** header locks or unlocks everything, and **Filter** shows only the settings with every word you type in their names, in any order. |
| Open Settings Overrides JSON | Opens the file in your default text editor. |
| Reset Settings Overrides | Sets everything in the file back to null, so nothing is locked. |

Make the file read-only once it's set up, so nobody can change it from here. These buttons grey out on their own while it's read-only. See [Studio Admin](AnimPolish-Studio-Admin).

