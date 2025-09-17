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






### UML

<img width="558" height="689" alt="Screenshot 2025-09-02 at 10 45 49 pm" src="https://github.com/user-attachments/assets/75f40dfd-c39c-459c-a7b1-242bf2635a02" />


## Test Plan

See test plan - [Skill Tree test plan](SkillTreeTestPlan)
