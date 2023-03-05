# Overview

MicoJS has some support for [Tiled](https://www.mapeditor.org/) TMJ maps on all platforms **except ESPboy**.
Tilemaps are a good way to add scenery to your game without wasting space with large bitmaps.
They are also much faster than using sprites.

# Tiled settings

Not all Tiled settings are compatible with MicoJS.
When creating a new map, ensure that:
- Orientation is set to "**Orthogonal**"
- Tile layer format is set to "**CSV**"
- Tile render order is set to "**Right Down**"
- Map size is "**Fixed**"
- The map can have multiple Tile layers
- The map can have a single Object layer to define at what depth sprites (image/text/rect) should be drawn

When you add a Tileset, ensure that:
- Put the tileset images in the same folder as the tilemap tmx
- "Embed in map" is **checked**
- "Use transparent color" is **unchecked**
- Margin is **0**
- Spacing is **0**
- Tile width and height match the map's tile width and height

To import the tilemap to MicoJS:
- Select "File" then "Export"
- Select "JSON map files (*.tmj *.json)"
- Save the file with a **tmj extension**
- Drag-and-drop the saved tmj and its images into the file list of a MicoJS project
- A corresponding resource will be created for each tmj file (eg, Level-1.tmj will become R.Level1).

# MicoJS

To render render the tilemap:
- call `setTileMap(R.Level1);`

To scroll around the map, set the `CAMERA_X` and `CAMERA_Y` variables:
- `CAMERA_X = 10; // move view 10 pixels to the right (tilemap moves 10 pixels left)`

To read a tile's custom properties, use:
- `const propertyValue = getTileProperty(pixelX, pixelY, "propertyName");`

# Planned Features

- Tile properties are currently saved, but there is no API to access them yet.
- There is currently no way to move the camera.
- Loading maps/textures from SD
- Support for mirrored/flipped tiles
- Animated tiles