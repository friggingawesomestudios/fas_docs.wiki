
```python
import animPolish2.sceneOverview as sceneOverview
```

The Deformer Overview works on items. Each item is a dict for one deformer on one mesh:

| Key | Value |
| --- | --- |
| `geo` | The mesh, as a long name. |
| `attr` | The AnimPolish attribute on the mesh, or `None` for Sticky Mods and Non-AP deformers. |
| `kind` | What it's shown as: `'Sculpt'`, `'P2P Sculpt'`, `'P2P Level'`, `'Iron'`, `'Baked Iron'`, `'Grow/Shrink'`, `'Subdue'`, `'Smear'`, `'Advanced Smear'`, `'Wrap'`, `'Sticky Mod'`, or `'Non-AP'`. |
| `name` | The attribute, handle, or deformer name. |
| `nodes` | The deformer nodes it drives, which are what gets muted. |
| `dups` | The helper meshes it made. |
| `handle` | The Sticky Mod handle, or `None`. |
| `keys` | The `(first, last)` key on it, or `None`. |
| `baked` | `True` if Bake-n-Blend muted it. |
| `node_type`, `referenced`, `front_blend` | Non-AP deformers only. |

## Listing

| Function | Returns |
| --- | --- |
| `mesh_items(geo)` | Everything on one mesh, in deformer order. |
| `scene_items(geos=None, keep_empty=False, sort='Alphabetical')` | `(geo, items)` for every polished mesh, or for `geos`. `keep_empty` keeps meshes with nothing on them. `sort` is `'Alphabetical'` or `'Hierarchy'`. |
| `all_meshes()` | Every mesh in the scene, skipping Bake-n-Blend's own duplicates. |
| `kind(a)` | The kind for an AnimPolish attribute name, or `None`. |
| `is_muted(item)` | `True` if every node of the item is muted. |
| `is_active(item)` | `True` if the item is keyed and above 0 on the current frame. |

## Acting On Items

Each of these is a single undo.

| Function | Description |
| --- | --- |
| `toggle_mute(items)` | Mutes the items, or unmutes them if they're all muted already. Items Bake-n-Blend muted are left alone. |
| `delete(items)` | Deletes the items with their nodes. |
| `move(items, how)` | Moves the items' deformers in their mesh's stack. `how` is `'up'`, `'down'`, or `'top'`. |
| `select(items, geos=(), transforms=True, channel_box=True)` | Selects the items, and picks their attributes in the channel box. `transforms` selects handles when there are any. |
| `select_nodes(items)` | Selects the deformer nodes. |
| `sort_cb(geos)` | Sorts the AnimPolish attributes in the channel box into deformer order on the meshes. Needs undo on. |
| `data_pairs(items)` | The `(mesh, attr)` pairs for `hideData.run`. |

```python
import animPolish2.sceneOverview as sceneOverview

# Mute every Smear in the scene
items = [i for geo, items in sceneOverview.scene_items() for i in items if i['kind'] in ('Smear', 'Advanced Smear')]
sceneOverview.toggle_mute(items)
```
