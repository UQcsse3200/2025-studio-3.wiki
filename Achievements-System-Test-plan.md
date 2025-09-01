# Test objectives
* Ensure the constructors initialise the `Achievement` class instance correctly.
* Ensure `AchievementManager` is able to store the achievements.
* Ensure the `AchievementsScreen` is able to retrieve and display all achievements from `AchievementManager` along with their individual cards (name, description, skillPoints) and state (unlocked/locked).
* Ensure the `AchievementsScreen` opens correctly (following 'Achievements' button press), closes each achievement card correctly and exits `AchievementsScreen` correctly (following 'Exit' button or 'ESC' press).
* Ensure there is a visual and sound popup whenever an achievement is unlocked in-game via `AchievementPopup`.

# Method
* To test that the Achievements were stored correctly in `AchievementManager`, visual testing was implemented.
    * I used the terminal logger to print out the number of achievements that are currently in `AchievementManager'
<img width="615" height="106" alt="image" src="https://github.com/user-attachments/assets/7608c357-db7c-4443-bf42-04d377018730" />

* To test the Achievements Screen and each individual Achievement card display functionality, visual testing was implemented.
    * While the `AchievementsScreen` was being implemented initially, it was made accessible via a button on the `MainMenuScreen`. Visual testing was used to check the 'Achievement' button on the `MainMenuScreen` changed the screen to the `AchievementsScreen` and that the screen was resizing effectively. Visual testing was also used to check the `AchievementsScreen` functionality by checking both the layout being displayed, and that the achievements displayed matched the names of the achievements in `AchievementManager` and their state (locked/unlocked), and that upon pressing 'ESC' or clicking the 'Exit' button, the screen will be changed the screen back to the `MainMenuScreen`. The screen functionality can be seen as follows:

https://github.com/user-attachments/assets/ad12d1fe-1971-4742-b656-00d8261c7f24



* To test the Achievement popup and unlocking in-game functionality, visual and sound testing was implemented.
    * I implemented a test in `MainGameScreen` that automatically unlocks the `100_COINS` achievement after being in the game level for 3 seconds.
    * A visual popup will appear in the middle top of the screen along with a sound when an achievement is unlocked.
    * the `100_COINS` achievement was locked before and is now unlocked after being in the game level for 3 seconds.
    * The Achievement popup functionality can be seen as follows:

https://github.com/user-attachments/assets/003768a7-b72b-4abf-b74f-ed7400e3428b

