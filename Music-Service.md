# Music Service

## Introduction

The Music Service provides a central management system for the playing of  background music across different screens. It implements either the change in background music for screens with assigned background audio assets or handles the continuation of the music if a screen does not possess a designated track. This service prevents overlap of audio and ensures that screens sharing the same track will not restart the music. Audio assets are loaded through the Resource Service. It is also intractable with the settings to increase or decrease volume.

## Usage
Audio asset still needs to be loaded via the Resource Service like below.

```java
resourceService.loadMusic(new String[] {"sounds/background-music/level1_music.mp3"});
ServiceLocator.getResourceService().loadAll();
```
After doing so, the music can be played as seen in the example code below.

```java
ServiceLocator.getMusicService().play("sounds/background-music/level1_music.mp3");
```
The music can be paused and resumed with the following calls.

```java
  private void handlePause() {
    logger.info("[MainGameScreen] Game paused");
    ServiceLocator.getMusicService().pause();
    // Pause currency generation, pause wave manager, pause generators.
  }

  /** Event handler for resume events */
  private void handleResume() {
    logger.info("[MainGameScreen] Game resumed");
    ServiceLocator.getMusicService().resume();
    // Resume currency generation, resume wave manager, resume generators.
  }
```
## UML Diagram
**Note:** Additional Service classes have been simplified in the diagram below to only display relevant methods and variables due to size.
```mermaid

classDiagram
    class MusicService {
        - Music currentMusic
        - String currentPath
        + MusicService()
        + void play(String path)
        + void pause()
        + void resume()
        + void stop()
        + boolean isPlaying()
        + void updateVolume(float volume)
    }


  class ServiceLocator {

        - static ResourceService globalResourceService
        - static MusicService musicService
        - static SettingsService settingsService



        + static SettingsService getSettingsService()
        + static void registerSettingsService(SettingsService source)
        + static void deregisterSettingsService()

        + static void clear()
    }


    class ResourceService {
        - AssetManager assetManager
        + ResourceService()
        + ResourceService(AssetManager assetManager)
        + <T> T getAsset(String filename, Class<T> type)
        + <T> boolean containsAsset(String resourceName, Class<T> type)

        + void loadAll()
        + boolean loadForMillis(int duration)
        + void clearAllAssets()
        + void loadTextures(String[] textureNames)
        + void loadTextureAtlases(String[] textureAtlasNames)
        + void loadSounds(String[] soundNames)
        + void loadMusic(String[] musicNames)

        + void unloadAssets(String[] assetNames)
        + void dispose()
    }


    class SettingsService {
        - Settings settings
        + SettingsService()
        + void changeAudioSettings(float musicVolume, float soundVolume, float voiceVolume, float masterVolume)
        + float getSoundVolume()
        + float getVoiceVolume()
        + float getMusicVolume()
    }


    class MusicService
    class SettingsService
    class ServiceLocator

   

    MusicService --> ServiceLocator : uses
    ServiceLocator --> ResourceService : provides
    ServiceLocator --> SettingsService : provides
   
```
## Testing
The background music was tested audibly to ensure that each screen had a track playing and that music would continue playing between certain screens eg. changing between Main Menu Screen and Setting Screen should not trigger a replay of the audio or a change. Each screen was entered and the volume settings was also adjusted to test for change. Sound effects were also triggered with different buttons during the process to ensure that both assets could be played and heard simultaneously. 