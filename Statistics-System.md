The Statistics system will involve keeping track of a user's various game statistics to be viewable by the user and in order to inform unlocking of `Achievements`.

# Key Components

* `Statistics`: functionality for storing and updating statistics as the game progresses.
* `StatisticsDisplay`: UI component that renders a table of player Statistics on screen.
* `StatisticsScreen`: [Game Screen](Game-Screens) containing the player's Statistics.

# Design

The current Statistics Screen design is based off the base Settings Screen:

<img width="635" height="422" alt="Settings Screen" src="https://github.com/user-attachments/assets/405ed73e-8523-4192-ab40-a56768e86222" />

# Implementation

* `Statistics` is initialised in the `Profile` class upon creation of new user.
* `Statistics` are updated as the player progresses through the game:
    * `kills` is updated each time a player kills an `Enemy Robot` in-level
    * `shotsFired` is updated each time each player's `Defence` entity shoots in-level
    * `levelsPassed` is updated each level a player successfully completes
    * `numDefencesUnlocked` is to be updated each time a player receives access to a new `Defence`
    * `totalCoinsEarned` is to be updated each time a player earns coins in the game (this updating is not handled in the Wallet directly as 
* `Statistics` are utilised by the `Achievements` class to inform various achievements a player can complete (which in turn grant `skillsPoints` to the player to unlock `Skills`)

# Testing
cannot be updated while on screen

# UML Diagrams