# Installation
### Option A: Downloading a Build

You can download the latest release of the game as a `.jar` file from the [Releases](https://github.com/UQcsse3200/2025-studio-3/releases).

### Option B: Building from Source

To build the game from source, follow these steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/UQcsse3200/2025-studio-1.git
2. Navigate to the project directory:
   ```bash
    cd 2025-studio-1
3. Build and run the project using Gradle:
   ```bash
    ./gradlew run
    ```

**Prerequisites:**
- Java Development Kit (JDK) 21 or higher
- Gradle (if not using the wrapper)

# How to Play
## Controls
### General
**LMB** <img width="23" height="31" alt="LMB" src="https://github.com/user-attachments/assets/d6e289b7-302a-42be-b26b-48bd5a386a60" /> for any clickable buttons on-screen

### World Map
<img width="84" height="64" alt="WASD" src="https://github.com/user-attachments/assets/e7d7e880-374b-4e71-8a23-ab5b2571e237" /> to move

<img width="28" height="32" alt="E" src="https://github.com/user-attachments/assets/accf62b6-4654-4d40-a4b3-9b807e120648" /> to interact (level select)

<img width="28" height="32" alt="X" src="https://github.com/user-attachments/assets/b4529d72-00da-4ebe-829d-34111e93b3e2" /> / <img width="28" height="32" alt="Z" src="https://github.com/user-attachments/assets/6fc4c247-63c4-49d0-b2e8-c611df51e606" /> to zoom the camera in/out

### In-level
**LMB** <img width="23" height="31" alt="LMB" src="https://github.com/user-attachments/assets/d6e289b7-302a-42be-b26b-48bd5a386a60" />
to select a defence unit in the hotbar

**RMB** <img width="23" height="31" alt="RMB" src="https://github.com/user-attachments/assets/4a5dbd5f-15e7-43f1-b18a-0d4262488703" />
to remove/sell a defence unit on the field.

<img width="40" height="32" alt="ESC" src="https://github.com/user-attachments/assets/61613507-b861-47b0-8679-d165e9ea9ca2" /> to open the pause menu (pause the game)

### Minigames
Lane Runner - <img width="28" height="32" alt="A" src="https://github.com/user-attachments/assets/d98debb3-1f93-4bde-abc4-a65bf38c32d4" /> / <img width="28" height="32" alt="D" src="https://github.com/user-attachments/assets/1c5cc2e9-d0c8-4f9b-a282-cb941b88ac22" /> to switch lanes
 - Survive for as long as possible from the falling bombs by switching lanes to avoid them!

Wall Pong - <img width="28" height="32" alt="A" src="https://github.com/user-attachments/assets/d98debb3-1f93-4bde-abc4-a65bf38c32d4" /> / <img width="28" height="32" alt="D" src="https://github.com/user-attachments/assets/1c5cc2e9-d0c8-4f9b-a282-cb941b88ac22" /> to move your paddle
 - Keep the ball above your paddle for as long as you can! You lose if the ball reaches the bottom of the screen.

## Other notes about how to play
Only entities in the same lane will hit each other. You are given a furnace which generates scrap for you to use to place down even more defences. The enemies come in waves, indicated in the top left area of the screen. Your army built a wall for you to protect yourself if any robots make it through your defences, but each section of the wall on each lane has it's own health. When it breaks, it will explode, dealing a lethal amount of damage on the same tile it was on, and knocking back any robots on the next two tiles away from it (to the right). Once it breaks though, it's gone for the rest of the level, so plan carefully!

# Features
- Multiple levels with increasing difficulty
- Skill tree to upgrade the general stats of your defences
- Slot machine level
- Power-ups and special items
- Arcade area with minigames
- Boss enemies & boss level