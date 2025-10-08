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

By adding configuration to levels.json, three new maps have been introduced to make levels match where they are on the world map.


Map for Levels with Grass:

<img width="600" alt="level_map_grass" src="https://github.com/user-attachments/assets/d191f4d2-3c1c-45eb-8c05-761fc9cb9cff" />

Map for Levels with Town:

<img width="600" alt="level_map_town" src="https://github.com/user-attachments/assets/cf6a2233-1aab-438a-a2d9-7e185e84965c" />

Map for Final Level:

<img width="600" alt="level_map_final" src="https://github.com/user-attachments/assets/c5f1ab16-a4d9-40a6-8087-18bd7b25d5e4" />





2. The video below presents the "drag and drop" feature completed from sprint 1. It can be seen that a defence unit must be selected before clicking on the grid to place a unit. The selected unit follows the cursor and indicates that a click on the grid would lead to a successful placement of the unit. Right click functionality of removing troops has also been maintained.

https://github.com/user-attachments/assets/af181cbc-ec7c-4a47-9705-b5257a4a83a1








