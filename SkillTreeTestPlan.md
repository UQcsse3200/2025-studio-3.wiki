# Skill Tree System Test Plan

## Test Objectives
- Ensure skills are stored in the array correctly
- Ensure get method retrieves the required skill with correct attributes and returns null if skill does not exist
- Ensure skills can be added from array
- Ensure list of unlocked skills initiates as an empty array 
- Ensure constructor method instantiates `Skill` correctly
- Ensure all get methods in `Skill` class function as expected 
- Ensure locked skill icon changes to static image of the unlocked icon when button is pressed
- Ensure number of skill points decreases when skill is unlocked

## Method

Junit tests were implemented in the test classes `SkillTest` and `SkillSetTest` to assess the functionality of the `Skill` and `Skillset` classes respectively. The screen display for the skill tree was tested visually.

### `SkillTest`
- `setUp()` - initialises two `Skill` objects for testing
- `testConstructorsAndGetters()` - Verify that the constructor correctly assigns the name, statType, percentage, and cost for each Skill object via getMethods
### `SkillSetTest`
- `testGetSkill()` - Verify that the static list of all predefined skills stores the skills correctly
- `testAddSkill()` - Confirm that a skill is successfully added to the list and that the unlockedSkills list is initially empty
- `testGetSkill_returnsNull()` - Ensures when skill does not exist `getSkill(name)` returns null
- `testUnlockedSkills()` - Ensures that unlocked skills are instance-specific

### `SkillTreeScreen` 
The process for testing the functionality of the display of the skill tree was visual and followed the below steps:
- Checked if background image loaded correctly 
- Checked if "Exit" button loaded from existing components was functional
- Checked to see if image buttons were positioned in alignment with existing nodes of the root system
- Checked to see if buttons turned to images of unlocked skills when clicked
- Checked if insufficient funds would stop the skill from unlocking 
- Added Skill Point counter and checked to see if unlocking skills would decrease counter accordingly

Final check in video below.

https://github.com/user-attachments/assets/da967290-71bd-4076-97b4-ca7437814856


Example of visual testing conducted after fixing bug that occurred where a skill button would display over the settings/menu:

![Before](https://github.com/user-attachments/assets/02e976f8-4943-4cd6-836e-9327d6ff1b6a)
![After](https://github.com/user-attachments/assets/3105d64c-32be-4d4c-a316-226318eadf83)