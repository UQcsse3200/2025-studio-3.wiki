# Introduction

The LevelCompletedWindow is a UI component responsible for displaying a completion popup when the player successfully finishes a level. It provides immediate visual feedback to the player and options for continuing gameplay. When the popup appears it congratulates the player for completing the level and then request E to be pressed. This then triggers inter-level cutscenes before returning to the world map

The window remains hidden during normal gameplay and only becomes visible when the levelComplete event is triggered.
It is designed to integrate seamlessly with the game's event system and rendering pipeline

# Creating and Usage

To use the LevelCompletedWindow, attach it to a UI entity during screen setup:

```Java
Entity ui = new Entity();
ui.addComponent(new LevelCompletedWindow());
ui.create();
```
Once the entity is created, the component automatically registers itself to listen for the levelComplete event.

# Showing the Completion Window

The visibility of the window is controlled by triggering the event:

```Java
ui.getEvents().trigger("levelComplete");
```

When triggered:
- The component’s internal listener responds to the event.
- The window becomes visible on screen.
- Player options (e.g., “Next Level”, “Exit”) can be displayed depending on implementation.

Initially, the window remains hidden:
```Java
Window window = levelCompletedWindow.getWindow();
assertFalse(window.isVisible());
```

After the event is triggered, it appears:
```Java
ui.getEvents().trigger("levelComplete");
assertTrue(window.isVisible());
```

# Class UML Diagram

<img width="1168" height="1176" alt="image" src="https://github.com/user-attachments/assets/42431e2a-ebca-49ba-941b-422bfa252371" />

# Testing

## Unit Testing
Unit testing for this component is located in: core/src/test/com/csse3200/game/components/LevelCompletedWindow/LevelCompletedWindowTest.java

## Functionality Testing
Manual testing was performed by running the game and completing levels to verify:
- The “Level Completed” window appears at the correct time.
- The buttons and labels display correctly on screen.
- The window disappears or transitions when navigating back to the world map.
- No UI overlaps or persistence issues occur when starting a new level.



