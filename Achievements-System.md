# Achievements
Achievements are in-game set goals and are unlocked when the player has reached set goals. Mainly used to check with 'Statistics' to unlock an achievement.

# Key components
* `Achievement`: Functionality for storing information and unlocking achievements.
* `AchievementManager`: Functionality for storing all achievements and for checking 'Statistics'.
* `AchievementPopup`: Functionality for a small popup window to appear when an achievement has been unlocked.
* `AchievementsScreen`: [Game Screen](Game-Screens) containing the player's Achievements.

# Design
The current AchievementsScreen is based off the Settings Screen:

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/443fc041-0878-4faf-9818-8a0bdff280aa" />


The color of the text of the achievement indicates that:
* Green (unlocked)
* Red (locked)

Upon clicking each achievement, more information about the achievement will be provided.
<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/31e0624a-d7fe-40a1-8aba-5d69e8b1bf0a" />

# Implementation
* Achievements are initialised as locked in the `Profile` class upon creation of a new user.
* Achievements are unlocked as the player progresses through the game, after meeting specified goals through `Statistics`.
* Each `Achievement` has the following:
 1. Name (Name of the achievement)
 2. Description (Description of the achievement)
 3. skillPoint (Amount of skillPoint the achievement will give)

# Testing
See [Achievements System Test Plan](Achievements-System-Test-plan)

# UML Diagram
<img width="1536" height="1024" alt="ggs" src="https://github.com/user-attachments/assets/93da2a13-dde5-4dd5-93fb-8786788c6ebf" />


