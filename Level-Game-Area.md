# Introduction

Level Game Areas extend Game Areas and now create a map texture background.

The aim of game areas is to make it easy to create different levels for the Plants vs Zombies type gameplay. Each level requires a single 2304 × 1024 png map file with the game grid being a 5x10 tile area with each tile being 128x128 pixels beginning 256 pixels down and right from the top left corner like in the below (displayed at 1/4 size).

<img height="256" alt="level_map_grass" src="https://github.com/user-attachments/assets/5bb6ae73-f04b-47a5-a4ab-71c769c1138a" />

# Class UML Diagram

Note that in the below diagram, the level game area class does not include methods from the interface and abstract classes that were implemented and extended to save space. Additionally, item handler class and wave preview manager class included.

<img width="636" height="343" alt="LevelGameArea UML" src="https://github.com/user-attachments/assets/439778fc-135e-448a-8e15-d4e20b8540ef" />

# Adding units to Deck (in-level Inventory)
 - When `LevelGameArea` is created, `displayUI()` is called, which in turn builds the players deck from available units and inventory items. The units are determined by a call to the Armoury, with prior methods used to unlock based on the current and previous levels, however item implementation is done through the `ProfileService`. The created unitList and itemList are then passed to the `HotbarDisplay` component to be created on screen as two seperate bars.

``` java
protected void displayUI() {
    Profile profile = ServiceLocator.getProfileService().getProfile();
    ConfigService configService = ServiceLocator.getConfigService();

    populateUnitList(profile, configService);
    populateItemList(profile.getInventory(), configService);

    for (String itemKey :
        ServiceLocator.getProfileService().getProfile().getInventory().getKeys()) {
      if (itemKey.equals("grenade")) {
        itemList.put("images/items/grenade.png", ItemFactory::createGrenade);

    ui =
        new Entity()
            .addComponent(new GameAreaDisplay(this.currentLevelKey))
            .addComponent(new HotbarDisplay(this, tileSize, unitList, itemList));
    spawnEntity(ui);

// more code here
 
```

# Spawning units on the grid
 - The `public void spawnUnit(int position)` method calls the provided supplier method to place a unit and handles the actions of placed items. During sprint 3 this has been refactored to seperate unit and item logic. A new ItemHandler class has been created to perform item effects.

# Testing

## Unit Tests

Unit Testing of LevelGameArea has been implemented with JUnit 5 and Mockito, with the following Jacoco report as of 09 Oct 25.
> Of note: As in previous sprints, late changes to LevelGameArea through multiple merges into main has prevented greater coverage. This will be rectified early in sprint 4.

<img width="803" height="862" alt="image" src="https://github.com/user-attachments/assets/b97e9d61-d208-46dc-a145-37c8c5ea22ef" />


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

```json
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

## Testing of Wave Preview

The Wave preview was tested extensively to confirm functionality, the below video capture one of the final tests after merges with other teams features:


https://github.com/user-attachments/assets/94d51231-5e43-429b-ba13-12f55bd747c3


2. The video below presents the "drag and drop" feature completed from sprint 1. It can be seen that a defence unit must be selected before clicking on the grid to place a unit. The selected unit follows the cursor and indicates that a click on the grid would lead to a successful placement of the unit. The right-click functionality of removing troops has also been maintained.

https://github.com/user-attachments/assets/af181cbc-ec7c-4a47-9705-b5257a4a83a1


## Key Changes made for refactoring

The LevelGameArea class was refactored to improve maintainability, fix spawning logic issues, and streamline map loading by removing dependencies on outdated factory classes. The refactor also introduced improved wave preview functionality and enhanced unit tracking.

* Removed MapFactory and TerrainFactory dependencies – Map loading was refactored to directly load map textures and configurations from levels.json rather than relying on intermediary factory classes.

* Improved unit tracking – Fixed inconsistencies in how spawned units were tracked and removed within LevelGameArea, ensuring more accurate synchronisation between the game state and internal lists.

* Wave preview implementation – added a wave preview camera pan feature to show upcoming enemy waves. Included unit tests to verify camera movement and entity placement.

* Refactored structure and cleanup – Reorganised variable definitions and simplified constructors, removing redundant logic and unused imports to enhance code clarity.

* Hotbar improvements to seperate Units from Items




