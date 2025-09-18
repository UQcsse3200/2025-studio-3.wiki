# Introduction

Level Game Areas extend Game Areas by creating a tile map with exactly one tile. 

The aim of game areas is to make it easy to create different levels for the Plants vs Zombies type gameplay. Each level requires a single 2304 × 1024 png map file with the game grid being a 5x10 tile area with each tile being 128x128 pixels beginning 256 pixels down and right from the top left corner like in the below (displayed at 1/4 size).

<img width="576" height="256" alt="level-1-map-v1" src="https://github.com/user-attachments/assets/3cd63e3f-c96f-4a3f-8901-2bd1ef7bd840" />

# Class UML Diagram

Note that in the below diagram, the level game area class does not include methods from the interface and abstract classes that were implemented and extended to save space.


<img width="635" height="345" alt="Level Game Area UML" src="https://github.com/user-attachments/assets/1961950f-d639-4721-ac7f-031e4528ad54" />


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
# Adding units to Deck (in-level Inventory)
 - When `LevelGameArea` is created, `spawnDeck()` is called, which in turn places a sprite into the deck using the following method
``` java
private void placeDeckUnit(Supplier<Entity> supplier, String image)
```
`spawnDeck()` makes multiple calls to the above function with unique suppliers (fancy lambda functions) and a path to the entity's image that will be placed in the deck.
`deckUnitCount` is initialised to `0` at the start of spawn deck, which is used to calculate where to place the sprite on the screen.

# Spawning units on the grid
 - The `public void spawnUnit(int position)` method currently places a dummy entity when triggered, this code can be amended to place the actual units when that functionality is completed. Pseudocode logic is given below for this:
```
1. Determine which unit type is selected using _selected_unit
2. Create that unit in it's designated factory
3. Get and set position coords (existing code)
4. set scale to render as desired (existing code)
5. call spawnEntity(unit)
```

# Future Changes

 - Passing of the level map name to the area to allow loading of assets for specific levels without needing to load all at the same time. 
 - Update of spawn logic as described above
 - Drag and Drop functionality
 - Graphical improvements

# Testing

## Unit Tests

Unit Testing of LevelGameArea has been implemented with JUnit 5 and Mockito, with the following Jacoco report as of 11 Sep 25.

<img width="955" height="642" alt="image" src="https://github.com/user-attachments/assets/e91c2ab7-57a4-43e8-89a8-a84ff31692a1" />

## Game Testing

The base level game config was tested by changing the default map file path before the game is run.

Level 1 Map:

<img width="600" alt="Level 1 Map" src="https://github.com/user-attachments/assets/daafceec-3c90-4403-a8fd-5220f3eaab72" />

Level 2 Map:

<img width="600" alt="Level 2 Map" src="https://github.com/user-attachments/assets/99ae6ea2-eb55-452c-9a4e-b9fa504569af" />

2. The video below presents the "drag and drop" feature completed from sprint 1. It can be seen that a defence unit must be selected before clicking on the grid to place a unit. The selected unit follows the cursor and indicates that a click on the grid would lead to a successful placement of the unit. Right click functionality of removing troops has also been maintained.

https://github.com/user-attachments/assets/af181cbc-ec7c-4a47-9705-b5257a4a83a1








