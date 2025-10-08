# Introduction

Level Game Areas extend Game Areas by creating a tile map with exactly one tile. 

The aim of game areas is to make it easy to create different levels for the Plants vs Zombies type gameplay. Each level requires a single 2304 × 1024 png map file with the game grid being a 5x10 tile area with each tile being 128x128 pixels beginning 256 pixels down and right from the top left corner like in the below (displayed at 1/4 size).

<img width="576" height="256" alt="level-2-map-v1" src="https://github.com/user-attachments/assets/8ec5b711-c171-4c4b-bd71-8f2ddab31fda" />

# Class UML Diagram

Note that in the below diagram, the level game area class does not include methods from the interface and abstract classes that were implemented and extended to save space.

<img width="621" height="321" alt="Level Game Area UML" src="https://github.com/user-attachments/assets/a73001eb-858a-497a-855b-b0536ed84425" />

# Adding units to Deck (in-level Inventory)
 - When `LevelGameArea` is created, `displayUI()` is called, which in turn builds the players deck from available units and inventory items. The units are currently hardcoded, however item implementation is done through the `ProfileService`. The created unitList and itemList are then passed to the `HotbarDisplay` component to be created on screen.

``` java
private void displayUI() {
    // add components here for additional UI Elements
    unitList.put("images/sling_shooter_front.png", DefenceFactory::createSlingShooter);

    unitList.put("images/forge_1.png", DefenceFactory::createFurnace);

    for (String itemKey :
        ServiceLocator.getProfileService().getProfile().getInventory().getKeys()) {
      if (itemKey.equals("grenade")) {
        itemList.put("images/items/grenade.png", ItemFactory::createGrenade);

// More code here

    ui.addComponent(new GameAreaDisplay("Level One"))
        .addComponent(new HotbarDisplay(this, tileSize, unitList, itemList));

    spawnEntity(ui);
 
```

# Spawning units on the grid
 - The `public void spawnUnit(int position)` method calls the provided supplier method to place a unit and handles the actions of placed items.

# Future Changes
 - Simplification of `spawnUnit()` to remove item logic from the method (This was not Team 7 code).
 - Improvements to Hotbar and user interaction with drag and drop interface.
 - Improvement of test coverage on code from other Teams

# Testing

## Unit Tests

Unit Testing of LevelGameArea has been implemented with JUnit 5 and Mockito, with the following Jacoco report as of 18 Sep 25.
> Of note: spawnUnit, checkGameOver, spawnProjectile, spawnScrap, spawnRobotOnDefence and the multiple lambda functions have been created by other teams, testing will be added for these (either by us or them) but due to time constraints and the back to back PRs into main on 17/18 Sep this has not been done yet.

<img width="859" height="656" alt="image" src="https://github.com/user-attachments/assets/4b6892bb-bf44-4e7e-9a60-673fd4ff04ab" />


## Game Testing

The base level game config was tested by changing the default map file path before the game is run.

Level 1 Map:

<img width="600" alt="Level 1 Map" src="https://github.com/user-attachments/assets/daafceec-3c90-4403-a8fd-5220f3eaab72" />

Level 2 Map:

<img width="600" alt="Level 2 Map" src="https://github.com/user-attachments/assets/99ae6ea2-eb55-452c-9a4e-b9fa504569af" />

For sprint 3, more map implementations have been made. By adding configuration to levels.json, three new maps have been introduced to make levels match where they are on the world map. For instance, level 1 and level 2 will be now using new "Grass Map" as shown below. Moreover, the map made for level 3 and level 4 is "Town Map". 


Grass Map:

<img width="600" alt="level_map_grass" src="https://github.com/user-attachments/assets/d191f4d2-3c1c-45eb-8c05-761fc9cb9cff" />

Town Map:

<img width="600" alt="level_map_town" src="https://github.com/user-attachments/assets/cf6a2233-1aab-438a-a2d9-7e185e84965c" />

Map for Final Level:

<img width="600" alt="level_map_final" src="https://github.com/user-attachments/assets/c5f1ab16-a4d9-40a6-8087-18bd7b25d5e4" />

Below is a sample implementation for updated levels.json:

 * Level 3 configuration details:
 * Level number: 3
 * Enables slot machine mechanic for random events
 * Map file: "images/backgrounds/level_map_grass.png"
 * Grid size: 5 rows x 10 columns
 * Contains 3 enemy waves with increasing difficulty
 * Each wave defines:
     - waveWeight (difficulty scaling)
     - minZombiesSpawn (minimum enemies per wave)
     - spawnConfigs (spawn cost and chance for each zombie type)
     - Progresses to next level: "levelFour"

```
"levelThree": {
      "levelNumber": 3,
      "isSlotMachine": true,
      "mapFile": "images/backgrounds/level_map_grass.png",
      "rows": 5,
      "cols": 10,
      "waves": [
        {
          "waveWeight": 20,
          "minZombiesSpawn": 5,
          "spawnConfigs": {
            "standard": { "cost": 2, "chance": 0.5 },
            "fast": { "cost": 3, "chance": 0.3 },
            "tanky": { "cost": 5, "chance": 0.15 },
            "bungee": { "cost": 4, "chance": 0.05 },
            "teleport": { "cost": 6, "chance": 0.05 }
          }
        },
        {
          "waveWeight": 50,
          "minZombiesSpawn": 10,
          "spawnConfigs": {
            "standard": { "cost": 2, "chance": 0.4 },
            "fast": { "cost": 3, "chance": 0.35 },
            "tanky": { "cost": 5, "chance": 0.2 },
            "bungee": { "cost": 4, "chance": 0.05 },
            "teleport": { "cost": 6, "chance": 0.1 }
          }
        },
        {
          "waveWeight": 75,
          "minZombiesSpawn": 15,
          "spawnConfigs": {
            "standard": { "cost": 2, "chance": 0.35 },
            "fast": { "cost": 3, "chance": 0.35 },
            "tanky": { "cost": 5, "chance": 0.2 },
            "bungee": { "cost": 4, "chance": 0.1 },
            "teleport": { "cost": 6, "chance": 0.15 }
          }
        }
      ],
      "nextLevel": "levelFour"
    },
```


2. The video below presents the "drag and drop" feature completed from sprint 1. It can be seen that a defence unit must be selected before clicking on the grid to place a unit. The selected unit follows the cursor and indicates that a click on the grid would lead to a successful placement of the unit. The right-click functionality of removing troops has also been maintained.

https://github.com/user-attachments/assets/af181cbc-ec7c-4a47-9705-b5257a4a83a1


## Key Changes made for refactoring

The LevelGameArea class was refactored to improve maintainability, fix spawning logic issues, and streamline map loading by removing dependencies on outdated factory classes. The refactor also introduced improved wave preview functionality and enhanced unit tracking.

* Removed MapFactory and TerrainFactory dependencies – Map loading was refactored to directly load map textures and configurations from levels.json rather than relying on intermediary factory classes.

* Improved unit tracking – Fixed inconsistencies in how spawned units were tracked and removed within LevelGameArea, ensuring more accurate synchronisation between the game state and internal lists.

* Wave preview implementation – added a wave preview camera pan feature to show upcoming enemy waves. Included unit tests to verify camera movement and entity placement.

* Refactored structure and cleanup – Reorganised variable definitions and simplified constructors, removing redundant logic and unused imports to enhance code clarity.






