# Test Objectives

* Ensure the constructors initialise the `Statistics` class instance correctly.
* Ensure the getter and setter methods update each statistic correctly.
* Ensure the `StatisticsScreen` opens correctly (following 'Statistics' button press) and exits correctly (following 'Exit' button press).
* Ensure the `StatisticsScreen` displays the correct statistics.

# Method

* To test the `Statistics` class functionality, unit testing was implemented under `StatisticsTest` which tested each field's getter and setter methods, for each constructor (default constructor and constructor allowing variable input for initialisation).
    * The following tests included initialisation with the default constructor: `testDefaultStatisticsKills()`, `testDefaultStatisticsShots()`, `testDefaultStatisticsLevels()`, `testDefaultStatisticsDefences()`, `testDefaultStatisticsCoins()`.
    * The following tests included initialisation with the variable input constructor: `testVariableStatisticsKills()`, `testVariableStatisticsShots()`, `testVariableStatisticsLevels()`, `testVariableStatisticsDefences()`, `testVariableStatisticsCoins()`.
* To test the Statistics Screen and Statistics Display functionality, visual testing was implemented.
    * While the `StatisticsScreen` was being implemented initially, it was made accessible via a button on the `MainMenuScreen`. Visual testing was used to check the 'Statistics' button on the `MainMenuScreen` changed the screen to the `StatisticsScreen` and that the screen was resizing effectively. Further, visual testing was used to check the `StatisticsDisplay` functionality by checking both the layout being displayed, that the statistics displayed matched the current statistics (by simulating different statistics in the `StatisticsDisplay` table), and that the 'Exit' button changed the screen back to the `MainMenuScreen`. For example, the screen functionality can be seen as follows:

![Settings Screen Recording - From Main Menu](https://github.com/user-attachments/assets/b7b1befe-bf70-495d-bca3-e425f84fadd7)

    * The same visual testing strategy was implemented following changing `StatisticsScreen` to be accessible via the `ProfileScreen`.
