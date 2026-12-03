<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Modes](#modes)
- [Re-Bake + Re-Eval](#re-bake--re-eval)
- [Parameters](#parameters)
- [Advanced Parameters](#advanced-parameters)
- [Frame Range](#frame-range)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Makes a mesh drag behind itself on fast motion, like a smear frame in 2D animation. Each Smear adds a keyable attribute to the mesh, from 0 to 1, with a paintable map, and a Delay attribute for how many frames back it drags.

## Basic Use

1. Choose **Simple** or **Advanced** at the top of the section.
2. Select a mesh or Nurbs Curve and press **Create Simple Smear** or **Create Advanced Smear**. The button's label follows the choice.
3. On a Simple Smear, key its smear attribute on and off where you want it.

To only smear part of the mesh, load those vertices into **Evaluated Verts** first. The mesh is cached over the Frame Range, and the cache is played back Delay frames late and blended onto the mesh. The scene has to be saved first.

## Modes

**Simple Smear** is fully manual. It gets a ‘Smear 1 (Smpl)’ attribute and a ‘Smear 1 Delay’ attribute. Key ‘Smear 1 (Smpl)’ on where you want the Smear, and key the Delay to change how far back it drags.

**Advanced Smear** turns itself on based on speed, so fast motion smears a lot and slow motion barely at all. It gets a ‘Smear 1 (Adv)’ attribute that can still be keyed or lowered to dial it back. The speed ease is keyed on the Smear's blendShape, from the speed of the mesh on each frame, so the attribute stays free to key.

Both types use the same attribute names, ‘smear_1’ and ‘smear_1_delay’. Only the nice name in the channel box shows the type.

| Control | Description |
| --- | --- |
| Convert Simple <--> Advanced | Converts the Smears selected in the channel box between Simple and Advanced. The caches are reused, and the attribute names are preserved, so keys and scripts that read them still work. Smears converted to Advanced get the current Advanced parameters and Blend Start/End. |

## Re-Bake + Re-Eval

A Smear is a cache, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Bake + Re-Eval | Bakes the Smears selected in the channel box again from the current animation, such as after the animation or painted weights change. Each keeps its own frame range, and its Evaluated Verts unless Update Evaluated Verts On Re-Eval is on. Keys are preserved. In Advanced mode, Advanced Smears also get the current Advanced parameters. In Simple mode, they keep their own. |
| Re-Eval | Advanced mode only. Updates the Advanced Smears selected in the channel box with the current Advanced parameters, without baking the animation again. It's quick, since the caches are reused. Simple Smears have no parameters to Re-Eval, so they're skipped, unless Update Evaluated Verts On Re-Eval gives them new vertices. |

In Advanced mode, when the Advanced parameters don't match the ones a selected Advanced Smear was made with, both buttons ask which to use in the **Re-Evaluate Parameters Conflict** dialog. **Re-Eval From Deformer Parameters** keeps each Smear's own parameters and fills the UI with them, and **Re-Eval From UI Parameters** uses the UI's.

Convert, both buttons, Update Blend Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer also run with just a mesh selected, when it has only one Smear. With multiple Smears on it, select which ones in the channel box.

## Parameters

For both types of Smear.

| Control | Description |
| --- | --- |
| Evaluated Verts | Optional. If filled, only these vertices get smeared, and all other vertices are flooded to 0 on the map. It also speeds up Advanced Smears. |
| Flood Verts | Optional. If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Delay | How many frames back the mesh smears towards. Sets the Delay attribute of new Smears. |
| Smooth Map | How many times the map is smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on each Smear. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. |
| Hide Data | Hides the data nodes of new Smears, such as the blendShape and delay nodes, in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, selected edges and faces load their vertices, and a selected mesh or curve loads all of its vertices or CVs. The arrow button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the Smear selected in the channel box, and **Clear**.

## Advanced Parameters

These only show when **Advanced** is chosen, and only apply to Advanced Smears. The fields apply to new Advanced Smears, and **Re-Eval** applies them to existing ones.

| Control | Description |
| --- | --- |
| Ease In/Out | How many frames an Advanced Smear takes to ramp up and settle back. 1 is as fast as a Simple Smear. |
| Max Stretch | The maximum distance any vertex can smear, in scene units, so very fast motion doesn't tear the mesh apart. 0 is off. |
| Directionally Aware Smearing | If enabled, only the trailing side of the mesh smears, and the leading side stays in place. If disabled, the whole mesh smears. Not available on Nurbs Curves. |
| Directional Shaping Smoothness | How gradually Directionally Aware Smearing fades from the trailing side to the leading side, from 0 to 1. 1 fades across the whole mesh, and 0 is a hard cut. Grayed out while Directionally Aware Smearing is off. |

Max Stretch and Directionally Aware Smearing read each Smear's Delay attribute, so after changing the Delay, press Re-Bake + Re-Eval. Max Stretch is exact with a whole-number Delay. With a Delay like ‘1.5’, vertices can pass the limit slightly on frames where the speed changes.

The eyedropper on the Smear toolbar, **Load Parameters From Selection**, fills the type, Delay, Evaluated Verts, Flood Verts, and Smooth Map from the Smear selected in the channel box, plus the Advanced parameters from an Advanced Smear.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Smear in and out over this many frames at the start and end of its range. 0 is off. **Update Blend Keys** updates the Blend Start/End keys on the Smears selected in the channel box. |
| Update Cache From Frame Range | Changes the Smears selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End of the Smear selected in the channel box. With Script Jobs on, this also happens when the selection changes.

Re-Bake + Re-Eval and Re-Eval use each Smear's saved frame range. With a range shift-selected on the timeline, creating, Re-Bake + Re-Eval, and Update Cache From Frame Range ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Smears with this instead of a number, so ‘tail’ makes ‘smear_tail’. Letters and numbers only. **Rename** renames the Smears selected in the channel box, and all associated nodes, to the Name, and **Clear** empties the field. |

The Naming sub-toolbar's eyedropper loads the Name of the Smear selected in the channel box.

## How It Works

Each Smear creates a hidden duplicate of the mesh, named like ‘body_GEO_1_Smr’, and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see [Settings](AnimPolish-Settings-and-Menus)), under `<scene>/smear`. The cache's time is driven by the current time minus the Delay, clamped to the range, and the duplicate is blended onto the mesh with a blendShape, named like ‘body_GEO_1_Smr_Bs’, that the Smear attribute drives. Since the cache is Alembic, Cached Playback still works with Smears in the scene.

An Advanced Smear reads how far the mesh moves each frame from the cache, scores each frame against the fastest one, and keys its blendShape's weight from that. Ease In/Out, Max Stretch, and Directionally Aware Smearing are applied to a processed copy of the cache, which is why Re-Eval is fast and Re-Bake + Re-Eval isn't.

The Evaluated Verts and Flood Verts are saved on the blendShape as `smearDeformVerts` and `smearFloodVerts`, for Re-Bake + Re-Eval and Load From Selected Deformer.

Processed copies that the scene doesn't use are removed when it's saved, since they can be rebuilt from the original cache. If another version of the scene was using one, **Relink Moved Caches** in the General menu rebuilds it. The original caches are never removed once a scene has been saved with them.

## Extra Tips

- After the animation changes, select the Smear's attribute in the channel box and press Re-Bake + Re-Eval.
- Smears go on top of the deformer stack, so they drag everything under them. If other deformers are added on top of one later, move the Smear back to the top in the [Deformer Overview](AnimPolish-Deformer-Overview), then press Re-Bake + Re-Eval.
- To delete a Smear, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. Its cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
