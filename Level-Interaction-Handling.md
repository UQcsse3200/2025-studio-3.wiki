To extend the Cuphead-style menu system, an interaction handler has been implemented to manage what happens when a player chooses to interact with a level popup. This allows levels to be locked or unlocked and provides a consistent entry point into the game screens.

## LevelInteractionHandler

The LevelInteractionHandler class has been implemented to manage functionality and interaction handling when the popup window is displayed. It is called from inside LevelPopupDisplay.update() when the player presses E to attempt entering a level.

This class uses the ServiceLocator to access the MenuSpriteService. It checks whether the level is locked or unlocked:

If locked, a message is displayed (e.g., “This level is locked!”).

If unlocked, the level’s enter() method is called to begin the game.

## Usage

Example of how it integrates with LevelPopupDisplay:

<img width="466" height="152" alt="image" src="https://github.com/user-attachments/assets/73e0c784-a0fa-40af-b973-420677b468b4" />

This ensures the logic for interacting with levels is separated from the UI display, following clean design practices.

## Dependencies

* **LevelPopupDisplay**: Handles the visual popup and collision detection.

* **MenuSpriteService**: Provides access to registered level sprite data.

* **ServiceLocator**: Supplies the global instance of MenuSpriteService.

## Behaviour Summary

**Q key**: Closes the popup.

**E key**: Calls 
<img width="316" height="17" alt="image" src="https://github.com/user-attachments/assets/a66ccf37-fcee-47fa-a7cd-40bff9344fd0" />


* If locked → popup shows locked message.

* If unlocked → level is entered.

## UML Diagram

<img width="401" height="296" alt="image" src="https://github.com/user-attachments/assets/e21ba72a-5d76-4d4d-8abc-918c836048c1" />




