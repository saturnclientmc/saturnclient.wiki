Understanding the UI is crucial because it's used by other abstractions and packages, making it the top priority—though that can be subjective.

# RenderScope

`RenderScope` is an abstraction to Minecraft's `MatrixStack`, designed to mimic modern Minecraft's `DrawContext`. Since `DrawContext` is unavailable in older Minecraft versions, `RenderScope` provides a compatible alternative while offering a suite of rendering utilities for modern UI development.

---

## Overview

The class provides a suite of functions to draw text, rectangles, and textures, as well as utility functions to retrieve window dimensions and apply color manipulation like opacity.

---

## Methods

### `setOpacity(float alpha)`

Sets the opacity for all rendering operations using a float from 0.0 to 1.0.

- **Input**: `alpha` (float) — Opacity value (0.0 = fully transparent, 1.0 = fully opaque)
- **Effect**: Updates the internal alpha field used in color blending.
- **Internals**: The float is multiplied by 255 and shifted into the ARGB color format.

---

### `getColor(int color)`

Returns a color with the currently set opacity applied.

- **Input**: `color` (int) — An RGB color value.
- **Output**: The color with the alpha channel blended using `setOpacity`.

---

### `drawRect(int x, int y, int width, int height, int color)`

Draws a solid-colored rectangle on the screen.

- **Inputs**:
  - `x`, `y`: Position.
  - `width`, `height`: Dimensions.
  - `color`: ARGB color (opacity automatically applied).
- **Implementation**:
  - Uses the matrix stack for transformation.
  - Writes four vertices using `VertexConsumer` and Minecraft’s GUI render layer.

---

### `drawText(String text, int x, int y, boolean bold, int color)`

Renders text to the screen.

- **Inputs**:
  - `text`: The string to render.
  - `x`, `y`: Screen position.
  - `bold`: Whether to use bold font.
  - `color`: ARGB color.
- **Implementation**:
  - Chooses a bold or regular font renderer.
  - Uses `drawWithOutline` for smooth text.

---

### `drawRoundedCorner(int width, int height, int radius, int color)`

Draws a single rounded corner. Used internally for full rounded rectangles.

- **Inputs**:
  - `width`, `height`: Size of the corner.
  - `radius`: Curve radius.
  - `color`: ARGB color.
- **Algorithm**:
  - Iterates from 0 to radius and calculates starting X using the Pythagorean theorem to create a curve.

---

### `drawRoundedRectangle(int x, int y, int width, int height, int radius, int color)`

Draws a rectangle with rounded corners.

- **Inputs**:
  - `x`, `y`: Position.
  - `width`, `height`: Size.
  - `radius`: Corner radius.
  - `color`: ARGB color.
- **Implementation**:
  - Translates to each corner and draws a rotated/translated corner using `drawRoundedSide`.

---

### `drawRoundedSide(int cornerWidth, int cornerHeight, int radius, int color)`

Draws one side (corner) of a rounded rectangle.

- **Inputs**:
  - Same as `drawRoundedCorner`.
- **Used By**: `drawRoundedRectangle`.

---

### `getScaledWindowWidth()`

Returns the current scaled window width from the Minecraft client.

---

### `getScaledWindowHeight()`

Returns the current scaled window height from the Minecraft client.

---

### `drawTexture(Function<Identifier, RenderLayer> renderLayers, Identifier sprite, int x, int y, float u, float v, int width, int height, int textureWidth, int textureHeight, int color)`

Draws a textured rectangle with support for full control over UV mapping and custom color tinting.

- **Inputs**:
  - `renderLayers`: Function that returns a `RenderLayer`.
  - `sprite`: Texture identifier.
  - `x`, `y`: Screen position.
  - `u`, `v`: UV start.
  - `width`, `height`: On-screen size.
  - `textureWidth`, `textureHeight`: Full texture size.
  - `color`: ARGB color.

---

### Overloads of `drawTexture`

The class provides multiple overloads of `drawTexture()` to allow simpler calls:

1. Without `color` (defaults to white `-1`).
2. Without `regionWidth`/`regionHeight` (defaults to full texture size).

---

### `drawTexturedQuad(Function<Identifier, RenderLayer> renderLayers, Identifier texture, float x0, float x1, float y0, float y1, float u0, float u1, float v0, float v1, int color)`

Low-level method for drawing a textured quad with specific UV coordinates and position.

- **Used By**: `drawTexture` methods.
- **Notes**:
  - Internally sets the shader and calls `VertexConsumer` with texture coordinates and color.

---

## Summary

`RenderScope` is a utility that abstracts the verbose and version-specific Minecraft rendering APIs into a simple, consistent interface. Whether you're drawing rectangles, text, or sprites, this class provides a modern, flexible approach to UI rendering—even on older versions of Minecraft.