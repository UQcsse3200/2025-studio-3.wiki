# Overview

This page documents the implementation of Cutscene 3: “The Choice” in the game. The cutscene presents a key player decision where Danny must choose to save Alice or the world. It includes updated dialogues, character positioning, cutscene logic, and asset additions.

# Features Implemented
## Dialogue Flow 

### Initial dialogue:

Alice: “It’s falling apart! Disconnect now!”

Danny: “Not without you.”

Rob: “Remove her code… and you live. Save her… and you both crash.”

Alice: “Please, don’t— I’m not worth the whole network”

Danny: “I need to save Alice!”

### Decision buttons:

First button: Save Alice appears after Danny’s line.

Rob’s dialogue triggers: “Hmm, you're quite a fighter. Let’s see how you can fight me to save her.”

Second button: Save World appears.

## Cutscene Mechanics

Lines now play slower to enhance dramatic effect.

Player can trigger the cutscene for testing by pressing the V key.

The cutscene includes proper sequencing of dialogues, buttons, and character interactions.

## Character Positioning

Alice is positioned in front of Rob.

Distance between characters adjusted for better visual clarity.

## Assets Added

Backgrounds: city_dawn.png, core_collapse.png, home_bg.png, and others.

Characters: Alice (alice_normal.png, alice_sad.png), Rob (rob_glitch.png, rob_normal.png), Danny (danny_normal.png).

Cutscene JSON: cutscene3_the_choice.json.

Updated configuration and dialogue JSON files to support the cutscene.

# Technical Details
## JSON and Configuration

cutscene3_the_choice.json contains all beats, actions, and parameters for Cutscene 3.

Dialogue configurations updated in:

dialogue.json

dialogueshort.json

intro_cutscene.json

Character positions and visual layers defined in the JSON files.

## Testing

Press V to trigger Cutscene 3 in the game for testing purposes.

Verified:

Correct sequence of dialogues.

Decision buttons appear correctly.

Character positions match design.

No JSON parsing errors.

## Notes

Integration with map/level events still pending; currently triggered only with the V key.

All new assets committed and merged into the cutscenes feature branch.

Future improvements: automated triggering, cutscene transitions, and optional sound effects.

# References

Branch: task/cutscene3_the_choice (#https://github.com/UQcsse3200/2025-studio-3/tree/task/cutscene3_the_choice)

Pull request: [PR #X](https://github.com/UQcsse3200/2025-studio-3/wiki/_new#)
 (replace with actual link)

Files added/modified:

core/assets/cutscenes/cutscene3_the_choice.json

desktop/assets/cutscenes/*

desktop/assets/images/*

desktop/assets/sounds/*