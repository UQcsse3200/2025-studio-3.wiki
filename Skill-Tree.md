# Skill Tree

## Introduction
The skill tree stores all possible skills and tracks skills that players have unlocked. The required currency to unlock skills is "Skill Points". The number of available skill points is displayed on the top right along with coins. Skills can upgrade the base stat of a defence entity through increasing firing speed, damage, health, critical strike chance and scrap metal generation.

## Key Components
**`Skill` class:** An upgrade to a base state of an entity

**`SkillSet` class:** Stores unlocked skills and all available skills within arrays

**`SkillTreeButtons` class:** Creates the necessary buttons for the `SkillTreeScreen`, primarily the SkilltreeButtons components

**`SkillTreeActions` class:** Handles user interactions and creates click listeners for the respective buttons 

**`SkillTreeDisplay` class:** Responsible for rendering the interface, handling button effects, popups and error dialogues

**`SkillTreeScreen` class:** Game screen containing the Skill Tree display with navigation controls
## Visual Interface
The hierarchal skill setup is displayed visually as a town where the goal for the player is to upgrade through the different types of housing to reach the city. Buildings light up to indicate an unlocked status while dim buildings signify a locked state. 


<img width="1710" height="650" alt="Screenshot 2025-09-17 at 6 15 13 pm" src="https://github.com/user-attachments/assets/bd0a4942-7df6-4924-a840-6383c10bf8bf" />

## Implementation

Predefined skills are stored as a list within the SkillSet class and are initially defined a 'locked'. Skills have a cost associated with them depending on the level of upgrade and can be unlocked by players with skill points. Total skill points are displayed on the top right corner of the skill tree screen and are earned through unlocking achievements. Unlocked skills are stored in an array of type `Skill` and are added to the list by pressing the corresponding skill button on the tree. Skills can only be unlocked if previous levels of the same stat type have also been unlocked. For instance, the "expert attack" can only be attained once basic, intermediate and advanced attack skills have been obtained. 

## Usage
### Key Public Methods

#### `Skill` Methods

-**`Skill(String name, StatType statType, float percentage, int cost)`** : constructs a skill with the given name, stat type, bonus percentage, and cost

-**`getName()`** - returns the name of the skill

-**`getStatType()`** - returns the type of stat this skill modifies (HEALTH, ATTACK_DAMAGE, etc.)

-**`getCost()`** - returns the cost required to unlock the skill

-**`getPercentage()`** - returns the bonus percentage the skill provides

-**`getDescription()`** - returns a short description explaining functionality of `Skill`

### Example Usage
```Java
// Adding a new Skill
Skills.add(new Skill("Health Basic", Skill.StatType.HEALTH, 1.1f, 1));
```

Skills.add(new Skill("Health Basic", Skill.StatType.HEALTH, 1.1f, 1));

#### `SkillSet` Methods

-**`getSkills()`** - returns the static list of all predefined skills in the game

-**`addSkill(Skill skill)`** - adds a skill to the instance’s unlocked skills list

-**`removeSkill(Skill skill)`** - removes a skill from the unlocked skills list

-**`getUnlockedSkills()`** - returns the list of skills unlocked by this instance/player

-**`checkIfUnlocked(String name)`** - checks if a skill with the given name has been unlocked

-**`getSkill(String name)`** - searches for a skill by name in the static predefined list and returns the `Skill`

-**`getUpgradeValue(StatType type)`** - return the the  increase amount that the player 
has unlocked for the given stat

-**`getLevel(String skillName)`** - returns a number corresponding to the tier of skill unlocked. Use this to help determine if a `Skill` has the necessary prerequisite skills unlocked as well

-**`getCurrentLevel(StatType type)`** - returns integer representation of the skill tier unlocked for the type of stat

-**`isUnlockable(String skillName)`** - checks if all conditions of being unlocked are met eg. enough skill points & all prior skills of corresponding StatType are also unlocked

### Example Usage

```Java 
// Check if skill meets requirements to be unlocked and unlock if true
if (points >= cost && locked && skillSet.isUnlockable(skill.getName())) {
  skillSet.addSkill(skill);
  ServiceLocator.getProfileService().getProfile().getWallet().unlockSkill(cost);
}
```

