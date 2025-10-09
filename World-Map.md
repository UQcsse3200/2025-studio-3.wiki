# Introduction

The World Map system provides an interactive overview of the player's progress across levels.
Players can zoom, drag, and select level nodes, as well as automatically unlock new levels after completing one.
This system also includes custom UI rendering — with animated highlights, glowing paths, and smooth camera transitions — to enhance the visual experience and navigation feedback.

# Key Components

WorldMapRenderComponent: Renders the world map background.
WorldMapNodeRenderComponent: Renders individual nodes (icons, glow, labels, selection).
WorldMapPlayerComponent: Controls movement between nodes, click-to-move, proximity and enter logic.
WorldMapZoomInputComponent: Handles zoom in/out via mouse wheel.
WorldProgressManager: Manages progression; unlocks the next level and persists via ProfileService.
WorldMapNavigationMenu: Shows the top-right plaque and menu/settings buttons; wires related events.

# Implementation

The World Map is a central navigation layer that connects all playable levels.
It renders a scalable background, displays interactive nodes, and allows the player to move between unlocked levels.
Each node represents a level, and when the player completes one, the next is automatically unlocked.

1. Load and Initialize

Load map textures, node data, and player position.
WorldMapRenderComponent draws the background;
WorldMapNodeRenderComponent renders nodes and paths with highlight effects.

2. Player Navigation

The player interacts with the map using mouse input:

Zoom: Controlled by WorldMapZoomInputComponent, using mouse wheel.

Drag/Pan: Moves the map view smoothly across large maps.

Click-to-Move: WorldMapPlayerComponent moves the player avatar between nodes, with animation and camera follow.

3. Level Progression

WorldProgressManager tracks which levels have been cleared and unlocks the next one automatically after victory.
Progress data is stored via ProfileService, so the unlocked state is preserved between sessions.

4. UI and Feedback

WorldMapNavigationMenu provides interactive buttons (return, settings, etc.) and displays player stats or tips.
Nodes glow when hovered, and the camera smoothly transitions when the player moves, improving overall feedback.

# Testing
A) Current Unit Tests — WorldProgressManagerTest

Location: source/core/src/test/com/csse3200/game/components/worldmap/WorldProgressManagerTest.java
Scope: Pure logic only; deterministic using in-memory/save stubs or service injection.

Coverage:

Initial state build: Rebuild from currentLevel; all prior levels → COMPLETED, current → UNLOCKED, later → LOCKED.

Advance rule: Completing the current level advances currentLevel to the next only; does not mass-update other nodes.

Save sync: On advance, writes new currentLevel to the save/profile service; no persistence touch for already-unlocked/completed nodes.

Idempotency: Re-marking an already completed level returns no change; pre/post snapshots equal.

Last level: Final level can be marked COMPLETED but currentLevel does not move past the end.

Replay: Completed levels remain enterable via canEnter().

Guarantee: Ensures correct level-state progression driven solely by currentLevel, proper save updates, and replay consistency.

B) UI / Non-Deterministic Parts

These classes rely on rendering, animations, or user input. They are verified manually or through integration testing.

WorldMapNodeRenderComponent.java — Verify correct textures for locked/unlocked/completed nodes; glow and “Press E” prompts display smoothly; resizing keeps labels aligned.

WorldMapPlayerComponent.java — Check WASD and click movement; proximity prompts appear correctly; E key interaction opens dialogs for unlocked nodes; player position saves to ProfileService.

WorldMapZoomInputComponent.java / WorldMapPanInputComponent.java — Scroll zooms in/out smoothly; drag pans the view; disabled while player is moving.

AnimatedDropdownMenu.java / WorldMapNavigationMenu.java / WorldMapNavigationMenuActions.java — Menu buttons animate correctly and trigger the right actions (save, load, main menu, exit).

Integration checks:

Assets and JSON configs load correctly.

No runtime warnings or rendering errors.

Movement, zoom, and animations remain smooth and responsive.

# Usage
When the player wins a level, you need to notify the system that the current level has been completed.
This automatically unlocks the next level in the player’s profile and world map.
```
// Mark this level as completed
ServiceLocator.getProfileService().markLevelComplete(currentLevel);
```
# World Map UML Diagram
<img width="2125" height="1183" alt="worldmap" src="https://github.com/user-attachments/assets/1bc62c19-4708-4b48-b1cb-b1dd0743f90e" />
