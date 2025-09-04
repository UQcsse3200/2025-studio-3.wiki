# Test Objectives

* Ensure the constructors initialise the `Wallet` class instance correctly.
* Ensure the getter and setter methods update each `Wallet` field correctly.
* Ensure the coins and skills points displays are displayed and refreshed accordingly.

# Method

* To test the `Wallet` class functionality, unit testing was implemented under the `WalletTest` class which tested each field's getter and setter methods, for each constructor (default constructor and constructor allowing variable input for initialisation).
    * The following tests included initialisation with the default constructor: `testDefaultWalletCoins()`, `testDefaultWalletSkillsPoints()`.
    * The following tests included initialisation with the variable input constructor: `testVariableWalletCoins()`, `testVariableWalletSkillsPoints()`.
* To test the `Wallet` display functionality (ie skills points in `SkillTreeScreen`, coins in `MainGameScreen` through the `HudDisplay`, and coins in the `ShopScreen`), visual testing was used to ensure the numbers reduced upon unlocking a `Skill` or purchasing an `Item`. Further, to test the coins were updating in the `HudDisplay` prior to access to the enemy team's dropping coins code, to simulate the dropping of a coin (ie coins being collected), an extra line of code was temporarily added to execute upon movement key clicks to increase the coins (`Persistence.profile().wallet().addCoins(2)`), then visual testing confirmed the coins updated and displayed in the `HudDisplay` upon each click.