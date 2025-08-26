The game will involve keeping track of a user's statistics to be viewable by the user and in order to inform unlocking of `Achievements`.

# Key Components

* `Statistics`: functionality for storing and updating statistics as the game progresses.
* `StatisticsDisplay`:

# Design

See Statistics Screen documentation.

# Implementation

* `Statistics` is initialised in the `Profile` class upon creation of new user.
* `Statistics` are updated as the player progresses through the game:
    * `kills` is updated each time a player kills an `Enemy Robot` in-level
    * `shotsFired` is updated each time each player's `Defence` entity shoots in-level
    * `levelsPassed` is updated each level a player successfully completes
    * `numDefencesUnlocked` is updated each time a player receives access to a new `Defence`
* `Statistics` are utilised by the `Achievements` class to inform various achievements a player can complete (which in turn grant `skillsPoints` to the player to unlock `Skills`)

# Testing

# UML Diagrams