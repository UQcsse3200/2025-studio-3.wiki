# Introduction

Level Game Areas extend Game Areas by creating a tile map with exactly one tile.
The aim of game areas is to make it easy to create different levels for the Plants vs Zombies type gameplay. Each level requires a single 2304 × 1024 png map file with the game grid being a 5x10 tile area with each tile being 128x128 pixels beginning 256 pixels down and right from the top left corner like in the below (displayed at 1/4 size).

<img width="576" height="256" alt="level-1-map-v1" src="https://github.com/user-attachments/assets/3cd63e3f-c96f-4a3f-8901-2bd1ef7bd840" />


## Temporary Work-around for screen positioning 
To get an on screen pixel for a grid square use the following 

1. Work out grid coordinates from bottom left in (x, y) format starting with (0,0) being the bottom left corner.
1. Position in pixels is ( `(x * 128 )/ (1024 * ServiceLocator.getRenderService().getStage().getHeight()`, `(y * 128) / (1024 * ServiceLocator.getRenderService().getStage().getHeight()`)
1. For the "playing area grid, start at (2, 1) for the bottom left tile

# Creating and Using

To create new levels for use in the game add the map image to assets and ensure it is loaded. Then add the name of the level map to the TerrainType enum in the Terrain Factory as follows.

``` Java
public enum TerrainType {
    FOREST_DEMO,
    FOREST_DEMO_ISO,
    FOREST_DEMO_HEX,
    LEVEL_ONE_MAP
  }
```

Then add the terrain type to the switch statement in createTerrain() like below:

``` Java
switch (terrainType) {
    // other terrain types here
    case LEVEL_ONE_MAP:
      TextureRegion levelMap =
            new TextureRegion(resourceService.getAsset("images/level-1-map-v1.png", Texture.class));
        return createLevelMap(levelMap);
      default:
        return null;
}
```

# Future Changes

 - Passing of the level map name to the area to allow loading of assets for specific levels without needing to load all at the same time. 

 - Functions to convert screen position to grid and reverse

# Testing

Unit Tests are provided for the GameArea abstract class. Initial testing of LevelGameArea has been conducted visually by running the program.


