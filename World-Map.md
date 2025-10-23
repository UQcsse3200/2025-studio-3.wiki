# Introduction

The World Map provides a global overview of all levels in the game. It allows the player to pan and zoom to inspect different regions of the map, renders the player’s current position, and exposes top-right navigation menus for saving, loading, statistics, achievements, settings, and returning to main menu.

# Key Components

WorldMapRenderComponent — Renders the background world map texture at the correct scale

WorldMapNodeRenderComponent — Renders visible level nodes and their labels

WorldMapPlayerComponent — Maintains player position, drives camera follow, persists map position to ProfileService

WorldMapZoomInputComponent — Handles mouse-wheel zooming with step increments and smoothing

WorldMapPanInputComponent — Handles mouse-drag panning; UI has higher input priority

WorldMapNavigationMenu / AnimatedDropdownMenu / Actions — Implements the top-right menu and triggers Save/Load/Statistics/Achievements/Dossier/Inventory/Main Menu/Exit actions

# Implementation

Background, nodes, player indicator, and UI are rendered in order

Player world-map position is stored and restored through ProfileService

Camera follows player during scripted movement; manual panning overrides follow

Menu actions dispatch events for screen transitions or confirmation dialogs

# Data & Services

ResourceService / GlobalResourceService — Load and provide map textures, fonts, and label assets

SettingsService — Supplies key bindings and audio settings used by the map

ProfileService — Stores world-map position and wallet values used by HUD display

# Testing
Unit Testing

Rendering order is preserved (background → nodes → player → UI)

Zoom input produces correct step values within bounds

Pan input moves camera and respects edge clamping

Menu buttons trigger expected events and screen transitions

Player position is persisted and restored correctly

Visual / Integration Testing

No missing textures, fonts, or warnings during map load/use

Zooming and panning are smooth with no frame hitches

Top-right menu overlays correctly and behaves as expected

HUD values update correctly when profile data changes

# World Map UML Diagram
<img width="2125" height="1183" alt="worldmap" src="https://github.com/user-attachments/assets/1bc62c19-4708-4b48-b1cb-b1dd0743f90e" />
