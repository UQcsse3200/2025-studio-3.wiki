# Introduction
The CurrentWaveDisplay class is a UI component that displays the user's progression through the current wave's enemies and which wave they are current on. This functionality is heavily based on the WaveService to trigger the visual changes via a listener.

# Assets

Wave progress bar background:

<img width="200" height="50" alt="pb" src="https://github.com/user-attachments/assets/51f3a13b-9222-4273-9c93-e45ef865eb30" />

Wave progress bar fill:

<img width="200" height="50" alt="pbfill" src="https://github.com/user-attachments/assets/c2658796-ad4e-4d28-9157-f2f4b40963ea" />

# Wave Progress Bar
The wave progress bar is a libgdx ProgressBar that uses the above assets, it is created by calling createWaveProgressBar() which sets up the assets up as NinePatchDrawables to allow for the size to be easily altered.

# Usage
## Initialising
The CurrentWaveDisplay class is initialised by adding it as a new component to the UI entity this is currently done in MainGameScreen. CurrentWaveDisplay doesn't take any parameters when initialising.

How CurrentWaveDisplay is initialised in MainGameScreen in createUI():
``` Java
uiEntity = new Entity();
uiEntity
    .addComponent(new CurrentWaveDisplay());

ServiceLocator.getEntityService().register(uiEntity);
```

# Future changes
For the wave progress bar it could be evolved to track the waves of the current level and the enemies within those waves (e.g. PvZ progress bar).

# Testing
The below video shows the progress bar filling up correctly during the wave and reset after the wave correctly in fullscreen:

https://github.com/user-attachments/assets/70b3624b-9d1a-4a21-a4ee-6922caca784d