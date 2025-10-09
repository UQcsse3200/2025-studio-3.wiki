# OVERVIEW 
Purpose: Narrative bridge after Level 2 and before Level 3. Danny reaches the Core, Rob intercepts, Alice warns she’s tied to the failsafe, Danny commits to “rewrite the code.”
Why it matters: Adds story motivation and polish using our JSON-driven cutscene pipeline (timed backgrounds, clean character enter/exit, SPACE-to-advance on input beats).

***

# FILE PATHS 
* Cutscene JSON: core/assets/cutscenes/cutscene3_the_choice.json

* Backgrounds:

> core/assets/cutscenes/data/backgrounds/lab_dark.png

> core/assets/cutscenes/data/backgrounds/core_city.png

> core/assets/cutscenes/data/backgrounds/holo_room.png

* Characters:

> Danny: core/assets/cutscenes/data/characters/danny/danny_normal.png

> Rob: core/assets/cutscenes/data/characters/rob/rob_normal.png (glitch optional)

> Alice (holo): core/assets/cutscenes/data/characters/rob/alice_hologram.png (or alice_normal.png if needed)

* World Map Screen: core/src/main/com/csse3200/game/screens/WorldMapScreen.java

***

# How to Run / Test
* Launch game → New Game → World Map.

* Dev Hotkey (map):

> N – play Cutscene 3: [cutscene3.json](https://github.com/UQcsse3200/2025-studio-3/blob/feat/cutscenes/source/core/assets/cutscenes/cutscene3.json).

* Controls in cutscene:

> SPACE: advance input beats (fast-forward behavior for those beats).

> Auto/auto_delay beats progress automatically—no spam needed.

***

# Integration Points

* Trigger from Level-2-complete → E prompt → (team 7 wiring) → play Cutscene 3 → back to map → player selects Level 3.

* World map manual test hotkey (N) preserved.

***
# Known Limitations / Tutor Checks

* Not unit-tested classes:

> DefaultOrchestrator, HUD & input components, WorldMapScreen camera pan/zoom—they are UI/event-driven.

* Verify instead: Characters exit before background changes; SPACE advances only on input beats; hotkeys work; returns to world map cleanly.

***

# PR / Ownership

Branch: [feat/cutscenes-level3](https://github.com/UQcsse3200/2025-studio-3/tree/feat/cutscenes-level3)

Primary files changed: [cutscene3.json](https://github.com/UQcsse3200/2025-studio-3/blob/feat/cutscenes/source/core/assets/cutscenes/cutscene3.json), [WorldMapScreen.java](https://github.com/UQcsse3200/2025-studio-3/blame/feat/cutscenes-level3/source/core/src/main/com/csse3200/game/screens/WorldMapScreen.java).

Owner: Simar Wadhawan (@simarrwadhawan)