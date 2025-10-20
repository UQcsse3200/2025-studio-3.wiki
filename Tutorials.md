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

When a player enters Level 1, the game pauses and the tutorial is displayed. It shows a dialog box with instructional messages. The messages progress when the player presses the `NEXT` button. The message progress can also go backwards to a previous message when the player presses the `PREVIOUS` button. The tutorial can also be skipped by clicking a 'Skip Tutorial' button, and gameplay is automatically resumed. 

When the player is in the tutorial, the entire game is paused using the `ServiceLocator.getGameStateService()` which toggles a freeze to the game. This is then untoggled after the player finishes the tutorial.

**Note:** The tutorial will only play once per profile.


### WorldMapTutorial
In the `constructEntity(Stage stage)` method in `WorldMapScreen`, an instance of `WorldMapTutorial` is constructed. 

A 'Tutorial' button is displayed in the top-left corner of the world map. Clicking this button shows or hides the tutorial box. 

When the player initially enters the world map screen, the tutorial box is displayed. The box displays steps progressively, and move to the next message when triggered through keypresses that follow the tutorial instructions (1. W/A/S/D to move, 2. E to interact, 3. Q/K to zoom). 

After the tutorial is completed, the box fades away. Clicking the 'Tutorial' button again displays the tutorial box again, but with all instructions listed simultaneously instead of progressively. Toggling this button shows and hides the box. 

# Usage 
### LevelMapTutorial 
If the Level 1 tutorial messages are to be changed, the `String[] tutorialMessages` can be edited to add or remove messages. 

### WorldMapTutorial 
If the world map tutorial messages are to be changed, the tutorial message labels that are created in the `create()` function in `WorldMapTutorial` can be modified. 

# Testing 
To test the tutorial display and functionality, visual testing on both the Level Map and World Map tutorials were conducted. This included testing in both fullscreen and windowed display, and ensuring all buttons and keypresses work as intended and UI components were integrated seamlessly into the game UI. 

### LevelMapTutorial 

https://github.com/user-attachments/assets/e1926a6b-a94c-4c38-b53e-cda446fa1719

### WorldMapTutorial
https://github.com/UQcsse3200/2025-studio-3/blob/task/gameplay-tutorials/WorldMapTutorialTest.mp4