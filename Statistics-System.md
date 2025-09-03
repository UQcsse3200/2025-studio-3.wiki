The Statistics system will involve keeping track of a player's various game statistics to be viewable by the player and in order to inform unlocking of `Achievements`.

# Key Components

* `Statistics` class: functionality for storing and updating statistics as the game progresses.
* `StatisticsDisplay` class: UI component that renders a table of player Statistics on screen.
* `StatisticsScreen` class: [Game Screen](Game-Screens) containing the player's `Statistics`.
* Statistics button and listener implemented within `ProfileDisplay` and `ProfileDisplayActions`

# Design

The current Statistics Screen design is based off the base Settings Screen:

<img width="633" height="418" alt="Settings Screen" src="https://github.com/user-attachments/assets/72f3406a-5f8b-451f-88ea-cf169ecfbde1" />

# Implementation

* `Statistics` is initialised in the `Profile` class upon creation of new user.
* `Statistics` are updated as the player progresses through the game:
    * `kills` is to be updated each time a player kills an `Enemy Robot` in-level
    * `shotsFired` is to be updated each time each player's `Defence` entity shoots in-level
    * `levelsPassed` is to be updated each level a player successfully completes
    * `numDefencesUnlocked` is to be updated each time a player receives access to a new `Defence`
    * `totalCoinsEarned` is to be updated each time a player earns coins in the game (at the same time the coins are added to the `Wallet`)
* `Statistics` are utilised by the `Achievements` class to inform various achievements a player can complete (which in turn grant `skillsPoints` to the player to unlock `Skills`).
* `Statistics` are viewable on the `StatisticsScreen` by the player which is accessible via the `ProfileScreen`.

# Usage

* `Statistics` can be updated as follows:
    * `kills` can be updated with `setKills(int kills)` or increased by 1 with `increaseKills()`
    * `shotsFired` can be updated with `setShotsFired(int shotsFired)` or increased by 1 with `increaseShotsFired()`
    * `levelsPassed` can be updated with `setLevelsPassed(int levelsPassed)` or increased by 1 with `increaseLevelsPassed()`
    * `numDefencesUnlocked` can be updated with `setNumDefencesUnlocked(int numDefencesUnlocked)`, increased by 1 with `increaseNumDefencesUnlocked()`, or increased by a set number with `increaseNumDefencesUnlockedBySpecific(int extraDefences)`
    * `totalCoinsEarned` can be updated with `setTotalCoinsEarned(int totalCoinsEarned)`, increased by 1 with `increaseTotalCoinsEarned()`, or increased by a set number with `increaseTotalCoinsEarnedBySpecific(int extraCoins)`
* `StatisticsScreen` can be implemented from another screen via a button as follows:

    * After creating a 'Statistics' button in your screen display class, add a listener:
    ```
        [statisticsBtn].addListener(
            new ChangeListener() {
            @Override
              public void changed(ChangeEvent changeEvent, Actor actor) {
              logger.debug("Statistics button clicked");
              entity.getEvents().trigger("statistics");
            }
        });
    ```
    * In your screen actions class, add the listener in your create() function:
    ```
        entity.getEvents().addListener("statistics", this::onStatistics);
    ```
    * In the same class add a method to switch the screen to the StatisticsScreen:
    ```
        private void onStatistics() {
            logger.info("Launching statistics screen");
            game.setScreen(GdxGame.ScreenType.STATISTICS);
        }
    ```

# Testing

See [Statistics System Test Plan](Statistics-System-Test-Plan)

# UML Diagrams

<img width="569" height="800" alt="CleanShot 2025-09-02 at 21 56 18" src="https://github.com/user-attachments/assets/a970d143-53af-4509-84bc-73c25fb32bcc" />