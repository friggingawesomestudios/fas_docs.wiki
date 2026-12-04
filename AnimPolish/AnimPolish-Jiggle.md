<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Jiggle Types](#jiggle-types)
  - [Create, Convert, and Re-Eval](#create-convert-and-re-eval)
    - [Re-Evaluate Parameters Conflict](#re-evaluate-parameters-conflict)
  - [Parameters](#parameters)
  - [Motion Parameters](#motion-parameters)
  - [Frame Range](#frame-range)
  - [Naming](#naming)
  - [How It Works](#how-it-works)
  - [Notes](#notes)
<!-- /contents -->

# Overview

Makes a mesh swing past and settle to a stop when its motion changes, like a belly or cheeks after a landing. Steady motion doesn't drag behind, so only starts, stops, and turns jiggle.

## Basic Use

1. Choose **Simple** or **Advanced**.
2. For Simple, select one vertex on each mesh. For Advanced, select the meshes.
3. Set **Strength**, **Settle**, and **Bounces**, then press **Create Simple Jiggle** or **Create Advanced Jiggle**.

## Modes

**Simple Jiggle:** Follows one selected vertex and moves the whole mesh with it.

**Advanced Jiggle:** Springs every vertex on its own, so it follows deformation.

## Extra Tips

- Simple Jiggles don’t need a saved scene, since they don’t write cache files.
- For a drag and then an overshoot, put a Jiggle on top of a Smear.
- To jiggle a Sticky Mod or control instead of a mesh, use Transform Jiggle on the Workflows tab.

# Technical Documentation

**API:** [Jiggle API](AnimPolish-API-Jiggle)

## Jiggle Types

Jiggles work on meshes and Nurbs Curves. A Simple Jiggle follows one vertex, or one CV on a curve, weighted by the map. Use it for parts that move as one piece, such as a belly or a pouch. An Advanced Jiggle caches the mesh to an Alembic file, so the scene needs to be saved first.

Both types use the same attribute name, like `jiggle_1`, from 0 to 1. Only the nice name in the channel box shows the type, like ‘Jiggle 1 (Smpl)’ or ‘Jiggle 1 (Adv)’.

## Create, Convert, and Re-Eval

| Control | Description |
| --- | --- |
| Create Simple Jiggle / Create Advanced Jiggle | Makes the selected meshes jiggle when their motion changes, as a Simple or Advanced Jiggle. A Simple Jiggle needs one vertex selected on each mesh. |
| Convert Simple <--> Advanced | Converts the Jiggles selected in the channel box between Simple and Advanced, and bakes them again. A Simple Jiggle follows the vertex selected on its mesh, or the one it used before. |
| Re-Bake + Re-Eval | Bakes the Jiggles selected in the channel box again from the current animation, with the current parameters, such as after the animation changes. Each keeps its own frame range. |
| Re-Eval | Updates the Jiggles selected in the channel box with the current parameters, without baking the animation again. Jiggles with nothing to change are skipped. |

### Re-Evaluate Parameters Conflict

When the parameters in the UI don't match the ones a selected Jiggle was made with, Re-Bake + Re-Eval and Re-Eval ask which to use. **Re-Eval From Deformer Parameters** keeps each Jiggle's own, and **Re-Eval From UI Parameters** gives them all the parameters in the UI. Strength, Settle, Bounces, Max Stretch, and Subdue Motion are compared.

## Parameters

| Control | Description |
| --- | --- |
| Evaluated Verts | If filled, only these vertices jiggle. All other vertices get flooded to 0 on the map. |
| Flood Verts | If filled, the weights are flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts get flooded. |
| Update Evaluated Verts On Re-Eval | If enabled, Re-Bake + Re-Eval and Re-Eval use the Evaluated Verts and Flood Verts fields instead of the ones saved on the Jiggle. New Evaluated Verts or Flood Verts replace painted weights. |
| Smooth Map | How many times the map gets smoothed after flooding the Flood Verts. 0 leaves a hard edge. |
| Hide Data | Hides the data nodes of new deformers in the channel box and attribute editor. The Common Button, **Toggle Show/Hide Data** (‘eye’ icon), shows them again. |

The menu button next to each Load button has **Load From Selected Deformer**, which loads the vertices saved on the selected Jiggle.

## Motion Parameters

| Control | Description |
| --- | --- |
| Strength | The amount of added deformation. 1 is the default size, and 0 is off. Settle and Bounces only change the timing. |
| Settle | The time it takes for the motion to stop, in frames. 0 is off. |
| Bounces | The number of overshoots in the Settle time. 0 settles in without swinging past. Swings closer than 4 frames apart can flicker. |
| Max Stretch | A hard limit on how far any vertex can jiggle, in scene units, whatever the Strength. 0 is off. |
| Subdue Motion | Smooths the motion over this many frames before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. 0 is off. |

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get cached. Outside the range, the first and last frames are held. See [Common Controls](AnimPolish-Basic-Use#common-controls). |
| Blend Start/End | Keys the Jiggle in and out over this many frames at the start and end of its range. 0 is off. |
| Update Blend Keys | Updates the Blend Start/End keys on the Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Jiggles selected in the channel box to the Frame Range above. Frames outside it get dropped, and only new frames get evaluated from the animation. |

The sub-toolbar's **Load Parameters From Selection** loads the frame range and Blend Start/End saved on the selected Jiggle. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges) for running on a range selected on the time slider.

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Jiggles with this instead of a number, so ‘belly’ makes ‘jiggle_belly’. Letters and numbers only. |
| Rename | Renames the Jiggles selected in the channel box, and all associated nodes, to the Name. |

## How It Works

Each Jiggle adds a blend shape on top of the mesh's deformer stack, named like `belly_GEO_1_Jgl_Bs`, and the Jiggle attribute drives its envelope. The parameters, frame range, Evaluated Verts, and Flood Verts are saved on the blend shape.

- **Simple:** The driver vertex's motion is baked over the Frame Range and saved on the blend shape. Three targets, `jiggleX`, `jiggleY`, and `jiggleZ`, move the whole mesh along its own axes, and the spring is keyed on their weights.
- **Advanced:** A hidden duplicate of the mesh in `anipol_jiggle_Grp` is cached to an Alembic (.abc) file in the Scene Data Path, under `<scene>/jiggle`. The spring is added to a processed copy of that cache, which is why Re-Eval is quick and Re-Bake + Re-Eval isn't.

While a Jiggle bakes, any Smears, Jiggles, and Repels above it in the deformer stack are muted, so they don't end up in its bake.

## Notes

- An Advanced Jiggle only springs vertices with weight on its map. After painting weight onto vertices that had none, use Re-Bake + Re-Eval on it.
- Multiple Jiggles can be stacked on one mesh, such as a slow one on the belly and a quick one on the cheeks. Re-baked together, they're baked from the bottom of the stack up.
- Jiggles jiggle everything under them in the deformer stack. If other deformers are added on top of one later, move the Jiggle back to the top in the [Deformer Overview](AnimPolish-Deformer-Overview), then use Re-Bake + Re-Eval on it.
- On a Jiggle over a [Smear](AnimPolish-Smear), use Re-Bake + Re-Eval on the Jiggle after re-baking the Smear.
- Deleting an Advanced Jiggle leaves its cache files on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
