# Tile Copy

A bulk-editing plugin for Godot 4.7 `TileSetAtlasSource`.

## Installation

Place `addons/tile_copy` in your project, then enable **Tile Copy & Terrain** under **Project > Project Settings > Plugins**.

## Usage

Select tiles in an Atlas source in the TileSet editor. Action buttons will appear in the Inspector.

- **Copy / Paste**: Copies `TileData` properties. When multiple tiles are selected, they are matched by relative coordinates.
- **Setting**: Choose the tiles and properties to paste.
- **Change Terrain**: Replaces the selected tiles' **From** terrain with the **To** terrain and updates valid edge and corner peering bits.

Paste and Change Terrain support Undo / Redo.

For questions or suggestions, contact: wyfyjc@foxmail.com
