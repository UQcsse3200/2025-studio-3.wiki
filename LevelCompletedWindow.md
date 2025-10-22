# Introduction

The LevelCompletedWindow is a UI component responsible for displaying a completion popup when the player successfully finishes a level. It provides immediate visual feedback to the player. When the popup appears it congratulates the player for completing the level and then request E to be pressed. This then triggers inter-level cutscenes before returning to the world map (potentially to be implemented still).

The window remains hidden during normal gameplay and only becomes visible when the levelComplete event is triggered.
It is designed to integrate seamlessly with the game's event system and rendering pipeline

# Creating and Usage

When creating the UI componenet, a String parameter called levelKey is required. This level key is passed to the component by the level game area and refers to a string representation of the current level being played. To use the LevelCompletedWindow, attach it to a UI entity during screen setup:

```Java
Entity ui = new Entity();
ui.addComponent(new LevelCompletedWindow(levelKey));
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

# Updating the Current Level

In addition to showing the player that the level has been completed, the update method changes the current main game screen back to the world map screen. In this process, the current level of the profile is updated to the following level. This process is handled by the profileService retrieved through the ServiceLocator:

```Java
ProfileService profileService = ServiceLocator.getProfileService();
```

The profile's current level is checked against the level key passed in the constructor of the level completed window. Profile's current level refers to the latest unlocked level and the level key refers to the level that is currently being played. The check is completed with the following call:

```Java
// Compare profile's current level with level key
profileService.getProfile().getCurrentLevel().equals(this.levelKey);
// If the check is true, update level method handles the level updating with the call
profileService.getProfile().setCurrentLevel(nextLevel);
```

# Class UML Diagram

<img width="600" height="400" alt="Level Completed Window UML" src="https://github.com/user-attachments/assets/47e3cb1a-b0c9-482a-a171-510f908510ec" />

# Testing

## Unit Testing

Unit testing for this component is located in: core/src/test/com/csse3200/game/components/LevelCompletedWindow/LevelCompletedWindowTest.java

## Functionality Testing
Manual testing was performed by running the game and completing levels to verify:
- The “Level Completed” window appears at the correct time.
- The buttons and labels display correctly on screen.
- The window disappears or transitions when navigating back to the world map.
- No UI overlaps or persistence issues occur when starting a new level.
- Once current level is exited, level 2 node is unlocked (refer to video below)
- Player is able to enter level 2 and play it (refer to video below)
- Level 1 is still available when completed,
- From the main menu, when the same profile is loaded, progress is stored and level 2 is still available.

# Bug Fix Testing

Following the fix for a bug that caused the game to allow the player to complete any given level multiple times to keep unlocking levels (e.g level 1 could be repeatedly completed until every level was unlocked/game was finished), additional functional testing was conducted specifically for the bug fix.
- Check that level complete behaviour is maintained before the fix (message still pops up, player is still taken to the world map etc)
- After completing any given number of levels while repeating the same level and completed levels are replayed, the next level should only be unlocked if the last level completed was the current highest playable level.

Videos below present the tests being run by repeating level 1 to check if level 3 is unlocked

Level 1 repeat to check for level 3 unlock:

https://github.com/user-attachments/assets/4d641659-e985-404a-9b65-67b2193ddce1

Level 2 is completed to unlock level 3:

https://github.com/user-attachments/assets/cc58ab0e-612f-417d-94be-ead5aabae30c

Manual Testing Video:
The below video presents level 1 being completed, the user pressing e to be taken back to the world map and the level 2 node now being unlocked:

https://github.com/user-attachments/assets/d7ee4979-dd02-4e13-b641-a99a6167d04d