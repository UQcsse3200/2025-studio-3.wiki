# Introduction
The hotbar is located at the top middle of the game screen and consists of two rows, which displays the placeable units and useable items. Units are displayed in the top row and items are displayed in the second row which is collapsible, additionally, when an item is used it will be removed from the hotbar and the images will be reformatted so no gaps are present.

# Assets
Hotbar image:

<img width="1530" height="100" alt="9 slot hotbar" src="https://github.com/user-attachments/assets/a2cf48b2-97db-46ef-9cea-32b167fbf218" />

Hotbar extension down arror image:

<img width="170" height="85" alt="up_down_arrow" src="https://github.com/user-attachments/assets/5fd6045e-6aa0-4c79-b890-01e5d1f1cb97" />


# Usage
To use the hotbar properly the items and units that are wanted to be displayed on the hotbar should be put in the unitList and itemList in the [LevelGameArea](../wiki/Level-Game-Area), which consists of the key being the image path for the item or unit and the value being the supplier of the unit or item.

unitList and itemList are hashmaps that have the type Map<String, Supplier<Entity>>, to manually put a item or unit the following can be used in [LevelGameArea](../wiki/Level-Game-Area):

``` Java
    itemList.put(imagePathString, entitySupplier)
    // example
    itemList.put("images/entities/items/grenade.png", ItemFactory::createGrenade);
```

Otherwise, the items and units are automatically added to the lists via two functions populateUnitList which takes profile and a config services and populateItemList which takes a inventory and config service, when the [LevelGameArea](../wiki/Level-Game-Area) is created.

``` Java
    // Done in displayUI() of LeveLGameArea

    Profile profile = ServiceLocator.getProfileService().getProfile();
    ConfigService configService = ServiceLocator.getConfigService();

    populateUnitList(profile, configService);
    populateItemList(profile.getInventory(), configService);
```

# Class Diagram

<img width="600" height="470" alt="Hotbar Display UML" src="https://github.com/user-attachments/assets/d6dfe4af-ffec-4f3a-802d-34147b8d1f8e" />

# Testing
The videos below show the hotbar working correctly with different resolutions for the following:
* removing an item after use
* correctly reformat the hotbar slot images
* being the correct size depending on the resolution
* having the correct hitbox/interaction with the images in the hotbar slots based on resolution
* deploying the unit or item at the correct position
* Extended hotbar being collapsed and expanded
* Items being access from both rows of hotbar
* The item hotbar collapsing correctly

Fullscreen game test:

https://github.com/user-attachments/assets/6b469f97-0600-4d98-8f3f-cd0af225aad7

Windowed game test:

https://github.com/user-attachments/assets/7a76f58b-06b2-400d-b185-7647653856b5

The video below shows the hotbar working with the following additions:
* Message under hotbar to display when the user has insufficient scrap
* Scrap cost for each defence and generator in each their respective slot

Hotbar with above features (video currently outdated):

https://github.com/user-attachments/assets/eba3798a-b58c-40b0-aedc-a8edb867ac6b





