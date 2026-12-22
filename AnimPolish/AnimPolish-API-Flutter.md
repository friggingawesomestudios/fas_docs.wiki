<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Naming and Modes](#naming-and-modes)
  - [Creating](#creating)
  - [Editing](#editing)
  - [Presets](#presets)
  - [Finding Flutter Systems](#finding-flutter-systems)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to add wind or rolling surface motion to meshes, such as for flags, leaves, water, or banners, as lightweight, live non-linear deformers. Import the module with `import animPolish2.flutter as flutter`.

# Technical Documentation

## Naming and Modes

A Flutter system goes by its name, `prefix` below, like `flutter1`. Its nodes are named `<prefix>_<part>_Flut`, such as `flutter1_bounds_Flut`.

Modes go by their key in `flutter.ORDER`, in panel order: `'flutter'`, `'flap'`, `'turb'` (Turbulence), `'ripple'`, `'squash'`, `'flare'`, and `'twist'`. `flutter.LABELS` has their UI labels. The code calls them sections, so arguments like `sections` and `sec` take these keys.

Each function below that changes the scene is a single undo.

## Creating

| Function | Description |
| --- | --- |
| `build(meshes=None, prefix='test', sections=None, gui_position='Left', gui_size=None, thick_lines=True, hide_data=True, wind_axis='Y')` | Builds a Flutter system on the meshes, or the selected meshes, with the bounds cube fit to them, and returns the bounds cube. `sections` is a list of mode keys, or all of them if left out. `gui_position` is GUI Position, one of `flutter.GUI_POSITIONS`, `thick_lines` is Thick Nurbs Curves, and `wind_axis` is the bounds axis the wind direction dial turns around. Always pass `prefix`, and check it with `name_problem` first. |
| `set_sections(prefix, sections, top=False)` | Update System. Adds and removes modes to match the list. Removed modes' values and keys are saved on the bounds cube, and restored when they're added again. With `top`, the whole system moves to the top of the deformer stack. |
| `rebuild(prefix)` | Rebuild Flutter. Builds the system again on the same meshes, preserving its values, keys, driven keys, animation layers, placement, constraints, anything parented under the controls, painted maps, deformer stack position, Text Color, and Hide Data. |
| `delete(prefix, keep_proxies=False)` | Deletes the whole system, its deformers, and the proxy attributes on its meshes. With `keep_proxies`, the meshes keep them so a rebuild can link up to them again. |

`build` makes the labels white, so call `set_text_color` after it for black ones. After `set_sections` or `apply_preset`, call `set_text_color(prefix, flutter.text_color(prefix))` and `set_hidden(prefix, flutter.hidden(prefix))` so any added modes match the rest, the same as the UI does.

## Editing

| Function | Description |
| --- | --- |
| `add_geo(prefix, meshes)` | Adds the meshes to every deformer in the system. Returns the ones it added. |
| `remove_geo(prefix, meshes)` | Takes the meshes off every deformer in the system. Returns the ones it removed. Raises a `RuntimeError` if it would leave the system with no meshes. |
| `rename(prefix, new)` | Renames every node in the system, and its envelope and mode attributes. Raises a `RuntimeError` if `name_problem(new)` finds a problem. Returns the new name. |
| `constrain(prefix, targets, kind='Parent', offset=True, weights=None)` | Create Constraint. Constrains the system's top group to `targets`, one node name or a list. `kind` is `'Parent'`, `'Point'`, or `'Orient'`, `offset` is Maintain Offset, and `weights` is a weight for each target. Replaces any constraint it has, and returns the new one. |
| `unconstrain(prefix)` | Delete Constraint. Deletes the system's constraint, leaving it where it is now. Returns the deleted constraint, or `None`. |
| `reset_values(prefix, nodes=None)` | Puts the controls back to their default values, deleting their keys, and their arrows back to no rotation. With no `nodes`, it resets every control in the system. |
| `reset_at_frame(prefix, nodes, attrs=None)` | Reset Selected Values. Sets the controls in `nodes`, or just their `attrs`, back to their defaults on the current frame. Keyed values get a key if Auto Key is on. Returns how many values it reset. |
| `reset_master(prefix, attrs=None)` | Sets the system's envelope, or with `attrs` those master attributes, back to 1 on the current frame. Keyed ones get a key if Auto Key is on. Returns how many it reset. |
| `copy_map(src, meshes=None)` | Copies the weights of the Flutter map `src` onto every other map you paint in its system, on `meshes` or all of the system's meshes. Returns how many maps it changed. |
| `place_maps(prefix)` | Moves the deformer holding each mode map back above the others it drives on every mesh, like after reordering them by hand. Returns how many moves it made. |
| `set_hidden(prefix, hide)` | Hides or shows the system's deformers and math nodes in the channel box. |
| `set_text_color(prefix, color)` | Colors the panel's labels. `color` is `'White'` or `'Black'`, the keys of `flutter.TEXT_COLORS`. |
| `rebuild_gui(prefix)` | Redraws the bounds cube and panel curves. Transforms, attributes, and keys are not changed. |
| `set_gui_position(prefix, pos)` | Moves the panel to another side of the bounds cube. `pos` is one of `flutter.GUI_POSITIONS`. Any move, rotation, or scale you gave the panel is preserved on top. |
| `set_wind_axis(prefix, axis)` | Sets the bounds axis the wind direction dial turns the wind around, `'X'`, `'Y'`, or `'Z'`. |
| `set_thick(prefix, on)` | Turns Thick Nurbs Curves on or off and redraws the controls. |
| `fit_bounds(prefix, nodes)` | Resize Bounds To Selection. Moves and scales the bounds cube to fit around the nodes, or their selected components, keeping its rotation. Returns `False` if there's nothing to fit. |

## Presets

A preset is a dict of the system's modes (`sections`), the values of their controls (`values`), and its master attributes (`system`). Custom presets also save `wind_axis` (when it isn't Y), `text_color`, `gui_position`, `thick`, and `hide_data`. `'Zero'` and `'Default'` are built in, along with the others in `flutter.PRESETS`. Custom presets are .json files in the Flutter Presets Folder from Settings.

| Function | Description |
| --- | --- |
| `preset_names(saved=True)` | Every preset name, Zero and Default first, then the rest A to Z. `saved=False` leaves out the custom ones. |
| `user_presets()` | The names of the custom presets in the Flutter Presets Folder. |
| `preset_folder()` | The Flutter Presets Folder. |
| `built_in(name)` | `True` for Zero, Default, and the other AnimPolish Presets. |
| `load_preset(name, prefix=None)` | The preset's data as a dict. Zero is made from the system's own modes, so it needs `prefix`. |
| `preset_data(prefix)` | The system's modes, current values, and look, as preset data. |
| `apply_preset(prefix, data, top=False, sections=None, scope=None, amount=1.0, look=True)` | Apply To Selected Flutters/Attributes. Sets the system to the preset on the current frame, and keyed values get a key if Auto Key is on. Returns `(values set, keyed values set without a key, values skipped as locked or driven)`. See the arguments below. |
| `apply_look(prefix, data)` | Gives the system the preset's Text Color, GUI Position, Thick Nurbs Curves, and Hide Data. AnimPolish Presets don't save these, so they leave the look alone. |
| `preset_scope(prefix, sel, attrs)` | The scope for `apply_preset` and `blend_targets` from the selected nodes and channel box attributes, or `None` when none of the system's controls or master attributes are selected. |
| `save_preset(prefix, name)` | Save New Preset, or Update Preset with an existing name. Saves the system's `preset_data` and returns the file path. Raises a `RuntimeError` if `preset_problem` finds a problem. |
| `delete_preset(name)` | Delete Preset. Raises a `RuntimeError` on an AnimPolish Preset. |
| `preset_problem(name)` | Why a name can't be used for a custom preset, or `None` if it's fine. |
| `blend_targets(prefix, data, scope=None)` | The values a preset wants on the system, as `{plug: value}`. Modes the system doesn't have, and locked, muted, driven, or enum attributes, are left out. |
| `toward(targets, amount)` | The values `amount` of the way from the current values to `targets`, like the Amount slider. Enum and on/off attributes go straight to the target unless `amount` is 0. |
| `set_blend(values, key=False)` | Sets each plug in a `{plug: value}` dict, kept inside the attribute's limits. With `key`, keyed plugs get a key if Auto Key is on. Returns how many keyed plugs were set without a key. |

**apply_preset arguments.** `sections` is the modes the system ends up with, the preset's own by default, and `top` works like it does in `set_sections`. Values the preset doesn't list go back to their defaults. With a `scope`, only those controls and attributes change, and the modes stay as they are. `amount` is the Amount slider, 1 being all the way, and `look` is Apply To Selected Updates Drawing Styles.

Which Preset Is Selected Flutter Using? reads `flutter.stored(prefix, 'flutterPreset')`. Create Flutter From Preset and Apply To Selected Flutters/Attributes (on the whole system) set it with `flutter.store(prefix, 'flutterPreset', name)`.

## Finding Flutter Systems

| Function | Returns |
| --- | --- |
| `all_prefixes()` | The name of every Flutter system in the scene. |
| `prefix_of(node, prefixes=None)` | The system a node belongs to, going by its name, or `None`. |
| `find_systems(nodes=None, meshes=True)` | The systems the nodes belong to, from any of their nodes, or from a mesh they deform if `meshes` is on. Uses the selection if no nodes are given. |
| `built(prefix)` | The system's modes, in panel order. |
| `system_meshes(prefix)` | The meshes the system deforms, as long names. |
| `section_deformers(prefix, sec=None, tag=None)` | The system's deformers in panel order. Only one mode's if `sec` is given, and only one part's if `tag` is, like `'x'` for Flutter X. |
| `map_info(node, prefixes=None)` | A dict describing a Flutter deformer: its `prefix`, `sec`, `tag`, `label` (like `Flap Vertical`), `master` (`True` when it holds its mode's map), `driven` (`True` when a mode map drives its weights), and `paint_label`, or `None` if it isn't one. Pass `prefixes` from `all_prefixes()` to save time in loops. |
| `paint_nodes(prefix, sec=None)` | The deformers whose maps you paint, in panel order: the ones holding the Flutter, Flap, and Turbulence maps, and the deformers of the other modes. Only one mode's if `sec` is given. |
| `map_node(prefix, sec)` | The deformer holding a mode's map, like `flutter1_flap_horizontal_bend_Flut`. Only the modes in `flutter.MAP_SECS` (`'flutter'`, `'flap'`, and `'turb'`) have one. |
| `map_plug(node, geo)` | A deformer's weights plug for `geo`, like `flutter1_flap_horizontal_bend_Flut.weightList[0].weights`, or `None` if it isn't on `geo`. |
| `picked_sections(nodes=None)` | What the nodes point to, as `{prefix: sections}`. A mode's control or arrow gives that mode, and the panel, bounds cube, or top group give `None`, for the whole system. Uses the selection if no nodes are given. |
| `master_attr(prefix)` | The name of the system's envelope attribute, like `flutter1`, or `tree_Flut` for `tree`. |
| `system_attr(prefix, kind)` | The name of one of the system's master attributes on the bounds cube, like `tree_Flut_speed` for `'speed'`. The kinds are in `flutter.SYSTEM_MASTERS`. |
| `envelope_plug(prefix, sec)` | The control attribute that turns a mode on and off, like `tree_flap_main_Flut.envelope`. |
| `constraint_info(prefix)` | `(targets, kind, weights)` for the system's constraint, or `None`. |
| `hidden(prefix)` | `True` if the system's Hide Data is on. |
| `text_color(prefix)` | The panel's Text Color, `'White'` or `'Black'`. |
| `name_problem(prefix)` | Why a name can't be used for a new system, or `None` if it's fine. |
| `next_prefix(base='flutter')` | The first free name, like `flutter2`. |

## Example

```python
import maya.cmds as cmds
import animPolish2.flutter as flutter

name = flutter.next_prefix()
flutter.build(['flag_GEO'], prefix=name, sections=['flutter', 'flap', 'turb'])
flutter.constrain(name, 'pole_ctrl', kind='Parent', offset=True)

# The Default preset at half strength
flutter.apply_preset(name, flutter.load_preset('Default'), amount=0.5)
```
