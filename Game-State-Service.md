## Overview

The GameStateService coordinates and manages global game pausing behaviour across the system.
It centralises control of the game’s frozen state, ensuring that all gameplay logic, animations, timers, and interactions correctly pause and resume under a unified mechanism.


## Feature

* Freeze Coordination – Tracks multiple reasons for pausing gameplay using the FreezeReason enum. The game only unfreezes when all reasons have been cleared.
* Time Control – Caches and restores the current time scale of the GameTime object to ensure smooth resume behaviour.
* Timer Management – Pauses the LibGDX Timer when the game is frozen and resumes it afterward.
* Placement Locking – Provides independent control for locking player actions such as unit or building placement.
* Listener Notifications – Notifies all registered FreezeListeners whenever the frozen state changes (from running to frozen or vice versa).

## Usage

Pausing the Game. Stops the Timer. Freezes GameTime (sets time scale to 0). Notifies all listeners that the game is frozen

````
ServiceLocator.getGameStateService().addFreezeReason(FreezeReason.USER_PAUSE);
````



Resuming the Game

If no other freeze reasons remain, restores the previous time scale. Restarts the Timer. Notifies listeners that the game has resumed

````
ServiceLocator.getGameStateService().removeFreezeReason(FreezeReason.USER_PAUSE);
````


Other systems can register a FreezeListener to respond to pause/resume events:

````
gameStateService.registerFreezeListener(frozen -> {
    if (frozen) {
        System.out.println("Game paused!");
    } else {
        System.out.println("Game resumed!");
    }
});
````

## UML Diagram

The diagram below is a UML class diagram reflecting the classes implemented for the game state service. Note that the FreezeListener interface is utilised as a functional interface for the GameStateServiceClass.

<img width="1066" height="842" alt="GameStateService" src="https://github.com/user-attachments/assets/1868a928-f93c-4bbf-b7e3-11328689f4a7" />

