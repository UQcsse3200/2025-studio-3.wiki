# Introduction
The hotbar is located at the top middle of the game screen and shows the placeable units and useable items. When an item is used it will be removed from the hotbar and the images will be reformatted so no gaps are present.

# Assets
Hotbar image:

<img width="945" height="175" alt="hotbar" src="https://github.com/user-attachments/assets/cc762bdf-b66c-4ccd-b0b5-4b304446e975" />


# Usage
To use the hotbar properly the items and units that are wanted to be displayed on the hotbar should be put in the unitList and itemList in the levelgamearea, which consists of the key being the image path for the item or unit and the value being the supplier of the unit or item.

unitList and itemList are hashmaps that have the type Map<String, Supplier<Entity>>, using .put(imagePathString, entitySupplier) will add that unit or item to the hotbar.

# Future Changes
* Increasing hotbar slots as currently only 6 items and units can fit into the hotbar slots (which works for sprint two but will need to be improved in the future)
* A separate hotbar for items that is collapsible into the unit hotbar so that more units and items can be displayed without extra screen clutter 

# Testing
The videos below show the hotbar working correctly with different resolutions for the following:
* remove an item when used
* correctly reformat the hotbar slot images
* be the correct size depending on the resolution
* have the correct hitbox/interaction with the images in the hotbar slots based on resolution

Fullscreen game:

https://github.com/user-attachments/assets/976354fd-b662-41ed-91ad-306a649e578f

Windowed game:

https://github.com/user-attachments/assets/b86e8225-8697-4e81-ab49-f0c4dac3b80b






