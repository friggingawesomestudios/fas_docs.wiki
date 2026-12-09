<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [The Overrides File](#the-overrides-file)
  - [From the Settings Window](#from-the-settings-window)
  - [Settings Overrides Window](#settings-overrides-window)
  - [Common Studio Settings](#common-studio-settings)
  - [Settings Overrides JSON Keys](#settings-overrides-json-keys)
    - [main_settings](#main_settings)
    - [menus](#menus)
    - [sculpt](#sculpt)
    - [sticky_mod](#sticky_mod)
    - [glue](#glue)
    - [repel](#repel)
    - [iron](#iron)
    - [inflate](#inflate)
    - [subdue](#subdue)
    - [schmear](#schmear)
    - [blubber](#blubber)
    - [whiplash](#whiplash)
    - [flutter](#flutter)
    - [searchlight](#searchlight)
    - [shader_roulette](#shader_roulette)
    - [arc_rider](#arc_rider)
    - [bake_n_blend](#bake_n_blend)
    - [cache_flow](#cache_flow)
<!-- /contents -->

# Overview

`settings_overrides.json` locks nearly any setting or UI parameter, so it can't be changed in the UI. It applies to everyone using the install, so it works the same on your own install as on a shared one. For shared installs, see [Studio Admin](AnimPolish-Studio-Admin).

# Technical Documentation

## The Overrides File

`settings_overrides.json` sits in the `animPolish2` folder, next to `ui.py`. It lists every Settings window setting, Weights menu option, and UI parameter, all set to `null`, which changes nothing. Fields that pick things in the scene, like the ones with a Load button and custom frame ranges, aren't in it. Put a value in place of `null` to lock it for everyone:

- `true` and `false` for checkboxes and on/off settings.
- The exact text from the menu or mode picker, in quotes, like `"Left"`.
- A number, in the range of the field.
- A path or text, in quotes.

Locked settings are greyed out in the UI, their tooltips start with ‘Locked in settings_overrides.json.’, and Restore Defaults doesn't change them. Anything misspelled or out of range is skipped, with a warning in the Script Editor.

The file is nested like the UI: `main_settings` has a section for each part of the Settings window, `menus` has the Weights menu's options, and each tool has its own section, with a section inside it for each sub-toolbar. This example turns off update checks, docks to the left, gives each user their own folder on a server, and keeps Sculpt's Vis Toggle on:

```json
{
    "main_settings": {
        "general": {
            "check_for_updates": false
        },
        "docking": {
            "dock_side": "Left"
        },
        "user_data": {
            "user_data_folder": "//server/animPolish_users/%USERNAME%"
        }
    },
    "sculpt": {
        "vis_toggle": true
    }
}
```

On machines with no internet access, or behind a proxy, set `check_for_updates` to `false` to skip the daily check.

Settings missing from the file are added back as `null`. If it's deleted or emptied, AnimPolish creates a new one the next time it opens, and settings added in new versions are added to it as `null`. The tools' sections get their names from the toolbar titles and labels in the UI, so they're added the first time the UI opens. Options that were renamed or removed in a new version drop out of the file when they're still `null`. If one was set, it stays, with a warning that it isn't a setting. The installer preserves the file when it reinstalls or updates.

## From the Settings Window

The **Settings Overrides (Advanced)** section of the Settings window has buttons for the file:

- **Adjust Settings Overrides JSON Visually** opens the AnimPolish Settings Overrides window (below).
- **Open Settings Overrides JSON** opens the file in your default text editor.
- **Reset Settings Overrides** sets everything in it back to `null`, so nothing is locked.

Once it's set up, make `settings_overrides.json` read-only (or the whole install folder). The buttons are greyed out when the file is read-only, so the locks can't be changed from the Settings window.

## Settings Overrides Window

Lists everything in the file in **Feature**, **Value**, and **Lock** columns, nested the same way as the file.

| Control | What It Does |
| --- | --- |
| **Filter** | Only shows settings with every word you type in their names, in any order. The Clear icon empties it. |
| **Filter For Common Studio Settings** | Filters the list to only show the settings commonly locked for a group of users, or shows all of them again. These are the ones in [Common Studio Settings](#common-studio-settings), and it works together with **Filter**. While it's on, the Filter field shows ‘Common Studio Settings’, and the Clear icon turns it off too. |
| **Lock** | Locks the setting to the value next to it, once you press **Commit**. The checkbox in the **Lock** header locks or unlocks every setting in the list. |
| **Value** | The value the setting gets locked to. |
| **Open Settings Overrides JSON** | Opens the file in your default text editor. |
| **Reset Settings Overrides** | Sets everything in the file back to `null`, so nothing is locked. |
| **Refresh Values From Current UI State** | Resets every value to the current state of your UI, so you can set things up in AnimPolish first. |
| **Update Main UI From Overrides UI** | Applies the values from this window to the UI and Settings window, to try them out before committing them. Locked settings keep their locked values. |
| **Commit** | Saves the locked settings to `settings_overrides.json`, and sets the rest back to `null`. |

## Common Studio Settings

Settings worth locking for a group of users. Every name is listed in [Settings Overrides JSON Keys](#settings-overrides-json-keys). **Filter For Common Studio Settings** in the [Settings Overrides window](#settings-overrides-window) shows only these.

| Name | Recommendation |
| --- | --- |
| `main_settings > general > check_for_updates` | `false`, so users stay on the version you installed. It also skips the daily check on machines with no internet access. |
| `main_settings > ui_behavior > long_launch_popup` | `false`, so users aren't offered the Compatibility Wizard after slow launches, such as when you've already set the UI Drawing Style for them. |
| `main_settings > ui_behavior > os_compatibility_popup` | `false` once you've checked the UI on your studio's operating system, so users aren't asked to walk through the Compatibility Wizard. |
| `main_settings > user_data > user_data_folder` | A server folder with the user name in it, for users who move between machines. See [User Data Folder](AnimPolish-Studio-Admin#user-data-folder). |
| `main_settings > user_data > scene_data_path` | A path in your shot or cache folders, so geometry caches are written where your pipeline expects. See [Scene Data Path](AnimPolish-Studio-Admin#scene-data-path). |
| `main_settings > user_data > flutter_presets_folder` | One network folder, so everyone shares the same Flutter presets. See [Flutter Presets Folder](AnimPolish-Studio-Admin#flutter-presets-folder). |
| `main_settings > general > cache_handle_frames` | Your shot handle length, so baked caches cover the frames outside the cut. |
| `cache_flow > settings > export_normals` | Usually left unlocked. The intended workflow is for artists to export without normals while working, then turn them back on for the final export in cache-based pipelines, where renders or other software read the caches directly. That leaves room for user error, so lock it to `true` if a final export without normals is a risk, at the cost of slower exports. |
| `cache_flow > settings > import_normals` | `false` (the default), so cached scenes play back faster while polishing. Depending on the mesh, normals slow playback to some degree. `true` only if hard-surface parts need to shade like the original. |
| `main_settings > appearance > ui_drawing_style` | `"Safe Mode (Fastest Launch, High Compatibility)"` if the UI looks broken on your machines. It also launches the fastest. |

## Settings Overrides JSON Keys

Each setting is described in [Settings and Menus](AnimPolish-Settings-and-Menus#settings-window), and each UI parameter on its tool's page. These are their names in `settings_overrides.json` as of this version, in the same order as the file. A `>` is a section inside a section.

### main_settings

The [Settings window](AnimPolish-Settings-and-Menus#settings-window), one section per part of it. The checkboxes under Buttons in Common Buttons show or hide each Common Button.

| Name | Label | Values |
| --- | --- | --- |
| `general > script_jobs` | Script Jobs | `true`, `false` |
| `general > check_for_updates` | Check For Updates | `true`, `false` |
| `general > pause_viewport_on_bakes` | Pause Viewport On Bakes | `true`, `false` |
| `general > use_sticky_mod_1_tech` | Use Sticky Mod 1 Tech | `true`, `false` |
| `general > cache_flow_always_export_normals` | Cache Flow: Always Export Normals | `true`, `false` |
| `general > never_hide_data` | Never Hide Data | `true`, `false` |
| `general > cache_flow_always_export_subframes` | Cache Flow: Always Export Subframes | `true`, `false` |
| `general > use_subframes_for_in_scene_caches` | Use Subframes For In-Scene Caches | `true`, `false` |
| `general > subframes_per_frame` | Per Frame (Use Subframes For In-Scene Caches) | 1 to 9 |
| `general > auto_envelope_key_tangent` | Auto-Envelope Key Tangent | `"Auto-Tangent"`, `"Linear"`, `"Stepped"` |
| `general > cache_handle_frames` | Cache Handle Frames | 0 to 100 |
| `ui_behavior > remember_ui_state` | Remember UI State | `true`, `false` |
| `ui_behavior > long_launch_popup` | Long Launch Popup | `true`, `false` |
| `ui_behavior > os_compatibility_popup` | OS Compatibility Popup | `true`, `false` |
| `ui_behavior > one_at_a_time_ui_focus` | One-At-A-Time UI Focus | `"Main Toolbars"`, `"Sub-Toolbars"`, `"Both"`, `"None"` |
| `ui_behavior > toolbar_button_location` | Toolbar Button Location | `"On Active Toolbars (Not Available In Safe Mode)"`, `"Inside Tools"`, `"Off (Still Available On Toolbar Right-Click)"` |
| `appearance > ui_drawing_style` | UI Drawing Style | `"Rounded Modern (Slow Launch, Recommended)"`, `"Maya Classic (Faster Launch)"`, `"Safe Mode (Fastest Launch, High Compatibility)"` |
| `appearance > show_logo` | Show Logo | `true`, `false` |
| `appearance > emojis` | Emojis | `true`, `false` |
| `appearance > black_text_outlines` | Black Text Outlines | `true`, `false` |
| `appearance > black_emoji_outlines` | Black Emoji Outlines | `true`, `false` |
| `appearance > shade_open_sections` | Shade Open Sections | `true`, `false` |
| `appearance > bold_font` | Bold Font | `true`, `false` |
| `appearance > lock_horizontal_resizing` | Lock Horizontal Resizing | `true`, `false` |
| `appearance > accurate_text_colors` | Accurate Text Colors (Native) | `true`, `false` |
| `appearance > force_colored_warnings` | Force Colored Warnings | `true`, `false` |
| `appearance > color_palette` | Color Palette | A name from its menu, like `"Colorful - Default"`, `"Colorful - Vibrant"`, `"Colorful - Faded"` |
| `appearance > toolbar_text_color` | Toolbar Text Color | `"Auto"`, `"Black"` |
| `appearance > mode_picker_style` | Mode Picker Style | `"Modern Pill"`, `"Classic Radio"` |
| `appearance > ui_scale` | UI Scale % | 75 to 150 |
| `appearance > font_scale` | Font Scale % | 75 to 150 |
| `appearance > padding_scale` | Padding Scale % | 25 to 200 |
| `appearance > button_height` | Button Height % | 60 to 200 |
| `appearance > darken_sub_sections` | Darken Sub-Sections % | 0 to 60 |
| `appearance > rounded_edges_buttons` | Rounded Edges - Buttons % | 0 to 100 |
| `appearance > rounded_edges_misc` | Rounded Edges - Misc % | 0 to 100 |
| `appearance > compact_layout` | Compact Layout | `true`, `false` |
| `appearance > only_use_short_buttons` | Only Use Short Buttons | `true`, `false` |
| `common_buttons > show_common_buttons` | Show Common Buttons | `true`, `false` |
| `common_buttons > common_buttons_allow_multiple_rows` | Allow Multiple Rows | `true`, `false` |
| `common_buttons > pill_scale` | Pill Scale % | 50 to 200 |
| `common_buttons > common_button_scale` | Button Scale % | 50 to 200 |
| `common_buttons > common_button_padding` | Padding | 0 to 20 |
| `common_buttons > rounded_edges` | Rounded Edges % | 0 to 100 |
| `common_buttons > common_button_paint_deformer_weights` | Paint Deformer Weights | `true`, `false` |
| `common_buttons > common_button_sculpt_geometry_tool` | Sculpt Geometry Tool | `true`, `false` |
| `common_buttons > common_button_delete_deformers` | Delete AnimPolish Systems | `true`, `false` |
| `common_buttons > common_button_mute_deformers` | Mute Deformers | `true`, `false` |
| `common_buttons > common_button_select_polished_meshes` | Select Polished Meshes | `true`, `false` |
| `common_buttons > common_button_jump_to_section` | Jump To Section | `true`, `false` |
| `common_buttons > common_button_duplicate_deformers` | Duplicate Deformers | `true`, `false` |
| `common_buttons > common_button_show_hide_data` | Show/Hide Data | `true`, `false` |
| `common_buttons > common_button_settings` | Settings | `true`, `false` |
| `help_messages > viewport_messages` | Viewport Messages | `true`, `false` |
| `help_messages > message_position` | Position | `"Top Left"`, `"Top Center"`, `"Top Right"`, `"Center"`, `"Bottom Left"`, `"Bottom Center"`, `"Bottom Right"` |
| `help_messages > message_time` | Message Time (sec) | 1 to 10 |
| `help_messages > help_messages_on_ui_hover` | Help Messages On UI Hover | `true`, `false` |
| `help_messages > help_messages_on_menu_hover` | Help Messages On Menu Hover | `true`, `false` |
| `docking > launch_docked` | Launch Docked | `true`, `false` |
| `docking > dock_side` | Dock Side | `"Right"`, `"Left"` |
| `user_data > user_data_folder` | User Data Folder | Text in quotes |
| `user_data > scene_data_path` | Scene Data Path | Text in quotes |
| `user_data > flutter_presets_folder` | Flutter Presets Folder | Text in quotes |

### menus

The Weights menu's options. Paint Options are in its Paint Deformer Weights Options submenu.

| Name | Label | Values |
| --- | --- | --- |
| `weights > paint_options > native_map_list` | Native Map List | `true`, `false` |
| `weights > paint_options > include_referenced_deformers` | Include Referenced Deformers | `true`, `false` |
| `weights > paint_options > include_pre_skin_deformers` | Include Pre-Skin Deformers | `true`, `false` |
| `weights > paint_options > include_non_animpolish_deformers` | Include Non-AnimPolish Deformers | `true`, `false` |
| `weights > paint_options > categorize` | Categorize | `true`, `false` |
| `weights > paint_options > sort` | Sort | `"Deformation Order"`, `"Alphabetical"` |
| `weights > paste_mode` | Paste Mode | `"Replace"`, `"Add"`, `"Subtract"`, `"Multiply"`, `"Max"` |
| `weights > smooth_count` | Smooth Count | A whole number from 0 up |

### sculpt

The Sculpt section.

| Name | Label | Values |
| --- | --- | --- |
| `sculpt_color` | Sculpt Color | A name from its menu, like `"None"`, `"Red"`, `"Orange"` |
| `from_zero` | From Zero | `"All Sculpts"`, `"Standard"`, `"P2P"`, `"Current P2P Lv"` |
| `space` | Space | `"World"`, `"Local"` |
| `key_curves` | Key Curves | `"Auto-Tangent"`, `"Linear"`, `"Stepped"` |
| `show_space_in_attr` | Show Space In Attr | `true`, `false` |
| `vis_toggle` | Vis Toggle | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `sculpt_mode` | Standard / Pose-To-Pose | `"Standard"`, `"Pose-To-Pose"` |
| `blend_in` | Blend In | A whole number from 0 up |
| `hold` | Hold | A whole number from 0 up |
| `blend_out` | Blend Out | A whole number from 0 up |
| `prefix` | Prefix | Text in quotes |
| `automatic_blend_shape_assignment` | Automatic Blend Shape Assignment | `true`, `false` |
| `level` | Level (Pose-To-Pose) | A whole number from 1 up |
| `name` | Name (Pose-To-Pose Level) | Text in quotes |
| `update_sculpt_names_on_key_shift` | Update Sculpt Names On Key Shift (Sculpt Utilities menu) | `true`, `false` |
| `blend_sculpt > blend_to` | Blend To | A name from its menu, like `"Erase All Sculpts"`, `"Erase In-Progress Sculpt"`, `"Previous/Next Sculpt"` |
| `blend_sculpt > blend_style` | Blend Style | `"Replace"`, `"Add"`, `"Subtract"` |
| `blend_sculpt > limit_to_current_p2p_lv_for_p2p_sculpts` | Limit To Current P2P Lv For P2P Sculpts | `true`, `false` |
| `blend_sculpt > blend_in_mirror` | Blend In Mirror | `"+X to -X"`, `"-X to +X"`, `"+Y to -Y"`, `"-Y to +Y"`, `"+Z to -Z"`, `"-Z to +Z"` |
| `blend_sculpt > blend_in_smeared` | Blend In Smeared | `"Last Frame"`, `"Last Sculpt"`, `"Custom"` |
| `blend_sculpt > frame` | Frame | Any whole number |
| `blend_sculpt > directional_shaping_smoothness` | Directional Shaping Smoothness | 0 to 1 |
| `silhouette_lattice > space` | Space | `"Camera"`, `"World"`, `"Object"` |
| `silhouette_lattice > camera` | Camera | `"Active Viewport"`, or a camera name |
| `silhouette_lattice > density` | Density | 2 to 15 |
| `silhouette_lattice > padding` | Padding % | 0 to 50 |
| `silhouette_lattice > falloff` | Falloff | A number from 0.01 up |
| `silhouette_lattice > create_controls` | Create Controls | `true`, `false` |

### sticky_mod

The Sticky Mod section.

| Name | Label | Values |
| --- | --- | --- |
| `falloff_radius` | Falloff Radius | A number from 0.01 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `mod_color` | Mod Color | A name from its menu, like `"Default"`, `"Red"`, `"Orange"` |
| `offset_color` | Offset Color | A name from its menu, like `"Red"`, `"Orange"`, `"Yellow"` |
| `mod_style` | Mod Style | A name from its menu, like `"Display Handle"`, `"Cube"`, `"Sphere"` |
| `nurbs_scale` | Nurbs Scale | A number from 0.01 up |
| `show_offset_sphere` | Show Offset Sphere | `true`, `false` |
| `show_axis` | Show Axis | `true`, `false` |
| `force_display` | Force Display | `true`, `false` |
| `create_layer` | Create Layer | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |
| `naming > suffix` | Suffix | Text in quotes |
| `naming > underscore_stripping` | Underscore Stripping | A whole number from 0 up |
| `naming > custom_stripping` | Custom Stripping | Text in quotes |
| `list > highlight_active_on_current_frame` | Highlight Active On Current Frame | `true`, `false` |
| `list > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |

### glue

The Glue section.

| Name | Label | Values |
| --- | --- | --- |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `shrink_wrap_attribute` | Shrink Wrap Attribute | `true`, `false` |
| `wrap_falloff` | Wrap Falloff | A whole number from 0 up |
| `re_glue_from_current_frame` | Re-Glue From Current Frame | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### repel

The Repel section.

| Name | Label | Values |
| --- | --- | --- |
| `repel_mode` | Mode | `"Others"`, `"Self (Auto)"`, `"Self (Manual)"` |
| `custom_neutral_frame` | Custom Neutral Frame (checkbox) | `true`, `false` |
| `repel_neutral` | Custom Neutral Frame (field) | Any whole number |
| `update_components_on_re_eval` | Update Components On Re-Eval | `true`, `false` |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `gap` | Gap | A number from 0 up |
| `softness` | Softness | A whole number from 0 up |
| `ease` | Ease | A number from 0 up |
| `iterations` | Iterations | A whole number from 1 to 16 |
| `persistent_repel` | Persistent Repel | `true`, `false` |
| `direction` | Direction (Persistent Repel) | `"In"`, `"Out"` |
| `subdue_motion` | Subdue Motion (checkbox) | `true`, `false` |
| `repel_motion` | Subdue Motion (field) | A whole number from 1 up |
| `iron_deformation` | Iron Deformation (checkbox) | `true`, `false` |
| `repel_iron` | Iron Deformation (field) | A whole number from 1 to 100 |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### iron

The Iron section.

| Name | Label | Values |
| --- | --- | --- |
| `iterations` | Iterations | A whole number from 1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### inflate

The Inflate section.

| Name | Label | Values |
| --- | --- | --- |
| `value` | Value | A number from 0 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### subdue

The Subdue section.

| Name | Label | Values |
| --- | --- | --- |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `subdue_mode` | Mode | `"Subdue Motion"`, `"Denoise"`, `"Both"` |
| `subdue_motion` | Subdue Motion | A whole number from 1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `select_high_frequency_vertices` | Select High Frequency Vertices | A number from 0 up |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### schmear

The Schmear section.

| Name | Label | Values |
| --- | --- | --- |
| `smear_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `delay` | Delay | A number from 0.1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `ease_in_out` | Ease In/Out | A number from 1 up |
| `max_stretch` | Max Stretch | A number from 0 up |
| `directionally_aware_smearing` | Directionally Aware Smearing | `true`, `false` |
| `directional_shaping_smoothness` | Directional Shaping Smoothness | 0 to 1 |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### blubber

The Blubber section.

| Name | Label | Values |
| --- | --- | --- |
| `jiggle_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `strength` | Strength | A number from 0 up |
| `settle` | Settle | A number from 0 up |
| `bounces` | Bounces | A number from 0 up |
| `max_stretch` | Max Stretch | A number from 0 up |
| `subdue_motion` | Subdue Motion | A whole number from 0 up |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### whiplash

The Whiplash section.

| Name | Label | Values |
| --- | --- | --- |
| `whiplash_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `delay` | Delay | A number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `shared_chain_attrs_on_roots` | Shared Chain Attrs On Roots | `true`, `false` |
| `always_emulate_hierarchy` | Always Emulate Hierarchy | `true`, `false` |
| `inherit_chain_motion_from` | Inherit Chain Motion From | `"Parent"`, `"Root"` |
| `translate` | Translate | `true`, `false` |
| `rotate` | Rotate | `true`, `false` |
| `rotation_style` | Rotation Style | `"All Motion Drives Rotation"`, `"Only Rotation Drives Rotation"` |
| `aim_axis` | Aim Axis | `"Auto"`, `"X+"`, `"X-"`, `"Y+"`, `"Y-"`, `"Z+"`, `"Z-"` |
| `strength` | Strength | A number from 0 up |
| `settle` | Settle | A number from 0 up |
| `bounces` | Bounces | A number from 0 up |
| `drag` | Drag | A number from 0 up |
| `subdue_driver_motion` | Subdue Driver Motion | A whole number from 0 up |
| `subdue_driven_motion` | Subdue Driven Motion | A whole number from 0 up |
| `default_translate_limit` | Default Translate Limit | A number from 0 up |
| `add_translate_limits_on_create` | Add Translate Limits On Create | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |
| `list > list_chain_children` | List Chain Children | `true`, `false` |
| `list > use_control_names` | Use Control Names | `true`, `false` |
| `list > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |

### flutter

The Flutter section.

| Name | Label | Values |
| --- | --- | --- |
| `flutter` | Flutter | `true`, `false` |
| `flap` | Flap | `true`, `false` |
| `turbulence` | Turbulence | `true`, `false` |
| `ripple` | Ripple | `true`, `false` |
| `squash` | Squash | `true`, `false` |
| `flare` | Flare | `true`, `false` |
| `twist` | Twist | `true`, `false` |
| `text_color` | Text Color | `"White"`, `"Black"` |
| `gui_position` | GUI Position | `"Center"`, `"Left"`, `"Right"`, `"Top"`, `"Bottom"`, `"Front"`, `"Back"` |
| `hide_data` | Hide Data | `true`, `false` |
| `thick_nurbs_curves` | Thick Nurbs Curves | `true`, `false` |
| `naming > name` | Name | Text in quotes |
| `presets > flutter_preset_mode` | AnimPolish Presets / Custom Presets | `"AnimPolish Presets"`, `"Custom Presets"` |
| `presets > preset` | Preset | A name from its menu |
| `presets > apply_to_selected_updates_drawing_styles` | Apply To Selected Updates Drawing Styles | `true`, `false` |
| `constraint > constraint_type` | Constraint Type | `"Parent"`, `"Point"`, `"Orient"` |
| `constraint > maintain_offset` | Maintain Offset | `true`, `false` |

### searchlight

The Searchlight section.

| Name | Label | Values |
| --- | --- | --- |
| `meshes` | Meshes | `"All"`, `"All Deformed"`, `"All Polished"`, `"Selected"` |
| `deformers` | Deformers | A name from its menu, like `"All"`, `"All AP"`, `"Sculpt"` |
| `list_settings > show_referenced_deformers` | Show Referenced Deformers | `true`, `false` |
| `list_settings > show_skin_clusters` | Show Skin Clusters | `true`, `false` |
| `list_settings > show_pre_skin_blend_shapes` | Show Pre-Skin Blend Shapes | `true`, `false` |
| `list_settings > list_sculpts_individually` | List Sculpts Individually | `true`, `false` |
| `list_settings > list_flutter_maps_individually` | List Flutter Maps Individually | `true`, `false` |
| `list_settings > list_whiplash_chain_children` | List Whiplash Chain Children | `true`, `false` |
| `list_settings > use_nice_names` | Use Nice Names | `true`, `false` |
| `list_settings > use_whiplash_control_names` | Use Whiplash Control Names | `true`, `false` |
| `list_settings > show_deformer_type` | Show Deformer Type | `true`, `false` |
| `list_settings > show_keyed_range` | Show Keyed Range | `true`, `false` |
| `list_settings > show_namespaces_on_name_conflict` | Show Namespaces On Name Conflict | `true`, `false` |
| `list_settings > always_show_namespaces` | Always Show Namespaces | `true`, `false` |
| `list_settings > gray_out_muted_deformers` | Gray Out Muted Deformers | `true`, `false` |
| `list_settings > highlight_active_on_current_frame` | Highlight Active On Current Frame | `true`, `false` |
| `list_settings > select_in_list_selects_in_scene` | Select In List Selects In Scene | `true`, `false` |
| `list_settings > select_in_list_selects_in_channel_box` | Select In List Selects In Channel Box | `true`, `false` |
| `list_settings > select_deformer_transforms_when_available` | Select Deformer Transforms When Available | `true`, `false` |
| `list_settings > sort_channel_box_on_re_order` | Sort Channel Box On Re-Order | `true`, `false` |
| `list_settings > re_order_grouped_deformers_together` | Re-Order Grouped Deformers Together | `true`, `false` |
| `list_settings > sort_meshes` | Sort Meshes | `"Alphabetical"`, `"Hierarchy"` |
| `list_settings > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |

### shader_roulette

The Shader Roulette section.

| Name | Label | Values |
| --- | --- | --- |
| `color_mode` | Lambert / Blinn | `"Lambert"`, `"Blinn"` |

### arc_rider

The Arc Rider section.

| Name | Label | Values |
| --- | --- | --- |
| `interval` | Interval | A number from 0.01 up |
| `average_into_one_arc` | Average Into One Arc | `true`, `false` |
| `create_layer` | Create Layer | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `arc_display > color` | Color | `"Yellow"`, `"Cyan"`, `"Magenta"`, `"Orange"`, `"Lime"`, `"Red"`, `"White"` |
| `arc_display > line_width` | Line Width | A whole number from 1 up |
| `arc_display > frame_dots` | Frame Dots | `true`, `false` |
| `arc_display > click_through_arcs` | Click Through Arcs | `true`, `false` |

### bake_n_blend

The Bake-N-Blend section.

| Name | Label | Values |
| --- | --- | --- |
| `remove_non_animpolish_deformers` | Remove Non-AnimPolish Deformers | `true`, `false` |
| `mute_deformers_instead_of_deleting` | Mute Deformers Instead Of Deleting | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |

### cache_flow

The Cache Flow section.

| Name | Label | Values |
| --- | --- | --- |
| `settings > adjust_frame_range_on_import` | Adjust Frame Range On Import | `true`, `false` |
| `settings > export_normals` | Export Normals | `true`, `false` |
| `settings > import_normals` | Import Normals | `true`, `false` |
| `settings > use_subframes` | Use Subframes | `true`, `false` |
| `settings > per_frame` | Per Frame (Use Subframes) | 1 to 9 |
| `settings > shader_mode` | Shader Mode | `"None"`, `"Random Colors (Lambert)"`, `"Random Colors (Blinn)"`, `"Reassign Textures (Lambert)"`, `"Reassign Textures (Blinn)"` |
| `settings > sort_lists` | Sort Lists | `"Alphabetical"`, `"Date Created"`, `"Date Modified"` |
| `settings > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |
| `settings > highlight_attached_caches` | Highlight Attached Caches | `true`, `false` |
| `settings > gray_out_muted_caches` | Gray Out Muted Caches | `true`, `false` |
