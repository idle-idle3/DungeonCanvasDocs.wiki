Welcome to the DungeonCanvasDocs wiki!

# Features List
This addon contains 4 docks. Recommended to use this addon with two monitors due to space limitations with the editor. The main purpose of this addon is to allow level creation within the editor directly with .tscn files instead of doing replacement from 2d to 3d. In addition, the addon heavily uses groups to control the visualization and manipulation to control scenes. It is recommended to add "DUNGEON_CELL" to your projects groups if you want to easily remove groups from your project later.

Currently, the addon works best with the main camera set to Top Orthogonal mode. (Num Pad 7)

* DungeonCanvas Dock
* Rules Dock
* Tile Palette Dock
* Layers Dock

# Limitations
1. This addon is intended for DungeonCrawling Games that use 3D cells on a 2D plane. All cells are drawn in the XZ plane (0 - Boundary). Y Dimension range is (Cell Size/2,Cell Size /2). Y Support is currently at the experimental stage so use with caution if you want to design full 3D levels.
2. There does not seem to be an API call to pull all group names from the project settings.



# Important
Please configure 
**cell size** according to your project needs. The project is currently using a default of two. "Height" is currently experimental and hasn't been thoroughly tested. Recommended to keep height at zero.
<img width="1202" height="134" alt="dock1" src="https://github.com/user-attachments/assets/38162b67-cf77-4489-954b-c3e03bdeab75" />


# Getting Started:
This tool extensively uses Wang Tilesets so you will need to first create a tileset with the addon in order to begin. The addon primarily works with .tscn files and no other formats.

The fastest way is to automatically generate all of the necessary tiles by preparing a separated mesh into floor,corner, and edge pieces and then let the autogeneration tool handle the rest.. Look at the /demos folder to find an example. You can include more scenes if you require the variation. All created cells should have the "DUNGEON_CELL" group in order for the addon to function. The name of "DUNGEON_CELL" can be configured in the global settings.

In the TileEditor Tab, you have multiple options. 
1. Open the Tile Generator for Blob Sets. Place Accordingly and the plugin will generate tileset scenes 
2. Open the Tile Generator for Edge Sets Place Accordingly and the plugin will generate tileset scenes 
3. Place all tile scenes and autodetect bit mask based on physics collision and save the preset file
4. Manually add bitmasks and save the preset file.

For option 3 and 4, remember to select the correct tileset type from the bit mask editor before you save. If you are not using the auto-generation, then you will need to include the 'DUNGEON_CELL' group to your cell scene.

Afterwards, reload the editor for the addon or add the preset from the tile palette to see the newly created preset. You can add assets to collections for general use and add door scenes to "Doors" collection.


# Edge Set
## Pros
* Requires 16 Tiles
## Cons
* Produces corners with messing edges
* Difficult to tell apart cells in in Orthogonal mode view; NEed to create minimap meshes to help

# Blob Set
## Pros
* Easiest to work with
## Cons
* Requires 47 Tiles



# Docks

## DungeonCanvas Dock

### Top Panel
Settings Control
<img width="1202" height="134" alt="dock1" src="https://github.com/user-attachments/assets/38162b67-cf77-4489-954b-c3e03bdeab75" />

#### Cell Size
Cell Size controls all of the placement and grid logic within the project. This value is global and local cell size settings for scenes is not supported. 

####Height
Controls the placement of cells in the Y-Axis. Currently experimental. I recommended keeping this value at zero until further updates.

#### Quick Preview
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
Addon uses a whitelist approach for painting. The plugin will be disabled for files that are located outside of the whitelist. You can add more than one search directory but cannot have any empty directories. The default whitelist path is 'res://workspace/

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

#### Grid Settings
Handles changes to the grid. Lines, numbers and line thickness can be adjusted here. Note: If the thickness is too low then the lines will not render when the camera is located far away.

#####Settings
* Global Limits: Use Global limits found in the the global settings
* Use Local: Update the limits to the current "DUNGEON_CELL" group found in the scene.
* Use Defined: Uses user defined settings for the grid

The grid does not automatically update and must be reloaded to show changes. These settings will affect the limits of how some brushes work.

#### Pathing
Connects two selected cells using A* Star Algorithm. Contains extra settings to adjust diagonal cells and A* Star Settings. This tool uses the currently active tileset in the tilepalette.

Autoenclosure runs after the path has been created and attempts to block unwalkable areas.

#### Automap
Enables automapping when cells are drawn using painting tools. 

Settings:
* Match Only - Matches the cell and does not feed newly created cells back into the automapper.
* Match Created - Matches the cell along with feeding newly created cells into the automapper.
* Recursion - Matches the cell, upon failure if a cell does not match, attempt to match the cell paired together with its neighbor. Newly Created Cells are feed back into the automapper.

Run Auto Map All - Ensure the automapper feeding all of the cells belonging to the 'Dungeon Cell' system group. Note: This operation is very slow.

### Tileset Editor
Contains utilities to help with creating tilesets along with editing existing.

### Palette Tools

Important!
By default, most tools will attempt to erase existing cells but if a cell is nested under a packedscene as a collection of multiple cells. Godot will delete the cell from the editor but the cell will appear again once when the scene is reloaded. To get around this, it is recommended to "Set Scene to Local" on all nested scenes that contain multiple dungeon cells before you begin editing. A "Unwrap Nested" option exists for most tools to automate this process but is limited to a nesting depth of 1. (A cell that is a grandchild will fail.) The unwrap functionality is achieved by a hack rather than something that is officially present in the Godot API so I can't guaranteed stability for cells that very nested.