### UML
```mermaid
classDiagram
    class Skill {
        - String name
        - StatType statType
        - int cost
        - float percentage

        + Skill()
        + Skill(String name, StatType statType, float percentage, int cost)
        + String getName()
        + StatType getStatType()
        + int getCost()
        + float getPercentage()
        + String getDescription()
    }

    class StatType {
        <<enumeration>>
        HEALTH
        ATTACK_DAMAGE
        FIRING_SPEED
        CRIT_CHANCE
        CURRENCY_GEN
    }
    class SkillSet {
        - static List<Skill> Skills
        - List<Skill> unlockedSkills

        + static List<Skill> getSkills()
        + void addSkill(Skill skill)
        + void removeSkill(Skill.StatType type)
        + List<Skill> getUnlockedSkills()
        + boolean checkIfUnlocked(String name)
        + Skill getSkill(String name)
        + float getUpgradeValue(Skill.StatType type)
        + int getLevel(String skillName)
        + int getCurrentLevel(Skill.StatType type)
        + boolean isUnlockable(String skillName)
    }

    class SkilltreeButtons {
        - GdxGame game
        - SkillSet skillSet
        - SkilltreeDisplay display
        + SkilltreeButtons(GdxGame game, SkilltreeDisplay display)
        + void create()
        - void addActors()
        - void createSkillButtons()
        - void createBackButton()
        - void createSkillButton(String, String, Texture, Texture, float, float, SkilltreeDisplay)
        - void setButtonSize(Button, String)
        - Label createLabel(String, Button)
        + void draw(SpriteBatch batch)
        + float getZIndex()
    }

    class SkilltreeDisplay {
      - WindowStyle windowStyle
      - Sound errorSound
      - Sound unlockSound
      + create() void
      + unlockedPopUp(skill: Skill, skillSet: SkillSet, unlockedTexture: Texture, skillButton: Button, stage: Stage) void
      - addActors() void
    }

    class SkilltreeActions {
      - String skillName
      - SkillSet skillSet
      - Texture unlockedTexture
      - Button skillButton
      - Stage stage
      - SkilltreeDisplay display
      - Sound clickSound
      - Sound hoverSound
      + clicked(event: InputEvent, x: float, y: float) void
      + enter(event: InputEvent, x: float, y: float, pointer: int, fromActor: Actor) void
      + exit(event: InputEvent, x: float, y: float, pointer: int, toActor: Actor) void
    }

    class SkillTreeScreen {
      - GdxGame game
      - Renderer renderer
      - Texture background
      - SpriteBatch batch
      - static Skin skin
      + SkillTreeScreen(game: GdxGame)
      + render(delta: float) void
      + resize(width: int, height: int) void
      + register(menuSpriteData: MenuSpriteData) void
      + dispose() void
      - loadAssets() void
      - createUI() void
    }

    Skill --> StatType
    SkillSet --> Skill : manages
    SkilltreeButtons --> SkillSet : uses
    SkilltreeButtons --> SkilltreeDisplay : references
    SkilltreeDisplay --> Skill : uses
    SkilltreeDisplay --> SkillSet : uses
    SkilltreeActions --> Skill : uses
    SkilltreeActions --> SkillSet : uses
    SkilltreeActions --> SkilltreeDisplay : uses
    SkillTreeScreen --> SkilltreeDisplay : creates
```

## Test Plan

### Test Objectives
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
- `testGetLevel()`- verifies that skill names map to correct levels and unknown names return 0.
- `testGetCurrentLevel_initiallyZero()` - ensures current level is 0 when no skills are unlocked.
- `testGetCurrentLevel_afterUnlocking()` - checks current level reflects the highest unlocked skill for a stat.
- `testGetUpgradeValue_defaultValues()` - confirms default upgrade values are 1 for most stats and 0 for crit chance.
- `testGetUpgradeValue_afterUnlocking()` - ensures upgrade value matches the percentage of the highest unlocked skill.
- `testIsUnlockable_basicLevel()` - verifies that basic skills are unlockable at level 0 and higher ones are locked.
- `testIsUnlockable_higherLevels()` - checks that higher-level skills unlock only after prerequisites.
- `testRemoveSkill()` - ensures removing a skill deletes only the specified stat type.
- `testCheckIfUnlocked()` - verifies unlocked status is correctly reported for skills.
- `testGetUpgradeValue_critChanceDefault()` - confirms crit chance defaults to 0 when no skills are unlocked.
- `testGetUpgradeValue_nonCritChanceDefault()` - ensures non-crit stats default to 1 when no skills are unlocked.
- `testGetUpgradeValue_multipleSkillsUnlocked()` - checks that highest unlocked skill determines the upgrade value.
- `testGetLevel_edgeCases()` - verifies invalid or unknown skill names return level 0.
- `testIsUnlockable_edgeCases()` - ensures high-level skills aren’t unlockable without prerequisites or skipping.
- `testGetCurrentLevel_multipleStatTypes()` - confirms correct tracking of levels across multiple stat types.
- `testGetUpgradeValue_withCritChanceSkills()` - verifies crit chance upgrade reflects the highest unlocked skill.

### `SkillTreeScreen` 
The process for testing the functionality of the display of the skill tree was visual and followed the below steps:
- Checked if background image loaded correctly 
- Checked to see if image buttons were positioned in alignment with pathways of background 
- Checked to see if buttons turned to popup display when clicked
- Checked if unlocking skill would turn button into static image
- Checked if insufficient funds would stop the skill from unlocking 
- Checked if not unlocking previous tiers of same StateType would prevent skill from unlocking 
- Added Skill Point counter and checked to see if unlocking skills would decrease counter accordingly
- Added error dialogue popups and checked if those displayed at correct times
- Checked if "Exit" button loaded from existing components was functional

Final visual check in video below.


https://github.com/user-attachments/assets/d5291217-004f-4403-9e0f-2b551411b8b2



