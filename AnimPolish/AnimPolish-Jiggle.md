<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Modes](#modes)
- [Create, Convert, and Re-Eval](#create-convert-and-re-eval)
  - [Re-Evaluate Parameters Conflict](#re-evaluate-parameters-conflict)
- [Parameters](#parameters)
- [Strength, Settle, Bounces, and Max Stretch](#strength-settle-bounces-and-max-stretch)
- [Frame Range](#frame-range)
- [Naming](#naming)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Makes a mesh swing past and settle to a stop when its motion changes, like a belly or cheeks after a landing. Each Jiggle adds a keyable attribute to the mesh, from 0 to 1, with a paintable map. Steady motion doesn't drag behind, so only starts, stops, and turns jiggle.

## Basic Use

1. Choose **Simple** or **Advanced** at the top of the section.
2. For Simple, select one vertex on each mesh, or one CV on each Nurbs Curve. For Advanced, select the meshes or Nurbs Curves.
3. Set Strength, Settle, Bounces, and the Frame Range, then press **Create Simple Jiggle** or **Create Advanced Jiggle**. The button's label follows the choice.

To only jiggle part of a mesh, load those vertices into **Evaluated Verts** first, or paint the Jiggle's map afterwards.

## Modes

**Simple Jiggle** follows one vertex and moves the whole mesh with it, weighted by the map. That vertex's motion is baked over the Frame Range. Use it for parts that move as one piece, such as a belly or a pouch. It doesn't write cache files, so it doesn't need a saved scene.

**Advanced Jiggle** springs every vertex on its own from a baked cache, so it follows deformation, such as an arm swinging or a cheek squashing. Each vertex with weight on the map gets its own spring. The scene needs to be saved first.

Both types use the same attribute name, `jiggle_1`. Only the nice name in the channel box shows the type, like ‘Jiggle 1 (Smpl)’ or ‘Jiggle 1 (Adv)’.

## Create, Convert, and Re-Eval

A Jiggle is baked, so it doesn't update with the animation on its own.

| Control | Description |
| --- | --- |
| Create Simple Jiggle / Create Advanced Jiggle | Makes the selected meshes jiggle when their motion changes, as a Simple or Advanced Jiggle. A Simple Jiggle needs one vertex selected on each mesh. |
| Convert Simple <--> Advanced | Converts the Jiggles selected in the channel box between Simple and Advanced, and bakes them again. The parameters, map, keys, and spot in the deformer stack are preserved. A Simple Jiggle follows the vertex selected on its mesh, or the one it used before. |
| Re-Bake + Re-Eval | Bakes the Jiggles selected in the channel box again from the current animation, with the current parameters, such as after the animation changes. Each keeps its own frame range, and its keys are preserved. |
| Re-Eval | Updates the Jiggles selected in the channel box with the current parameters, without baking the animation again. Use it for changes to Strength, Settle, Bounces, Max Stretch, and Subdue Motion. Jiggles with nothing to change are skipped. |

With nothing selected in the channel box, these run on the selected mesh's only Jiggle. With multiple Jiggles on the mesh, select the ones to update in the channel box.

### Re-Evaluate Parameters Conflict

When the parameters in the UI don't match the ones a selected Jiggle was made with, Re-Bake + Re-Eval and Re-Eval ask which to use. **Re-Eval From Deformer Parameters** keeps each Jiggle's own parameters, and loads the first one's into the UI. **Re-Eval From UI Parameters** gives them all the parameters in the UI. Strength, Settle, Bounces, Max Stretch, and Subdue Motion are compared. Blend Start/End has its own button.

## Parameters

For both types of Jiggle.

| Control | Description |
| --- | --- |
| Evaluated Verts | Optional. If filled, only these vertices jiggle. All other vertices get flooded to 0 on the map. |
| Flood Verts | Optional. If filled, the map is flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Smooth Map | How many times the map gets smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on each Jiggle. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. |
| Hide Data | Hides the data nodes of new Jiggles in the channel box and attribute editor. The Common Button **Toggle Show/Hide Data** shows them again. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, and selected edges and faces load their vertices. The menu button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the selected Jiggle, and **Clear**.

## Strength, Settle, Bounces, and Max Stretch

These apply to both types. The fields set new Jiggles, and **Re-Eval** applies them to existing ones.

| Control | Description |
| --- | --- |
| Strength | The amount of added deformation. 1 is the default size, 2 is twice as big, and 0 is off. Settle and Bounces only change the timing. |
| Settle | How many frames the jiggle takes to settle to a stop after the motion changes. It only changes the timing, not the size. 0 is off. |
| Bounces | The number of overshoots in the Settle time. 0 settles in without swinging past. |
| Max Stretch | A hard limit on how far any vertex can jiggle away from the animation, in scene units, whatever the Strength. 0 is off. |
| Subdue Motion | Blurs the motion over this many frames before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. The animation itself doesn't change. 0 is off. |

Keep Settle divided by Bounces at 4 frames or more. Swings closer together than that can flicker.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Jiggle in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. |
| Update Blend Keys | Updates the Blend Start/End keys on the Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Jiggles selected in the channel box to the Frame Range above. Frames outside it get dropped, and only new frames get evaluated from the animation. |

The Frame Range sub-toolbar's **Load Parameters From Selection** eyedropper loads the frame range and Blend Start/End saved on the selected Jiggle. With Script Jobs on, this also happens when the selection changes. Re-Bake + Re-Eval always uses each Jiggle's saved frame range. With a range shift-selected on the time slider, creating, Re-Bake + Re-Eval, Update Cache From Frame Range, and **Set** ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Jiggles with this instead of a number, so ‘belly’ makes ‘jiggle_belly’. Letters and numbers only. **Rename** renames the Jiggles selected in the channel box, and all associated nodes, to the Name. **Clear** clears the field. |

## How It Works

Each Jiggle adds a blendShape on top of the mesh's deformer stack, named like `belly_GEO_1_Jgl_Bs`, and the Jiggle attribute drives its envelope. The parameters, frame range, Evaluated Verts, and Flood Verts are saved on the blendShape.

A Simple Jiggle steps through the Frame Range once and saves the driver vertex's world position on each frame to the blendShape. The blendShape has three targets, `jiggleX`, `jiggleY`, and `jiggleZ`, that move the whole mesh 1 cm along its own X, Y, and Z, and the spring is keyed on their weights.

An Advanced Jiggle creates a hidden duplicate of the mesh in `anipol_jiggle_Grp` and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/jiggle`. The spring is added to a processed copy of the cache, which is why Re-Eval is quick and Re-Bake + Re-Eval isn't. A clamp node holds the first and last frames outside the range. Since the cache is Alembic, Cached Playback still works with Jiggles in the scene.

While a Jiggle bakes, any Smears, Jiggles, and Repels above it in the deformer stack are muted, so they don't end up in its bake.

## Extra Tips

- Convert, Re-Bake + Re-Eval, Re-Eval, Update Blend Keys, Update Cache From Frame Range, Rename, and Load From Selected Deformer run on the Jiggle attributes selected in the channel box, or on a selected mesh's only Jiggle when nothing is selected in the channel box.
- **Load Parameters From Selection** on the Jiggle toolbar loads the type, Strength, Settle, Bounces, Max Stretch, Subdue Motion, Evaluated Verts, Flood Verts, and Smooth Map from the selected Jiggle. The Frame Range and Naming sub-toolbars have their own.
- An Advanced Jiggle only jiggles the vertices that had weight on the map when it was last baked. After painting weight onto vertices that had none, use Re-Bake + Re-Eval on it.
- For a drag and then an overshoot, put a Jiggle on top of a [Smear](AnimPolish-Smear). After using Re-Bake + Re-Eval on the Smear, use it on the Jiggle too.
- Multiple Jiggles can be stacked on one mesh, such as a slow one on the belly and a quick one on the cheeks. Re-baked together, they're baked from the bottom of the stack up.
- Jiggles go on top of the deformer stack, so they jiggle everything under them. If other deformers are added on top of one later, move the Jiggle back to the top in the [Deformer Overview](AnimPolish-Deformer-Overview), then use Re-Bake + Re-Eval on it.
- To delete a Jiggle, select its attribute in the channel box and press the Common Button **Delete AnimPolish Systems**. An Advanced Jiggle's cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
