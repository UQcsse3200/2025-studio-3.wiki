# Introduction

The World Map provides a global overview of all levels in the game. It allows the player to pan and zoom to inspect different regions of the map, renders the player’s current position, and exposes top-right navigation menus for saving, loading, statistics, achievements, settings, and returning to main menu.

# Key Components

WorldMapRenderComponent — Renders the background world map texture at the correct scale.
WorldMapNodeRenderComponent — Renders the visible level nodes and their labels on the map.
WorldMapPlayerComponent — Maintains and updates the player’s position on the map, drives camera follow, and persists map position to ProfileService.
WorldMapZoomInputComponent — Handles mouse‐wheel based zooming with step-based increments and smoothing.
WorldMapPanInputComponent — Handles mouse drag panning; UI has higher input priority.
WorldMapNavigationMenu / AnimatedDropdownMenu / Actions — Implements the top-right navigation menu and triggers global actions such as Save/Load/Statistics/Achievements/Dossier/Inventory/Main Menu/Exit.

# Implementation

Background, player indicator, nodes, and UI are rendered sequentially on top of one another.
Player world position is read from and written back to ProfileService, ensuring the map re-opens in the same location.
Camera automatically follows the player during scripted movement; manual panning overrides camera until new follow is initiated.
Menu actions dispatch events that switch to the corresponding screens or open confirmation dialogs when required.

# Data & Services

ResourceService / GlobalResourceService load and provide textures, fonts, and glow/label assets.
SettingsService supplies key bindings and audio volumes used during rendering and interaction.
ProfileService stores world-map position and wallet values needed for HUD display.

# Testing
Unit Testing
Rendering order and visibility of map layers (background, nodes, player, UI) is preserved.
Zoom input produces correct step values and remains within allowed bounds.
Pan input correctly updates camera position and respects edge clamping.
Menu button actions fire the correct events and transition to the expected screens.
Player position is persisted and reloaded correctly across sessions.

Visual / Integration Testing
No missing textures, fonts, or logs during map loading or interaction.
Zooming and panning are smooth with no noticeable frame drops.
Top-right menu opens/closes correctly and overlays all underlying layers.
HUD values (e.g. wallet) update correctly when the profile data changes.

# World Map UML Diagram
<img width="2125" height="1183" alt="worldmap" src="https://github.com/user-attachments/assets/1bc62c19-4708-4b48-b1cb-b1dd0743f90e" />
