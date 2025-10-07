# Introduction
The terminal system, accessible through the keyboard shortcut F1, allows the user to activate a number of commands that automate game progress in order to help with game testing.

## Description
Allows unlocking progress on save file (level completion, coin and skill point ownership) as well as speeding up progression inside levels themselves by granting the player bonus scrap or setting a custom wave number. Commands with insufficient arguments or used on incorrect game screens are ignored. Commands with too many arguments passed have the extraneous arguments ignored. 

## Command List and Usage

### unlockEverything
Sets all levels on the world map to be unlocked, and grants the user a large number of coins and skill points.  
Example usage: `unlockEverything`

### errorDialogue
Causes an error box with placeholder text to pop up in order to quickly test the dialogue system.  
Example usage: `errorDialogue`

### infiniteMoney
Grants the user 9999 scrap inside the level. Does nothing outside levels.  
Example usage: `infiniteMoney`

### setLevel
Sets the internal level to the one corresponding to the string given after the setLevel command. This change is not reflected in the world map. Invalid level strings are ignored.  
Example usage: `setLevel levelOne`

### setWave
Changes the current wave to the given wave immediately. Does nothing outside levels.  
Example usage: `setWave 3`

### skipWave
Ends the current wave immediately. Does nothing outside levels.  
Example usage: `skipWave`

### spawnRobot
Spawns the next robot in the spawning queue immediately in the given lane. Note that the bottom lane corresponds to 0, and the top to 4. Does nothing outside levels.  
Example usage: `spawnRobot 3`

## Creating Future Commands
Terminal commands are located under `game/ui/terminal/commands`.  
They all follow a similar general structure in the `Command.java` interface:  
```package com.csse3200.game.ui.terminal.commands;

import java.util.ArrayList;

/** A generic command class. */
public interface Command {
  /**
   * Action a command.
   *
   * @param args command args
   * @return command was successful
   */
  boolean action(ArrayList<String> args);
}
```  
New commands must be placed inside `Terminal.java` in `Terminal(Map<String, Command> commands)` to be recognised by the terminal.
