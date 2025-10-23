# Introduction
The tutorial system serves as interactive guides to assist players in learning game mechanics. 
The tutorials are designed to be non-intrusive, allowing players to progress at their own pace or skip entirely if desired. They use visual overlays and components, and progressive messages to teach players without overwhelming them.

# Key Components
The tutorial system consists of two classes that deliver tutorials in different game contexts:
### LevelMapTutorial
A step-by-step tutorial for the Level Map screen that introduces core gameplay mechanics
### WorldMapTutorial
An interactive tutorial for the World Map screen that teaches basic controls and navigation

# Implementation 
### LevelMapTutorial
An instance of `LevelMapTutorial` is created in the `create()` method when the `currentLevelKey == "levelOne"`. 

Predefined tutorial messages for Level 1 is stored in a `String[]`. 

When a player enters Level 1, the tutorial is displayed. It shows a dialog box with instructional messages. The messages progress when the player presses the `CONTINUE` button. The tutorial can also be skipped by clicking a `SKIP` button.

**Note: This tutorial is only played once per profile!**


### WorldMapTutorial
In the `constructEntity(Stage stage)` method in `WorldMapScreen`, an instance of `WorldMapTutorial` is constructed. 

When the player initially enters the world map screen, the tutorial box is displayed. The box displays steps progressively, and move to the next message when triggered through keypresses or the `CONTINUE` button. The instructions follow this sequence of messages (1. W/A/S/D to move, 2. E to interact, 3. Q/K to zoom). There is also a button to skip the tutorial that will immediately remove the tutorial box and skip the messages.

After the tutorial is completed, the tutorial box is removed and the player can resume playing the game. 

**Note: This tutorial is only played once per profile!**

# Usage 
### LevelMapTutorial 
If the Level 1 tutorial messages are to be changed, the `String[] tutorialMessages` can be edited to add or remove messages. 

### WorldMapTutorial 
If the world map tutorial messages are to be changed, the tutorial message labels that are created in the `create()` function in `WorldMapTutorial` can be modified. 

# Testing 
To test the tutorial display and functionality, visual testing on both the Level Map and World Map tutorials were conducted. This included testing in both fullscreen and windowed display, and ensuring all buttons and keypresses work as intended and UI components were integrated seamlessly into the game UI. 

### LevelMapTutorial 

https://github.com/user-attachments/assets/9d7b7733-6485-4389-b7db-d0c9df746389



### WorldMapTutorial

https://github.com/user-attachments/assets/165a13b7-eeb8-4899-983a-e22c3237224b




**Further Note: The reasoning for the tutorial playing more than once per profile in the videos is because the game was NOT saved. Once the game has been saved, the tutorials will no longer play upon entering the game and level.**


# UML Diagram
<img width="1168" height="1199" alt="image" src="https://github.com/user-attachments/assets/d41e2392-a39e-4539-87a2-f8cae54e87dd" />

