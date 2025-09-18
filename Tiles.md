# Introduction
Tiles are the entities that make up the individual squares in the placeable [grid](Grid). Each tile holds the status of if a unit is placed on it or not, as well as the "hitbox" of the tile for determining if given coordinates are within the tile. Currently it also handles if it is clicked for placing units.

# Usage

## Components

### TileStorageComponent
Handles the unit placed on the tile (add/remove/storage). A list of the methods within the component are shown in the UML diagram at the bottom of this page, additionally comments are provided in the code that further explains how to use the component.

### TileHitboxComponent
Holds the x and y values for the corners of the tile to check for collosions and checks if given x and y values are within the tiles x and y values. A list of the methods within the component are shown in the UML diagram at the bottom of this page, additionally comments are provided in the code that further explains how to use the component.

### TileInputComponent
Handles mouse clicking events for tiles.

## Initialising

To create a tile using the createTile() method from GridFactory the following variables are required:

###  **imageStatus:**
is an int that is used to choose between the olive and green variants of the tile asset 0 is olive and 1 is green (allows for checkered pattern of tiles).

###  **scale:**   
is a float that is used to scale the image, this will be used to scale the image based on based on the screen size of the user.

###  **x:**
is a float which is the x value of where the tile has been placed so the tile hitbox component can be updated to store the hitbox of the tile.

###  **y:**      
is a float which is the y value of where the tile has been placed so the tile hitbox component can be updated to store the hitbox of the tile.

###  **area:**     
is a [LevelGameArea](Level Game Area) that is being used, if createTile() is called in a LevelGameArea then this can be used for area.

```
        Entity tile = GridFactory.createTile(imageStatus, scale, x, y, area);
```

How the tile is created in the GridFactory:
```
        Entity tile =
                new Entity()
                        .addComponent(new TextureRenderComponent(image_path))
                        .addComponent(new TileHitboxComponent(maxX, maxY, minX, minY))
                        //area is the LevelGameArea being used
                        .addComponent(new TileStorageComponent(area))
```

# Future Changes
* Currently the tiles are invisible and the map background has the tile pattern, in the future the tiles will have the assets to make it look the same as the map so the grid can be dynamically sized.

# Testing
Testing has been done with unit tests, as the tile itself doesn't have many visual aspects to test. These tests are available in 
TileStorageComponentTest.java and TileHitboxComponentTest.java in source/core/src/test/com/csse3200/game/tile/TileStorageComponentTest.java and source/core/src/test/com/csse3200/game/tile/TileHitboxComponentTest.java respectively.

The testing done in TileTest.java is targeted at making sure the components TileHitboxComponent and TileStorageComponent are robust, by testing basic cases and some edge cases. Currently the components pass all tests.

# UML Diagram

Below is the UML Diagram of the tile and grid:

<img width="925" height="471" alt="485247353-166ca122-65d4-4a8b-bcb3-4cd45879e3b8" src="https://github.com/user-attachments/assets/4da1bacd-857b-4999-b3d4-08caef0dd8c2" />

