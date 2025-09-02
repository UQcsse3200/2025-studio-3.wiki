# Skill Tree

The skill tree stores all possible skills and tracks skills that players have unlocked. The required currency to unlock skills is "Skill Points". The number of available skill points is displayed on the left side of the Skill Tree display. Skills can upgrade the base stat of a defence entity through increasing firing speed, damage, health, armour and crit chance.

## Key Components
`Skill`: An upgrade to a base state of an entity.

`SkillSet`: Stores unlocked skills and all available skills within arrays.

`SkillTreeScreen`: UI component that displays the Skill Tree and locked skills as buttons.
## Design
The hierarchal skill setup is displayed visually as a root system with each node repressing a `Skill`. Once unlocked the button turns from a grey icon button to a red icon to signify the change in status.

<img width="1600" height="650" alt="Screenshot 2025-09-02 at 2 39 08 am" src="https://github.com/user-attachments/assets/67893420-1ff5-402e-b1c6-42d210281124" />

## Implementation

Predefined skills are stored as a list within the SkillSet class and are initially defined a 'locked'. Skills have a cost associated with them depending on the level of upgrade and can be unlocked by players with skill points. Total skill points are displayed on the top left corner of the skill tree screen and are earned through unlocking achievements. Unlocked skills are stored in an array of type `Skill` and are added to the list by pressing the corresponding skill button on the tree. Skill types
### Skill Methods


-`Skill(name: String, statType: StatType, percentage: float, cost: int)` : constructs a skill with the given name, stat type, bonus percentage, and cost

-`getName()` : returns the name of the skill

-`getStatType()` : returns the type of stat this skill modifies (HEALTH, ATTACK_DAMAGE, etc.)

-`getCost()` : returns the cost required to unlock the skill

-`getPercentage()` : returns the bonus percentage the skill provides

### SkillSet Methods

-`getSkills()` : returns the static list of all predefined skills in the game

-`addSkill(skill: Skill)` : adds a skill to the instance’s unlocked skills list

-`getUnlockedSkills()` : returns the list of skills unlocked by this instance/player

-`checkIfUnlocked(name: String)` : checks if a skill with the given name has been unlocked, returns true or false

-`getSkill(name: String)` : searches for a skill by name in the static predefined list; returns the Skill if found, otherwise null
### UML

<img width="558" height="689" alt="Screenshot 2025-09-02 at 10 45 49 pm" src="https://github.com/user-attachments/assets/75f40dfd-c39c-459c-a7b1-242bf2635a02" />


## Test Plan

See test plan - [Skill Tree test plan](SkillTreeTestPlan)
