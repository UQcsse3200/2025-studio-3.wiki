# Introduction
The tutorial system serves as interactive guides to assist players in learning game mechanics. 
The tutorials are designed to be non-intrusive, allowing players to progress at their own pace or skip entirely if desired. They use visual overlays and components, and progressive messages to teach players without overwhelming them.

# Key Components
The tutorial system consists of two main components that deliver tutorials in different game contexts:

***
## LevelMapTutorial
A step-by-step tutorial for the Level Map screen that introduces core gameplay mechanics
## WorldMapTutorial
An interactive tutorial for the World Map screen that teaches basic controls and navigation

# Implementation 
An instance of `LevelMapTutorial` is created in the `create()` method when the `currentLevelKey == "levelOne"`. 
In the `constructEntity(Stage stage)` method in `WorldMapScreen`, an instance of `WorldMapTutorial` is constructed. 
