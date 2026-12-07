<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Interval](#interval)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Controls](#controls)
  - [Frame Range](#frame-range)
  - [Arc Display](#arc-display)
  - [How It Works](#how-it-works)
<!-- /contents -->

# Overview

Draws a curve along the path of a vertex, edge, face, curve CV, or transform, with a CV on each frame. Use it to check arcs and spacing while polishing.

## Basic Use

1. Select some vertices, edges, faces, or curve CVs, or a transform such as a control or Sticky Mod.
2. Set the **Interval** and **Frame Range**, and press **Create Arc Rider**.

## Interval

**1:** A CV on every frame.

**2:** A CV every other frame, such as for animation on twos.

**0.5:** Adds subframe CVs halfway between frames, such as for fast motion.

## Extra Tips

- **Average Into One Arc** draws one arc for a whole selection, such as faces on a cheek, to track the area’s overall path.
- If they get in the way of selecting controls, turn on **Click Through Arcs** in Arc Display.
- Track a vertex instead of a control to see the arc after all deformation, polish included.

# Technical Documentation

**API:** [Arc Rider API](AnimPolish-API-Whiplash#arc-rider)

## Controls

| Control | Description |
| --- | --- |
| Create Arc Rider | Draws a curve along the path of each selected vertex, edge, face, curve CV, or transform, with a CV every Interval frames. Edges and faces follow their center. It asks first if one press would make more than 40 arcs. |
| Re-Eval | Updates the selected Arc Riders to match the current animation, using the current Interval. With none selected, it updates all of them. Arc Riders don't update on their own, so use it after the animation or polish changes. |
| Interval | How many frames apart the CVs are. 2 places one every other frame, and 0.5 adds subframes halfway between frames. |
| Average Into One Arc | Draws one arc along the average position of everything selected, instead of one for each. |
| Create Layer | Puts new Arc Riders in the `arcTrackers_Lay` display layer, and creates the layer if it doesn't exist. |
| Select All Arcs | Selects every Arc Rider in the scene. |
| Show/Hide Arcs | Shows or hides every Arc Rider in the scene. |
| Select Associated Component | Selects the vertices, edges, faces, curve CVs, or transforms the selected Arc Riders were made from. |

**Load Parameters From Selection** on the Arc Rider toolbar loads the Interval and Average Into One Arc from the selected Arc Rider. To delete Arc Riders, select them and press the Common Button, **Delete AnimPolish Systems** (‘trashcan’ icon). The display layer is deleted once it's empty. Selecting an Arc Rider group counts as selecting every Arc Rider in it, for Re-Eval, Update Cache From Frame Range, Select Associated Component, and deleting.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get tracked. See [Common Controls](AnimPolish-Basic-Use#common-controls). |
| Update Cache From Frame Range | Changes the selected Arc Riders, or all of them if none are selected, to the Frame Range. Each keeps its own Interval, and only new frames get evaluated. |

Re-Eval always uses each Arc Rider's saved frame range, and the sub-toolbar's eyedropper loads it. With a range shift-selected on the time slider, creating, Re-Eval, Update Cache From Frame Range, and **Set** ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Arc Display

| Control | Description |
| --- | --- |
| Color | The color of new Arc Riders: ‘Yellow’, ‘Cyan’, ‘Magenta’, ‘Orange’, ‘Lime’, ‘Red’, or ‘White’. |
| Line Width | How thick Arc Riders are drawn. Also changes existing ones. |
| Frame Dots | Shows a dot at each CV, so the spacing between frames is easy to read. Also changes existing ones. The dots are the curve's CVs, so they only show while CVs are on in the viewport's Show menu. |
| Click Through Arcs | Makes Arc Riders unselectable in the viewport, so clicks go through to the controls behind them. Maya draws them black while this is on. Also changes existing ones. |

Load Parameters From Selection on this sub-toolbar loads Line Width, Frame Dots, Click Through Arcs, and the closest Color in the menu from the selected Arc Rider.

## How It Works

Each Arc Rider is a linear Nurbs Curve in world space, named after what it follows, like `body_GEO_vtx120_Arc` or `hand_CTL_Arc`, in `anipol_arcTracker_Grp`. When one press makes several, they go in a group like `body_GEO_arcs_1_Grp`. With Average Into One Arc, the name ends in `_avg_Arc`.

The curve's knots are the frame numbers, so the point at parameter 12 is where it was on frame 12. Its transform is locked, and the `arcSources`, `arcPoints`, and `arcPicked` attributes store what it follows, for Re-Eval and Select Associated Component.

Arc Riders aren't connected to the rig, so they don't slow down playback. In scenes with nCloth, nHair, or Maya jiggle deformers, every frame is played in order from the sim's start frame, so the sim plays out correctly.
