# Introduction
Tiles are the entities that make up the individual squares in the placeable [grid](Grid). Each tile holds the status of if a unit is placed on it or not, as well as the "hitbox" of the tile for determining if given coordinates are within the tile. Currently it also handles if it is clicked for placing units, but that is planned to change.

# Assets
Green tile variant:

<img width="250" height="250" alt="green_tile" src="https://github.com/user-attachments/assets/98c0a323-f9f6-4ba4-ac68-7f5d7bc16cd8" />

Olive tile variant:

<img width="250" height="250" alt="olive_tile" src="https://github.com/user-attachments/assets/dd7b7989-a805-459d-8f6a-56e39f822f8a" />


# Usage

## Components

### TileStorageComponent
Handles the unit placed on the tile (add/remove/storage). A list of the methods within the component are shown in the UML diagram at the bottom of this page, additionally comments are provided in the code that further explains how to use the component.

### TileStatusComponent
Similar functionality to TileStorageComponent, but will be removed in sprint two.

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
* Currently the checking of the "hitbox" is not correctly implemented as it has been difficult working with the different coordinate systems of the game
* Drag and drop of units onto tiles will be supported, however, it just wasn't able to be finished for sprint one (branch task/grid-mouse-position has prototype)

Video of prototype mentioned above:

https://github.com/user-attachments/assets/132398f5-18ec-47a0-ac41-7779afefffff

# Testing
Testing has been done with unit tests, as the tile itself doesn't have many visual aspects to test. These tests are available in TileTest.java in source/core/src/test/com/csse3200/game/tile/TileTest.java.

The testing done in TileTest.java is targeted at making sure the components TileHitboxComponent and TileStorageComponent are robust, by testing basic cases and some edge cases. Currently the components pass all tests.

# UML Diagram

Below is the UML Diagram of the tile and grid:

<img width="925" height="471" alt="485247353-166ca122-65d4-4a8b-bcb3-4cd45879e3b8" src="https://github.com/user-attachments/assets/4da1bacd-857b-4999-b3d4-08caef0dd8c2" />

