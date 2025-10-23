## Overview
This feature focused on refining the existing cutscene system and introducing a complete end credits sequence to close the gameplay experience.  
The goal was to ensure that all cutscenes across levels were consistent in visual style, properly triggered, and clearly communicated the story progression.  
Additionally, a new credits system was implemented to acknowledge all contributors once the final level is completed.



## Objectives
- Polish and standardize all cutscenes across levels.  
- Ensure each cutscene is correctly triggered after its corresponding level.  
- Improve narrative clarity and pacing through better timing and visual flow.  
- Design and implement an automated **End Credits** sequence.  
- Review and resolve minor code issues (“code smells”) related to cutscene handling.


## Implementation Details

### Cutscene Polish
All cutscenes were reviewed for timing, transitions, and visual consistency.  
Small issues from earlier sprints were fixed, such as:
- Backgrounds not matching the scene tone or lighting.
- Character poses misaligned or inconsistent between beats.
- Dialogue timing overlapping or skipping when fast-advanced.

#### Tasks
1. Reviewed and adjusted scene transitions between levels.  
2. Updated cutscene data files for consistent background and dialogue pacing.  
3. Tested playback and fixed visual timing issues.  
4. Coordinated integration with other teams to ensure correct trigger points after level completion.  
5. Updated documentation to reflect final cutscene flow.



### End Credits
An automated end credits sequence was created to play once the final level is completed.  
This sequence displays all project contributors and ensures a clean transition back to the main menu.

#### Tasks
1. Designed the visual layout for the credits screen (scrolling text with background).  
2. Implemented transition logic to play credits after the final cutscene.  
3. Tested credits sequence for timing, readability, and looping behavior.  
4. Adjusted styling to match overall game aesthetic.  
5. Verified asset placement and corrected scaling issues.



## Code Quality & Refactoring
Minor refactoring was done to improve readability and maintainability of the cutscene codebase:
- Removed redundant methods related to background switching.
- Renamed variables and functions for consistency.
- Cleaned up unused imports and improved comments.
- Verified schema compatibility for all JSON cutscene files.



## Testing
Testing involved playing through all cutscenes in sequence:
- Confirmed transitions trigger correctly after each level.  
- Checked for missing backgrounds or broken dialogue references.  
- Verified end credits play automatically at the game’s conclusion.  
- Ensured no freezing or looping issues occurred during playback.

