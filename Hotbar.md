# Introduction
The hotbar is located at the top middle of the game screen and shows the placeable units and useable items. When an item is used it will be removed from the hotbar and the images will be reformatted so no gaps are present.

# Assets
Hotbar image:

<img width="945" height="175" alt="hotbar" src="https://github.com/user-attachments/assets/cc762bdf-b66c-4ccd-b0b5-4b304446e975" />

Hotbar extension down arror image:

<img width="102" height="60" alt="down_arrow_hotbar" src="https://github.com/user-attachments/assets/93e5e34f-663e-4992-98d0-7b0ce562fa49" />


# Usage
To use the hotbar properly the items and units that are wanted to be displayed on the hotbar should be put in the unitList and itemList in the levelgamearea, which consists of the key being the image path for the item or unit and the value being the supplier of the unit or item.

unitList and itemList are hashmaps that have the type Map<String, Supplier<Entity>>, using .put(imagePathString, entitySupplier) will add that unit or item to the hotbar.

# Future Changes
* Increasing hotbar slots as currently only 6 items and units can fit into the hotbar slots (which works for sprint two but will need to be improved in the future)
* A separate hotbar for items that is collapsible into the unit hotbar so that more units and items can be displayed without extra screen clutter 

# Testing
The videos below show the hotbar working correctly with different resolutions for the following:
* removing an item after use
* correctly reformat the hotbar slot images
* being the correct size depending on the resolution
* having the correct hitbox/interaction with the images in the hotbar slots based on resolution
* deploying the unit or item at the correct position

Fullscreen game test:

https://github.com/user-attachments/assets/0ea4a5a7-88d9-4cfb-9fb4-9c76667417e1

Windowed game test:

https://github.com/user-attachments/assets/86d61979-d07b-4e03-9b35-5e48d903aabe


The video below shows the updated hotbar working with the following additions:
* Message under hotbar to display when the user has insufficient scrap
* Scrap cost for each defence and generator in each their respective slot

Hotbar with updated features displayed test:

https://github.com/user-attachments/assets/eba3798a-b58c-40b0-aedc-a8edb867ac6b





