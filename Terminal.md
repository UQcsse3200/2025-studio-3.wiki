# Introduction
The terminal system, accessible through the keyboard shortcut F1, allows the user to activate a number of commands that automate game progress in order to help with game testing.

## Description
Allows unlocking progress on save file (level completion, coin and skill point ownership) as well as speeding up progression inside levels themselves by granting the player bonus scrap or setting a custom wave number. Commands with insufficient arguments or used on incorrect game screens are ignored. Commands with too many arguments passed have the extraneous arguments ignored. 

## Command List and Usage

### unlockEverything
Sets all levels on the world map to be unlocked, unlocks all defences, and grants the user a large number of coins and skill points.  
Example usage: `unlockEverything`

### errorDialogue
Causes an error box with placeholder text to pop up in order to quickly test the dialogue system.  
Example usage: `errorDialogue`

### infiniteMoney
Grants the user 9999 scrap inside the level. Does nothing outside levels.  
Example usage: `infiniteMoney`

### endLevel
Sets the internal wave value to 10, which automatically ends the level on the next tick. Results in a victory.
Example usage: `endLevel`

### setWave
Changes the current wave to the given wave immediately. Does nothing outside levels.  
Example usage: `setWave 3`

### skipWave
Ends the current wave immediately. Does nothing outside levels.  
Example usage: `skipWave`

### spawnRobot
Spawns the given robot type immediately in the given lane. This will not affect the spawning queue, unlike spawnNextRobot. Note that the bottom lane corresponds to 0, and the top to 4. Does nothing outside levels. If an invalid robotType is given, it will default to a standard robot. If an invalid or no lane number is given, the robot will be spawned in lane 0 (the bottom lane)
Example usages: 
`spawnRobot teleport 3` (spawns a teleport robot in lane 3)
`spawnRobot notAValidRobotType notANumber` (spawns a standard robot in lane 0)
`spawnRobot fast` (spawns a fast robot in lane 0)

### spawnNextRobot
Spawns the next robot in the spawning queue immediately in the given lane. Note that the bottom lane corresponds to 0, and the top to 4. Does nothing outside levels. If an invalid or no lane number is given, the robot will be spawned in lane 0 (the bottom lane).
Example usages: 
`spawnRobot 2` (spawns the next robot in the queue in lane 2)
`spawnRobot` (spawns the next robot in the queue in lane 0) 
`spawnRobot notANumber` (spawns the next robot in the queue in lane 0)

### stopSpawning + resumeSpawning
Control the internal `WaveService` state that decides whether a wave is active or not. Resuming continues from the point where it was stopped.
Example usage:  
`stopSpawning` - new enemies stop appearing  
`resumeSpawning` - new enemies begin to appear again, and the wave continues from where it left off

### addItem 
Grants the item passed as the first argument to the player and adds it to their inventory. *Due to limitations of the in-level item display, items must be added while in the world map*.  
Example usage:
`addItem nuke`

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
