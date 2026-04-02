Welcome to the DungeonCanvasDocs wiki!

# Features List
This addon contains 4 docks. Recommended to use this addon with two monitors. Recommended to use this plugin in Top Orthogonal mode. (Num Pad 7)

# Limitations
This addon is intended for DungeonCrawling Games that use 2D tiles in a 3D space. All cells are drawn in the XZ plane (0 - Boundary)

* DungeonCanvas Dock
* Rules Dock
* Tile Palette Dock
* Layers Dock

# Important
Please configure 
**cell size** according to your project needs. The project is currently using a default of two. "Height" is currently experimental and hasn't been thoroughly tested. Recommended to keep height at zero.
<img width="1202" height="134" alt="dock1" src="https://github.com/user-attachments/assets/38162b67-cf77-4489-954b-c3e03bdeab75" />



# Docks

## DungeonCanvas Dock

#### Top Panel
Settings Control
<img width="1202" height="134" alt="dock1" src="https://github.com/user-attachments/assets/38162b67-cf77-4489-954b-c3e03bdeab75" />

##### Cell Size
Cell Size controls all of the placement and grid logic within the project. This value is global and local cell size settings for scenes is not supported. 

##### Height
Controls the placement of cells in the Y-Axis. Currently experimental. I recommended keeping this value at zero until further updates.

##### Quick Preview
Starts the current scene within a free pan camera view. More features will be added in the future. This addon is currently using the free look camera by adamviola https://github.com/adamviola/simple-free-look-camera

The scene file is located at res://addons/custom_dock/camera_preview/quick_scene_preview.tscn if you want to make more modifications.

# Global Settings
Adjusts project wide settings

## Grid 
Adjusts maximum grid display values for the project. Editor will crash if the value is set too high. This also influences the behavior of painting tools if local grids is not used.

## System Groups
Update the names of the core groups that project uses. Press apply changes to update the group names for all changes to take effect. You cannot start group names with an underscore "_" since that is reserved for Godot's Internal groups. This also influences the name of the group on the layer display.

## Paths:
Set search paths for where the addon should look for files.

### Working Direction Path
Addon uses a whitelist approach for painting. The plugin will be disabled for files that are located outside of the whitelist. You can add more than one search directory but cannot have any empty directories.

### Add Tileset Path
Path for searching tilesets. You can add more than one search directory but cannot have any empty directories.

### Add RulePath 
Path for searching Rule Collections. You can add more than one search directory but cannot have any empty directories.

### Add Collection
Path for searching collections. You can add more than one search directory but cannot have any empty directories.



## Shortcuts:
TODO:

### Palette
Contains tools used for drawing

#### Selection Info Panel

<img width="1154" height="306" alt="image" src="https://github.com/user-attachments/assets/014602e7-544a-44d8-8707-9768cde17928" />

Shows information about the state of the editor and the currently selected cell.

##### State:
Selected if in valid editing scene and whitelist directory otherwise the plugin will display as INACTIVE. Out of Frame will be display if outside of the scene's camera 3D

###### Inactive State:
* If in script window
* If currently edited since root node is not node3D
* Not editing within a file in the whitelist
* If edited scene is newly created and unsaved.

Tools will be hidden in the inactive state.

* Shows Grid Position of the Mouse in X,Z coordinates.
* tileName: Name of selected tile
* Tilesets: Tilesets and bitmask value where the scene file belongs. The order is decided by the ordering of presets in TilePalette Dock. This order is only updated after restarting editor.
* TileLayers: Groups that the cell belongs to.
* TileImage: Display the image of the first tileset that the cell belongs. If a cell does not belong to a tileset then it will be displayed as '?' instead.

#### Cell Utility Panel
Quick utilities for managing cells.
* Lock/Unlock Cell
* Tile Conversion: If the scene belongs to a tileset, then switch to the corresponding cell in its tileset.
* Auto-enclose: Converts the cell into so that non-walkable areas are walled off.
* Delete Cell - Removes Cell
* Set Camera Position - Sets the camera position for the Quick Preview

#### Search BitMask Tab
* Allows searching of Bitmask to replace cell. Read https://www.boristhebrave.com/permanent/24/06/cr31/stagecast/wang/intro.html for more information regarding possible combinations. Editor contains suggestions for which cell to replace.
<img width="1148" height="1058" alt="image" src="https://github.com/user-attachments/assets/e433deec-7ddd-4068-b76e-b420e39ed4f8" />


#### Movement Control Tab
* Tab for quick access to grid based movement
* Movement in 4 directions and UP/Down on the Y Axis
* Rotation - Creates a new cell based on its rotated bitmask. Set 'Free' to freely rotate the the object.
* Clone - Creates a duplicate of the cell created in the given direction
* Door Convert - Removes an edge from the selected cell and then places a door based on the currently selected door cell in the "Door" collections within the Tile Palette
* Fixed Position Transform - Sets the cell at the given position

#### Quick Adjustment Options
Miscellaneous Options to adjust cell position
* Set Cell Position to Zero
* Align to grid if a cell is not aligned properly instead of manually setting values in the inspector.

#### Extra Clone Options
Miscellaneous Options for cloning cells. Mostly with continuous filling until a boundary is hit. Options for ignore boundary refer to the tool's local settings and not the plugin's actual boundary.

#### Selection Options
##### Grouping Options
Parenting options for selected Cells.
* Group Selected to Node3D: Moves all selected cells under a new node3d
* Reparent to Root: Moves all selected cells to be parented the scene root node 
* Merge Cells: Parents all of the selected cells to the parent of the first found neighbor.
* Separate Cells: Removes selected cells from their parents and moves them to the root.

Warning: Cells that are grouped inside of a packedscene cannot be modified with these functions.

#### Scene Utils:
* Unpack Selected Scenes: Converts the scene to "Set Scene as Local"
* Save Selected as New Scene: Resaves the scene. Useful if you want to push group changes onto the cell scene itself without needing to open it. However, this requires a restart to work.


### Tileset Editor
Contains utilities to help with creating tilesets along with editing existing.