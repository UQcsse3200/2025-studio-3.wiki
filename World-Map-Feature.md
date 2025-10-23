# Overview
The World Map is an interactive screen where players can move a placeholder character, approach level nodes, and interact with them. It connects directly from the Main Menu, giving players access to levels in a more visual way.

***
# Features Implemented
* World Map Screen

    * Displays background world map image.

    * Places level nodes (green = unlocked, red = locked).

    * Player placeholder/character can move with WASD keys.

    * Interaction prompt shows when approaching a node (Press E to <Level>).

         * Pressing E either:

         * Logs “Loading level” if unlocked.

         * Logs lock reason if locked.

    * If a user presses E on a node then attempts to move to another node while 'enter screen' is visible and then press continue. 
       An error window will pop up.  

* Integration

    * “World Map” button added to Main Menu.

    * GdxGame.java extended with WORLD_MAP screen type.

***


# Files Added / Modified

[WorldMapScreen.java](https://github.com/UQcsse3200/2025-studio-3/blame/main/source/core/src/main/com/csse3200/game/screens/WorldMapScreen.java)

* Core rendering and logic for the world map.

* Handles input (WASD), interaction prompt, and console messages.

[Node.java](https://github.com/UQcsse3200/2025-studio-3/blob/main/source/core/src/main/com/csse3200/game/screens/Node.java)

* Data model for level nodes.

* Stores position (as relative coordinates), lock state, and label.

[nodes.json](https://github.com/UQcsse3200/2025-studio-3/blob/main/source/core/src/main/com/csse3200/game/data/nodes.json)

* Defines the nodes shown on the map (id, label, px, py, locked/unlocked, lock reason).

[GdxGame.java](https://github.com/UQcsse3200/2025-studio-3/blame/main/source/core/src/main/com/csse3200/game/GdxGame.java)

* Added case for WORLD_MAP to load the new screen.

[MainMenuActions.java](https://github.com/UQcsse3200/2025-studio-3/blame/main/source/core/src/main/com/csse3200/game/components/mainmenu/MainMenuActions.java)

* Added listener for “World Map” button event.

[WorldMapPlayerComponent.java]
* Added functionality/code to fix bugs. Mainly in handleNodeInteraction()


***


# How It Works

**1. Main Menu → World Map**

   * User clicks “World Map” button in the Main Menu.

   * Game switches to WorldMapScreen.




**2. Navigating Map**

   * Player placeholder moves with WASD.

   * Approaching a node displays an interaction prompt.

**3. Level Interaction**

Press E:

If unlocked → logs loading message.

If locked → logs lock reason.


**4. Bug Fix**

Player presses E on an unlocked node.
'Enter Sceen' pops ups and player moves to another node.
Player presses continue -> "You are too far away from the node to enter it" error window pops ups.
Player presses ok and then can continue on with gameplay.

The game would also crash when a player tries to press continue while currently moving between nodes. This prevents that.
Note: This also prevents a player from being able to enter a locked node
***

# Testing

Since UI and rendering can’t be unit tested easily, testing was done through manual verification:

* World Map button transitions correctly from Main Menu.

* Nodes load with correct lock/unlock status from nodes.json.

* Player placeholder moves consistently across different screen resolutions (using relative coords).

* Interaction prompt appears when overlapping with a node.

* Pressing E logs the expected console message.

# Functionality Testing

1. Move to Level 1 node and press E -> Level loads correctly
2. Press E on unlocked node -> Move to locked node and press continue -> Error shown: "You are too far from the node to enter it."
3. Move off node during confirmation -> press Continue -> Error shown: "You are too far from the node to enter it."

Here is some visual example of it working:
<img width="2576" height="1000" alt="image" src="https://github.com/user-attachments/assets/eec4840c-327f-48dd-a1c5-6f40d208ce29" />
<img width="2524" height="1000" alt="image" src="https://github.com/user-attachments/assets/4e406798-18ff-431a-b504-d0f1c769c99f" />


Contribution by: Simar Wadhawan
Sprint 1 Goal: Achieved functional World Map with movement, locked/unlocked nodes, console messages, and integration with Main Menu.

Contribution by: Noah Trevena
Sprint 4: Made edits to this file after fixing 2 related bug issues