# Overview

The cutscenes implemented are dialogue-based, demonstrating character interactions and story progression. The system is modular, allowing for easy addition of new cutscenes.

Cutscenes are stored in JSON files within the `assets/cutscenes/` directory.


# Starting a Cutscene

A cutscene can be initiated from any screen by invoking the `CutsceneService`. For example, to start a cutscene stored in `assets/cutscenes/intro.json`, you would use the following code:

```java
ServiceLocator.getCutsceneService().playCutscene("intro");
```

To stop the cutscene early (if needed), you can call:

```java
ServiceLocator.getCutsceneService().end();
```


# JSON Schema

This documentation is for the version 1 (and hopefully final) version of the cutscene JSON schema.

## Root Structure

The root of the JSON file looks like this:

```json
{
    "schemaVersion": 1,
    "characters": [],
    "backgrounds": [],
    "sounds": [],
    "cutscene": {
        "id": "cutscene_id",
        "beats": []
    }
}
```

- `schemaVersion`: Indicates the version of the schema being used. (Currently, only version 1 is supported.)
- `characters`: An array of character definitions used in the cutscene.
- `backgrounds`: An array of background definitions used in the cutscene.
- `sounds`: An array of sound definitions used in the cutscene (optional).
- `cutscene`: The main cutscene object containing its ID and an array of beats.


### Characters

Characters are defined in the `characters` array. Each character has the following structure:

```json
{
    "id": "character_id",
    "name": "Character Name",
    "poses": {
        "pose_id": "path/to/pose_image.png"
    }
}
```

- `id`: A unique identifier for the character.
- `name`: The display name of the character.
- `poses`: An object mapping pose IDs to their image paths.


### Backgrounds

Backgrounds are defined in the `backgrounds` array. Each background has the following structure:

```json
{
    "id": "background_id",
    "image": "path/to/background_image.png"
}
```

- `id`: A unique identifier for the background.
- `image`: The path to the background image.


### Sounds

Sounds are defined in the `sounds` array. Each sound has the following structure:

```json
{
    "id": "sound_id",
    "file": "path/to/sound_file.mp3"
}
```

- `id`: A unique identifier for the sound.
- `file`: The path to the sound file.


### Cutscene Object

The `cutscene` object contains the following properties:

- `id`: A unique identifier for the cutscene.
- `beats`: An array of beat objects that define the sequence of events in the cutscene.




## Beats

Each beat in the `beats` array represents a specific event or action in the cutscene. The structure of a beat is as follows:

```json
{
    "id": "beat_id",
    "advance": {},
    "actions": []
}
```

- `id`: A unique identifier for the beat.
- `advance`: An object defining how the cutscene advances to the next beat.
- `actions`: An array of action objects that define what happens during the beat.


### Advance Object

There are 4 ways to advance to the next beat:

1. **Auto Advance**: The cutscene automatically advances after a specified duration.

```json
{
    "mode": "auto"
}
```
- `mode`: Must be `"auto"`.

2. **Input Advance**: The cutscene advances when the player presses the space key.

```json
{
    "mode": "input"
}
```
- `mode`: Must be `"input"`.

3. **Auto Delayed Advance**: The cutscene automatically advances after a specified duration.

```json
{
    "mode": "auto_delay",
    "duration": 200
}
```
- `mode`: Must be `"auto_delay"`.
- `duration`: The time in milliseconds to wait before advancing.

4. **Signal Advance**: The cutscene advances when a specific signal is received.

```json
{
    "mode": "signal",
    "signalKey": "signal_name"
}
```
- `mode`: Must be `"signal"`.
- `signalKey`: The name of the signal to wait for.

Note: signal advance is not yet implemented.


### Actions

Actions define what happens during a beat. The following action types are supported:


#### Audio Play Action

To play a sound effect:

```json
{
    "type": "audio.play",
    "bus": "sfx",
    "soundId": "sound_id",
    "volume": 0.8,
    "pitch": 1.0,
    "pan": 0.0,
    "await": true
}
```
- `type`: Must be `"audio.play"`.
- `bus`: The audio bus to play the sound on (`"sfx"`).
- `soundId`: The ID of the sound to play (must match an ID in the `sounds` array).
- `volume`: The volume level (0.0 to 1.0).
- `pitch`: The pitch level (default is 1.0, range is 0.0 to 1.0).
- `pan`: The pan level (-1.0 for left, 1.0 for right, 0.0 for center).
- `await`: If true, the cutscene will wait for the sound to finish before proceeding.


To play background music:

```json
{
    "type": "audio.play",
    "bus": "music",
    "soundId": "music_id",
    "loop": true,
    "volume": 0.5,
    "await": false
}
```
- `bus`: The audio bus to play the music on (`"music"`).
- `loop`: If true, the music will loop indefinitely.
- Other parameters are the same as for sound effects.


#### Audio Set Data Action

Used to set the volume of a specific audio bus:

```json
{
    "type": "audio.set_data",
    "bus": "music",
    "volume": 0.3
}
```
- `type`: Must be `"audio.set_data"`.
- `bus`: The audio bus to set the volume for (`"music"` or `"sfx"`).
- `volume`: The volume level (0.0 to 1.0).


#### Audio Stop Action

To stop all sounds on a specific audio bus:

```json
{
    "type": "audio.stop",
    "bus": "sfx",
    "fadeMs": 500,
    "await": true
}
```

- `type`: Must be `"audio.stop"`.
- `bus`: The audio bus to stop sounds on (`"sfx"` or `"music"`).
- `fadeMs`: The time in milliseconds to fade out the sound (optional).
- `await`: If true, the cutscene will wait for the sound to finish stopping before proceeding.


