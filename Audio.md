# Introduction

Audio, e.g. Sounds and music files, can be easily added into the game using libgdx [Sound](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html) and [Music](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Music.html). There is no single audio service, instead audio can be played when and where needed once loaded by the `ResourceService`.

# Usage

## Example: Sound Effect

1. **Load sound:** Ensure the sound file has been loaded in an active resource batch by the `Resource Service` using `loadSounds()`.
``` Java
private static final String[] soundsToLoad = {"sounds/sound.ogg"};
resourceService.loadSounds(soundsToLoad);
```
2. **Get volume:** Get user's set volume from settings.
``` Java
float volume = ServiceLocator.getSettingsService().getSoundVolume();
```

3. **Play sound:** Retrieve the sound from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the file.
``` Java
Sound sound = ServiceLocator.getResourceService().getAsset("sounds/sound.ogg", Sound.class);
sound.play(volume);
```

### Audio in Defences
[Here](https://github.com/UQcsse3200/2025-studio-3/wiki/Defense-Entities#audio) is an example of how audio is used in the case of playing a unique noise when a defender is placed. Note for the noise to actually play, the above code must also be used.

## Example: Background Music

1. **Load music:** Ensure the music file has been loaded in an active resource batch by the `Resource Service` using `loadMusic()`.
``` Java
private static final String[] musicToLoad = {"sounds/music.mp3"};
resourceService.loadMusic(musicToLoad );
```
2. **Get volume:** Get user's set volume from settings.
``` Java
float volume = ServiceLocator.getSettingsService().getMusicVolume();
```
3. **Play music:** Retrieve the music from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the music.  The following example is set to loop, and to play with volume at 30%.
``` Java
Music music = ServiceLocator.getResourceService().getAsset("sounds/music.mp3", Music.class);
music.setLooping(true);
music.setVolume(volume);
music.play();
```

# Testing Plan

Sound and music was tested through a combination of java tests and manual testing. All tests related to the game areas that have sounds now playing required tests to be updated to mock the sounds. Tests in ItemEffectsServiceTest check that the correct sound is played for an item, only one sound is played, and that none is attempted to be played if there is no sound. Manual testing was conducted for each of the sounds and music added by playing each aspect of the game and listening for the correct audio.