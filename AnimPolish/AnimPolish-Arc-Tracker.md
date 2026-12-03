<!-- contents -->
**Contents**

- [Basic Use](#basic-use)
- [Controls](#controls)
- [Frame Range](#frame-range)
- [Arc Display](#arc-display)
- [How It Works](#how-it-works)
- [Extra Tips](#extra-tips)
<!-- /contents -->

Draws a curve along the path of a vertex, edge, face, curve CV, or transform, with a CV every Interval frames. Use it to check arcs and spacing while polishing. Arc Tracker is in the Workflows tab.

## Basic Use

1. Select some vertices, edges, faces, or curve CVs, or a transform such as a control or Sticky Mod.
2. Set the Interval and Frame Range, then press **Create Arc Tracker**.
3. After changing the animation or adding polish, press **Re-Eval**.

The selection stays after Create Arc Tracker, so pressing it again, such as with another Interval or Color, adds more arcs to the same components.

## Controls

| Control | Description |
| --- | --- |
| Create Arc Tracker | Draws a curve along the path of each selected vertex, edge, face, curve CV, or transform, with a CV every Interval frames. Edges and faces follow their center. It asks first if one press would make more than 40 arcs. |
| Re-Eval | Updates the selected Arc Trackers to match the current animation, using the current Interval. With none selected, it updates all of them. Each one keeps its name, color, and Arc Display look. |
| Interval | How many frames apart the CVs are. 1 places one on every frame, 2 places one every other frame, such as for animation on twos, and 0.5 adds subframes halfway between frames, such as for fast motion. |
| Average Into One Arc | Draws one arc along the average position of everything selected, instead of one for each. |
| Create Layer | Puts new Arc Trackers in the `arcTrackers_Lay` display layer, and creates the layer if it doesn't exist. |
| Select All Arcs | Selects every Arc Tracker in the scene. |
| Show/Hide Arcs | Shows or hides every Arc Tracker in the scene. |
| Select Associated Component | Selects the vertices, edges, faces, curve CVs, or transforms the selected Arc Trackers were made from. |

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get tracked. See [Common Controls](AnimPolish-Basic-Use#common-controls). |
| Update Cache From Frame Range | Changes the selected Arc Trackers, or all of them if none are selected, to the Frame Range above. Each keeps its own Interval. Frames outside it get dropped, and only new frames get evaluated from the animation. |

The Frame Range sub-toolbar's **Load Parameters From Selection** eyedropper loads the frame range saved on the selected Arc Tracker. With Script Jobs on, this also happens when the selection changes. Re-Eval always uses each Arc Tracker's saved frame range. With a range shift-selected on the time slider, creating, Re-Eval, Update Cache From Frame Range, and **Set** ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Arc Display

| Control | Description |
| --- | --- |
| Color | The color of new Arc Trackers: Yellow, Cyan, Magenta, Orange, Lime, Red, or White. |
| Line Width | How thick Arc Trackers are drawn. Also changes every existing one. |
| Frame Dots | Shows a dot at each CV, so the spacing between frames is easy to read. Also changes every existing one. |
| Click Through Arcs | Makes Arc Trackers unselectable in the viewport, so clicks go through to the controls behind them. Maya draws them black while this is on. Also changes every existing one. |

## How It Works

Each Arc Tracker is a linear Nurbs Curve in world space, named after what it follows, like `body_GEO_vtx120_Arc` or `hand_CTL_Arc`, in `anipol_arcTracker_Grp`. When one press makes several, they go in a group named like `body_GEO_arcs_1_Grp`. With Average Into One Arc, the name ends in `_avg_Arc`.

The curve's knots are the frame numbers, so the point at parameter 12 is where it was on frame 12. Its transform is locked, and it saves what it follows in the `arcSources`, `arcPoints`, and `arcPicked` attributes, which Re-Eval and Select Associated Component read.

Arc Trackers aren't connected to the rig, so they don't slow down playback. They don't update on their own, so press Re-Eval after changes. In scenes with nCloth, nHair, or Maya jiggle deformers, every frame is played in order from the sim's start frame, so the sim plays out correctly.

## Extra Tips

- To delete Arc Trackers, select them and press the Common Button **Delete AnimPolish Systems**. The display layer is deleted once it's empty.
- If they get in the way of selecting controls, turn on Click Through Arcs in Arc Display.
- Use a smaller Interval, such as 0.5, to see the path between frames on fast motion.
- **Load Parameters From Selection** on the Arc Tracker toolbar loads the Interval and Average Into One Arc from the selected Arc Tracker. The Frame Range and Arc Display sub-toolbars have their own, and Arc Display's loads Line Width, Frame Dots, Click Through Arcs, and the closest Color in the menu.
