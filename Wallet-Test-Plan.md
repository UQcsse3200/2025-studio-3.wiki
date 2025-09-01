# Test Objectives

* Ensure the constructors initialise the `Wallet` class instance correctly.
* Ensure the getter and setter methods update each `Wallet` field correctly.

# Method

* To test the `Wallet` class functionality, unit testing was implemented under the `WalletTest` class which tested each field's getter and setter methods, for each constructor (default constructor and constructor allowing variable input for initialisation).
    * The following tests included initialisation with the default constructor: `testDefaultWalletCoins()`, `testDefaultWalletSkillsPoints()`.
    * The following tests included initialisation with the variable input constructor: `testVariableWalletCoins()`, `testVariableWalletSkillsPoints()`.