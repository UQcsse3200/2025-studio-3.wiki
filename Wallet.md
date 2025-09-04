The Wallet class keeps track of a player's coins and skills points. This allows a player to collect and spend coins and skills points which allow purchase of `Shop Items` and unlocking of `Skills` to use in-level.

# Key Components

* `Wallet` class: functionality for storing and updating coins and skills points as the game progresses and the player purchases `Items` or unlocks `Skills`.
* `HudDisplay` class: functionality for displaying the coins on the `MainGameScreen` (with `Profile` button).

# Implementation

* `Wallet` is initialised in the `Profile` class upon creation of new user.
* `Wallet` fields are updated as the player progresses through the game:
    * `coins` is updated when a player collects coins in-level (such as when an `Enemy` is killed), and when coins are spent in the `Shop` to purchase `Shop Items`
    * `skillsPoints` is updated when a player unlocks an `Achievement` (which grants the player skillsPoints), and when skillsPoints are spent to unlock `Skills` in the `SkillTree`
* `Wallet` fields are utilised by the `Shop` class to facilitate the purchasing of `Shop Items` and by the `Skill Tree` class to facilitate the unlocking of `Skills`.
* `Wallet` fields are displayed on the `SkillTreeScreen` and `ShopScreen`, as well as `MainGameScreen` with the Profile button (via `HudDisplay`). Each class calls `Wallet` update methods to update the relevant `Wallet` field as needed, as well as implement calls to refresh the text displayed.

# Usage

* `Wallet` can be updated as follows:
    * `coins` can be updated with `setCoins(int coins)`, increased by a set amount with `addCoins(int coins)`, or reduced by a set amount to purchase a `Shop Item` by `purchaseShopItem(int itemCost)`
    * `skillsPoints` can be updated with `setSkillsPoints(int skillsPoints)`, increased by a set amount with `addSkillsPoints(int skillsPoints)`, or reduced by a set amount to unlock a `Skill` by `unlockSkill(int skillCost)`

# Testing

See [Wallet Test Plan](Wallet-Test-Plan)

# UML Diagram

<img width="743" height="641" alt="Wallet" src="https://github.com/user-attachments/assets/ad899a82-c00c-4dee-a084-4bf2c5935929" />

