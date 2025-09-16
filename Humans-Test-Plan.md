# Sprint 1
Most functionality was validated by running the game and verifying expected behavior.
- Visual testing was done to ensure that a 'defense' entity either remained idle or 'attacked' an 'enemy' entity depending on its distance.

Test classes were also created to validate functionality.
## IdleTask and AttackTask Tests
- The JUnit tests ensure that these tasks have correct priority depending on an enemy's distance
- The JUnit tests also ensure that the correct task starts running, when an enemy is in or outside of the defense entity's range of attack.

# Sprint 2