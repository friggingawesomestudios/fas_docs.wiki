```python
import animPolish2.flutter as flutter
```

A Flutter system goes by its name, `prefix` below, IE: `flutter1`. Its nodes are named `<prefix>_<part>_Flut`, such as `flutter1_bounds_Flut`. Sections go by their key in `flutter.ORDER`, in panel order: `'flutter'`, `'flap'`, `'turb'` (Turbulence), `'ripple'`, `'squash'`, `'flare'`, and `'twist'`. `flutter.LABELS` has their panel labels.

Each function below that changes the scene is a single undo.

## Creating

| Function | Description |
| --- | --- |
| `build(meshes=None, prefix='test', sections=None)` | Builds a Flutter system on the meshes, or the selected meshes, with the bounds cube fit to them. `sections` is a list of section keys, or all of them if left out. Returns the bounds cube. Always pass `prefix`, and check it with `name_problem` first. |
| `set_sections(prefix, sections)` | Adds and removes sections to match the list. Removed sections' values and keys are saved on the bounds cube, and restored when they're added again. Update System calls this. |
| `rebuild(prefix)` | Builds the system again on the same meshes, preserving its values, keys, placement, constraint, painted maps, spot in each mesh's deformer stack, Text Color, and Hide Data. Rebuild Flutter calls this. |
| `delete(prefix)` | Deletes the whole system, its deformers, and the envelope and section proxies on its meshes. |

`build` leaves the data shown and the labels white. Call `set_hidden` and `set_text_color` after it, the same as Create Flutter System does.

## Editing

| Function | Description |
| --- | --- |
| `add_geo(prefix, meshes)` | Adds the meshes to every deformer in the system. Returns the ones it added. |
| `remove_geo(prefix, meshes)` | Takes the meshes off every deformer in the system. Returns the ones it removed. Raises a `RuntimeError` if it would leave the system with no meshes. |
| `rename(prefix, new)` | Renames every node in the system, and its envelope and section attributes. Raises a `RuntimeError` if `name_problem(new)` finds a problem. Returns the new name. |
| `constrain(prefix, target, kind='Parent', offset=True)` | Constrains the system's top group to `target`. `kind` is `'Parent'`, `'Point'`, or `'Orient'`, and `offset` is Maintain Offset. Replaces any constraint it has. Returns the constraint. |
| `unconstrain(prefix)` | Deletes the system's constraint, leaving it where it is now. Returns the deleted constraint, or `None`. |
| `reset_values(prefix, nodes=None)` | Puts the controls back to their default values, deleting their keys, and their arrows back to no rotation. With no `nodes`, it resets every control in the system. |
| `reset_at_frame(prefix, nodes, attrs=None)` | Reset Selected Values. Sets the controls in `nodes` back to their defaults on the current frame. Keyed values get a key if Auto Key is on. With `attrs`, only those are reset. Returns how many values it reset. |
| `copy_map(src, meshes=None)` | Copies the weights of the Flutter map `src` onto every other map you paint in its system (the other section maps, and the deformers of sections without one), on `meshes`, or all of the system's meshes. Returns how many maps it changed. |
| `place_maps(prefix)` | Moves the deformer holding each section map back above the others it drives on every mesh, IE: after reordering them by hand. Returns how many moves it made. |
| `set_hidden(prefix, hide)` | Hides or shows the system's deformers and math nodes in the channel box. |
| `set_text_color(prefix, color)` | Colors the panel's labels. `color` is `'White'` or `'Black'`, the keys of `flutter.TEXT_COLORS`. |
| `rebuild_gui(prefix)` | Redraws the bounds cube and panel curves. Transforms, attributes, and keys are not changed. |

## Finding Flutter Systems

| Function | Returns |
| --- | --- |
| `all_prefixes()` | The name of every Flutter system in the scene. |
| `find_systems(nodes=None, meshes=True)` | The systems the nodes belong to, from any of their nodes, or from a mesh they deform if `meshes` is on. Uses the selection if no nodes are given. |
| `built(prefix)` | The system's sections, in panel order. |
| `system_meshes(prefix)` | The meshes the system deforms, as long names. |
| `section_deformers(prefix, sec=None, tag=None)` | The system's deformers in panel order. Only one section's if `sec` is given, and only one part's if `tag` is, IE: `'x'` for Flutter X. |
| `map_info(node, prefixes=None)` | A dict describing a Flutter deformer, with its `prefix`, `sec`, `tag`, `label` (like `Flap Vertical`), `master` (`True` when it holds its section's map), `driven` (`True` when a section map drives its weights), and `paint_label` (its name in the paint menu, like `Flap`), or `None` if it isn't one. `prefixes` is `all_prefixes()`, passed in to save time in loops. |
| `paint_nodes(prefix, sec=None)` | The deformers whose maps you paint, in panel order: the ones holding the Flutter, Flap, and Turbulence section maps, and the deformers of the other sections. Only one section's if `sec` is given. |
| `map_node(prefix, sec)` | The deformer holding a section's map, IE: `flutter1_flap_horizontal_bend_Flut`. Only the sections in `flutter.MAP_SECS` (`'flutter'`, `'flap'`, and `'turb'`) have one. |
| `map_plug(node, geo)` | A deformer's weights plug for `geo`, IE: `flutter1_flap_horizontal_bend_Flut.weightList[0].weights`, or `None` if it isn't on `geo`. |
| `picked_sections(nodes=None)` | What the nodes point to, as `{prefix: sections}`. A section's control or arrow gives that section, and the panel, bounds cube, or top group give `None`, for the whole system. Uses the selection if no nodes are given. |
| `master_attr(prefix)` | The name of the system's envelope attribute, IE: `flutter1`, or `tree_Flut` for `tree`. |
| `section_attr(prefix, sec, kind)` | The name of a section's envelope or scale attribute on the bounds cube, IE: `tree_Flut_flap` or `tree_Flut_flap_scale`. `kind` is `'envelope'` or `'scale'`. |
| `constraint_info(prefix)` | `(target, kind)` for the system's constraint, or `None`. |
| `name_problem(prefix)` | Why a name can't be used for a new system, or `None` if it's fine. |
| `next_prefix(base='flutter')` | The first free name, IE: `flutter2`. |

```python
import maya.cmds as cmds
import animPolish2.flutter as flutter

name = flutter.next_prefix()
flutter.build(['flag_GEO'], prefix=name, sections=['flutter', 'flap', 'turb'])
flutter.set_hidden(name, True)
flutter.constrain(name, 'pole_ctrl', kind='Parent', offset=True)
```
