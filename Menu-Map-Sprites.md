# INCOMPLETE

# Introduction

The Menu/Map sprites will show up after the player hits "play" on the main menu on an interactive map. When a player gets close and presses an interaction key, they'll "move" to that menu.

# Usage

## Make Your Menu Appear on the Map

There are two ways to make a `Screen` show up on the map, and they depend on how the screen functions. 

For screens which only want **one** sprite to show up, use the [Static Registration](). 

For screens where **multiple** sprites show up for the same one but mean different states of the screen (for example, game levels where only minor changes happen), use the [Dynamic Registration]().


## Accessing Menu Sprite Data