You can use the duplicate cells option in the layer display to detect where multiple cells might be located.


#### Paint Tool:
Allows painting of the currently selected cell in the tile palette. Compatible with automap.

#### AutoTile:
Requires a tileset to be selected. Allows painting of a cell where it automatically updates based on its neighbors. This is useful for making wide open rooms. This is closely related to Godot's Terrains but multiple terrains' are not supported. Compatible with automap.

#### Bucket Fill:
Fills the area the current cell from the tile palette. Compatible with automap.

#### Line Tool:
Draws a line based on two points. Compatible with automap.

#### Erase Tool.
Deletes a cell. Incompatible with automap.

#### Style Brush
Requires a tileset to be selected.
Replaces the cell with a cell from the current tileset. Useful for changing the style of tilesets. Compatible with automap.

#### Edge Erase/Edge Brush Tool
Requires a tileset to be selected.
A specialized tool useful for creating mazes. It works like an autotile algorithm versus directly placing edges. Compatible with automap.

#### Square Tool
Paints a square based on the length using the selected cell from the tile palette. Compatible with automap.

# Tileset Editor
Tool to help with generation of tileset. The addon suports only two tileset types (2x2 Edge Sets and 3x3 (Minimal Blob Sets). Please Read https://www.boristhebrave.com/permanent/24/06/cr31/stagecast/wang/intro.html For more information regarding Wang Tilesets.

The addon expects bitmask to be set in the following style.
* ON-BIT: Walkable Areas
* OFF-BIT:Walls

Two generator scripts exist to help with the automation of the necessary tilesets for the addon. You need to bring your scenes together and place them accordingly. There is no functionality to autoplace scenes for a cell. The Addon requires all cells to be the length as the cell size. All Cells should be centered at 0,0,0 Locally as recommended by Godot.

If you already have existing scenes, you can manually assign bitmasks to your scenes with the help of the bit mask editor. You will need to set the correct tileset type before you start. You can also set it manually by adding the 'bit_mask' Meta property to each cell. 

Use the Editor Tab if you want to add multiple cells to a bitmask value. The generator tab will typically create a new tileset.

To bulk add groups to a cell, add the groups via the groups tab via inspector and then hit save selected scene to local. This will push the groups onto the scene locally but you will need to restart the editor to see the changes.

The addon will give a warning if you are missing any cells with a certain bitmask.

Tileset files are saved to the tile path found in global settings. You will need to reload the palette to see the tileset.

# Rules
A control panel for the rules used for the automapper. You can disable, enable or move rule collections around. See Rules for more information regarding matching options.

# Layers
A control panel for the groups used in the project. You can adjust opacity, visible and lock all cells within the group. Any non-system groups cells can be added here. Note: This panel is global across the workspace and cannot be set locally. Deleted layers will not affect any cells. Layers contains a utility to tell if there are multiple cells that are existing in the scene at the same location. Layers can be set to be a data layer where it will not be considered for rule matching. Rule matching uses the group names from the layer system

# TilePalette
A control panel for managing cell painting Options.
* Tileset: Displays all tilesets found with the project. The active tab represents the current selected scene.
* Doors: This is a special collection that is used by the door convert. The selected cell is used for that utility.
* Collections: Randomly assorted scene files go here.
* Group: A special option that allows easy assignment of groups to nodes./ Enable the erase option in paint brush to allow group erasing

While you can place assets using the tile palette, you cannot freely transform objects on the cell as it will always be on the center. It is recommended to use a separate asset placer addon for that purpose.

# Rule Matching
* Create a new rule from the rule editor and then press edit rule to open the DungeonRuleEditor scene. You will need at least one RuleEditorBranch that starts with 'input' and 'output' in order for the automapper to work. Multiple inputs and outputs are allowed for easier organization and are processed by tree order. Nested branches are ignored. The Automapper accepts inputs of RuleTileMatch and creates the outputs if the input conditions are valid. Rules are based on the logic of the RuleTileMatch tile and its local position in the DungeonRuleEditor Scene. The class script adjusts opacity based on the currently selected branch.

You have the following (RuleTileMatch) nodes to match a rule:

## Input
* Single Tile Match - Used for Input/Output. Returns True if the Child Scene of the cell matches. This node is optional but can used if better clarity.
* Any Tile Match - Used for Input. Returns True if there exists a cell with the defined group
* Empty Tile Match - Used for Input. Returns True if an object does not exist for a group in its current location. IF used for output is used for clearing cells. By default it clears everything at its position, can be set to clear cell of a particular group.
* Contains Tile - Used for Input. Returns True if the cell matches a child scene.
## Output
* Fill Tile - Used for Output. Continuously creates cells towards a given direction until it hits a boundary.
* Random Tile - Used for Output. Creates a copy of a random child cell.
## Decorator
* Not Decorator Tile - Inverts an Input Rule Condition


## Processing Logic:
After a tile is placed, the tile will be checked against all enabled rules until a rule matches. If a single rule matches, then the automapper stops and attempts to output the tiles found in the rule. If there are any existing cells at the output locations then the automap will not create the cells.


The following nodes will match the topmost group assigned to them otherwise defaults to 'dungeon cell'

