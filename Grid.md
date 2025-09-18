# Introduction
The LevelGameGrid class is used within the level game area for storing [tile](Tiles) entities. The grid stores an array of tile entities and stores the dimensions of the grid as row and column values. The grid class is also able to retrieve or replace any tile entity with simple getter and setter methods.

# Usage
## Initialising
The grid class is initialised through the LevelGameArea, spawnGrid() method. This method is called when the create() method of the level game area is called.
spawnGrid() takes in three parameters:
1. int rows: The number of rows in the grid.
2. int cols: The number of columns in the grid.
3. float scale: A float value used for scaling tile assets as different grids of different dimensions are still designated the same amount of screen space.

GridFactory is used for creating the tile entities with its associated components and the grid factory is called as:
```
tile = GridFactory.createTile(imageStatus, scale, tileX, tileY);
```
Where tileX and tileY are float values that represent the tile's location relative to the bottom left corner of the screen. Once the tile is created, it is added to the grid and spawned as an entity by the method spawnEntity().

_**Tiles are spawned from the bottom left corner and position (row = 0, col = 0) refers to the bottom left tile of the grid**_

## Getters and Setters
The LevelGameClass has access to methods, addTile(), setTile() and getTile(). addTile() and setTile() are methods both used for changing the tile entity stored at a given index to a new supplied tile entity. However, addTile simply takes a single integer index value, whereas setTile takes integer values row and col. Similar to setTile, getTile also takes row and col values as parameters for specifying the tile of interest.

# Future changes
Future changes for the grid class would be to implement additional methods to increase the functionality of the game. These methods can include, handling events for placing defensive units down (consider if space is occupied or empty) or handling events when a defensive unit is removed (either by the player or by the enemy team).

# Testing
Testing was done for the dynamic sizing of the grid by specifying placeholder/temporary constants for different grid dimensions. The results can be viewed below:
5 x 10 grid (Level one grid dimensions)
<img width="480" height="270" alt="5 x 10 grid" src="https://github.com/user-attachments/assets/834c71bd-546e-4d46-a6ba-efb52f5167e2" />

7 x 14 grid (Temporary grid dimensions used for testing purpose)
<img width="480" height="270" alt="7 x 14 grid" src="https://github.com/user-attachments/assets/a33f48bd-789a-4a5c-b490-0d0ba57c2530" />

# Grid System UML Diagram
UML diagram with classes involved in the grid and tile system. Attributes and operations relevant to the grid and tile system were included. As tiles are not a seperate class, rather entity classes with their own respective components, note that Entity generally refers to tile entities.

<img width="800" height="460" alt="Grid System UML" src="https://github.com/user-attachments/assets/166ca122-65d4-4a8b-bcb3-4cd45879e3b8" />