#### Background Set Action

To change the background image:

```json
{
    "type": "background.set",
    "backgroundId": "background_id",
    "transition": "fade",
    "duration": 1000,
    "await": true
}
```
- `type`: Must be `"background.set"`.
- `backgroundId`: The ID of the background to set (must match an ID in the `backgrounds` array).
- `transition`: The type of transition effect (`"fade"` or `"slide"` or `"POP"` or `"REPLACE"`).
- `duration`: The time in milliseconds for the transition effect.
- `await`: If true, the cutscene will wait for the transition to complete before proceeding.


#### Character Enter Action

To make a character enter the scene:

```json
{
    "type": "character.enter",
    "characterId": "character_id",
    "poseId": "pose_id",
    "position": "left",
    "transition": "slide",
    "duration": 1000,
    "await": true
}
```
- `type`: Must be `"character.enter"`.
- `characterId`: The ID of the character to enter (must match an ID in the `characters` array).
- `poseId`: The ID of the pose to use (must match a pose ID for the character).
- `position`: The position to enter from (`"left"` or `"right"`).
- `transition`: The type of transition effect (`"fade"` or `"slide"` or `"POP"` or `"REPLACE"`).
- `duration`: The time in milliseconds for the transition effect.
- `await`: If true, the cutscene will wait for the transition to complete before proceeding.


#### Character Exit Action

```json
{
    "type": "character.exit",
    "characterId": "character_id",
    "transition": "slide",
    "duration": 1000,
    "await": true
}
```
- `type`: Must be `"character.exit"`.
- `characterId`: The ID of the character to exit (must match an ID in the `characters` array).
- `transition`: The type of transition effect (`"fade"` or `"slide"` or `"POP"` or `"REPLACE"`).
- `duration`: The time in milliseconds for the transition effect.
- `await`: If true, the cutscene will wait for the transition to complete before proceeding.


#### Choice Action

To present the player with dialogue choices:

```json
{
    "type": "choice",
    "prompt": "What will you do?",
    "choices": [
        {
            "type": "goto",
            "line": "Choice 1",
            "cutsceneId": "cutscene_id",
            "entryBeatId": "beat_id_1"
        },
        {
            "type": "goto",
            "line": "Choice 2",
            "cutsceneId": "cutscene_id",
            "entryBeatId": "beat_id_2"
        }
    ]
}
```

- `type`: Must be `"choice"`.
- `prompt`: The question or prompt to display to the player.
- `choices`: An array of choice objects, each containing:
  - `type`: Must be `"goto"` (different options may be available in future if needed).
  - `line`: The text of the choice to display.
  - `cutsceneId`: The ID of the cutscene to jump to (if you want to stay in the same cutscene, use `"current"`).
  - `entryBeatId`: The ID of the beat to jump to within the specified cutscene.


#### Dialogue Chorus Action

To display dialogue from multiple characters simultaneously:

```json
{
    "type": "dialogue.chorus",
    "characterIds": ["char_id_1", "char_id_2"],
    "text": "This is a chorus line.",
    "await": true
}
```

- `type`: Must be `"dialogue.chorus"`.
- `characterIds`: An array of character IDs who will speak the line (must match IDs in the `characters` array).
- `text`: The dialogue text to display.
- `await`: If true, the cutscene will wait for the player to advance before proceeding.


#### Dialogue Show Action

To display a dialogue line from a single character:

```json
{
    "type": "dialogue.show",
    "characterId": "character_id",
    "text": "This is a dialogue line.",
    "await": true
}
```
- `type`: Must be `"dialogue.show"`.
- `characterId`: The ID of the character speaking (must match an ID in the `characters` array).
- `text`: The dialogue text to display.
- `await`: If true, the cutscene will wait for the player to advance before proceeding.


#### Dialogue Hide Action

To hide the dialogue box:

```json
{
    "type": "dialogue.hide",
    "await": true
}
```

- `type`: Must be `"dialogue.hide"`.
- `await`: If true, the cutscene will wait for the hide animation to complete before proceeding.


#### Goto Action

To jump to a specific beat in the current or another cutscene:

```json
{
    "type": "goto",
    "cutsceneId": "cutscene_id",
    "beatId": "beat_id"
}
```
- `type`: Must be `"goto"`.
- `cutsceneId`: The ID of the cutscene to jump to (if you want to stay in the same cutscene, use `"current"`).
- `beatId`: The ID of the beat to jump to within the specified cutscene.


#### Parallel Action

To run multiple actions simultaneously:

```json
{
    "type": "parallel",
    "await": true,
    "actions": []
}
```
- `type`: Must be `"parallel"`.
- `await`: If true, the cutscene will wait for all parallel actions to complete before proceeding.
- `actions`: An array of action objects to run in parallel (can include any action type).


# Await System

Most actions have an `await` property. If set to `true`, the cutscene will wait for that action to complete before moving on to the next action or beat. This is useful for ensuring that certain actions finish before proceeding, such as waiting for a character to finish entering the scene before displaying dialogue.


# Loops and Safety

It is possible to create loops in cutscenes using the `goto` action. However, care should be taken to avoid infinite loops that would prevent the cutscene from progressing. The system does not currently have built-in safeguards against infinite loops, so it is the responsibility of the cutscene designer to ensure that loops are well-defined and have exit conditions.


# Assets and Layout

Asset validation is not currently implemented, so it is important to ensure that all referenced assets (images, sounds) exist in the specified paths. The layout of characters and backgrounds is handled automatically by the cutscene system, but designers should consider the visual composition when creating cutscenes.

Each character sprite should be designed as if it was on the left side of the screen. The system will handle flipping the sprite when the character enters from the right side.