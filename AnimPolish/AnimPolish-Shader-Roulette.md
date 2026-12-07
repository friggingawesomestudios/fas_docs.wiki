<!-- contents -->
# Contents

- [Overview](#overview)
  - [Basic Use](#basic-use)
  - [Modes](#modes)
  - [Extra Tips](#extra-tips)
- [Technical Documentation](#technical-documentation)
  - [Controls](#controls)
  - [Materials](#materials)
<!-- /contents -->

# Overview

Assigns bright materials to meshes, so you can easily spot clipping.

## Basic Use

1. Select some meshes.
2. Choose **Lambert** or **Blinn**.
3. Click a color, or **Random Colors**.

## Modes

**Lambert:** Flat, matte color.

**Blinn:** Shiny color with highlights.

## Extra Tips

- **Random Colors** gives each selected mesh a random color, so neighboring meshes are easy to tell apart.
- Blinn’s highlights make small dents and lumps easier to spot.
- The **/** button assigns Maya’s default material, not the meshes’ original ones.

# Technical Documentation

**API:** [Shader Roulette API](AnimPolish-API-Utilities#shader-roulette)

## Controls

| Control | Description |
| --- | --- |
| / (default gray) | Assigns Maya's default material (`lambert1`, through `initialShadingGroup`) to the selected meshes. |
| Color buttons | Assign that color's material to the selected meshes, as a Lambert or Blinn, whichever is chosen. |
| Lambert / Blinn | The shader type the color buttons assign. |
| Random Colors | Assigns random color materials to the selected meshes, leaving out Gray, Black, and White. |

## Materials

- The materials are named like `anipol_red_blinn_Mat` and reused, so assigning the same color twice doesn't add more materials to the scene.
- The colors are converted to the scene's rendering space, so they look the same with any color management setup.
- The same palette is used for Sculpt's Sculpt Color, and for Cache Flow's ‘Random Colors (Lambert)’ and ‘Random Colors (Blinn)’ Shader Modes.
