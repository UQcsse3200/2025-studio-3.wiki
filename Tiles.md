# Introduction
Tiles are the entities that make up the individual squares in the placeable grid. Each tile holds the status of if a unit is placed on it or not, as well as the "hitbox" of the tile for determining if given coordinates are within the tile (currently not used).

# Usage

## Components

### TileStorageComponent
Holds the unit placed on the tile

### TileHitboxComponent
Holds the x and y values for the corners of the tile to check for collosions.
Checks if given x and y values are within the tiles x and y values.

## Initialising

```
        Entity tile =
                new Entity()
                        .addComponent(new TextureRenderComponent(image_path))
                        .addComponent(new TileHitboxComponent(maxX, maxY, minX, minY))
                        //area is the [LevelGameArea](Level Game Area)
                        .addComponent(new TileStorageComponent(area))
```

# Future Changes
Currently the checking of the "hitbox" is not correctly implemented as it has been difficult working with the coordinate system

# Testing
Testing has been done with unit tests.