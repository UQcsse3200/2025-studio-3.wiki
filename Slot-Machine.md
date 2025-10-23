## Introduction

A **Hero triple** additionally drops  visual **hero card**，and it supports dragging. Additionally, it can be "planted" on the map.
A **special level** entered **level three from the world map**. Players spin three reels to trigger
weighted gameplay effects.


## Key Components

- **SlotEngine**:   
Core RNG and spin logic.
Maintains spin credits and automatically refills them after a cooldown period.
Supports a **refill speed multiplier** to accelerate refill rates.
Declares an `enum Effect` for different types of card drops, e.g.:


- **SlotSymbols**:
Maps symbol ids ⇆ atlas regions (card/enemy-related symbols).  
 
- **SlotMachineDisplay**:
  LibGDX UI: frame + three reels; controls spin → sequential stop; detects triple;
    invokes `applyEffect(..)` and `dropTripleCards(..)` when needed.
  
- **SlotEffect**:
SlotEffect: Implements gameplay impacts for the current effects (destroy, summon, hero-card drops).

- **SlotCardEntity**:
Lightweight entity/actor to render a hero card and play drop/drag animations.

- **SlotMachine level shell (area/screen)**:
asset load/unload, focus/input routing, return-to-map transition.

## Implementation

The slot machine is level three you enter from the map. It renders a frame and three reels, spins them with easing, stops sequentially, resolves the outcome by weight, drops a hero card when the triple symbol is the hero, and applies a gameplay effect (card drop/destroy/summon…)


1. **Enter Level**：  
   Enter level 3 from the map.

2. **Spin → Stop → Resolve**：
Spin: user taps the spin button ⇒ SlotMachineDisplay.spin() starts tweened rotation on all 3 reels.
Stop: reels stop sequentially SlotSymbols.id → atlas region.
Resolve: after last reel stops.

3. **Effects Catalogue**

- **DESTROY_ENEMY**:
Immediately destroys enemy units.

- **SUMMON_ENEMY**:
Spawns an enemy wave.

- **HERO_CARD**:
When a **triple** of the hero symbol appears, play **card drop** and  grant
    a hero-related reward.

## Testing

### A) Unit Tests — `SlotEngineTest`

**Location:** `com.csse3200.game.components.slot.SlotEngineTest`  
**Scope:** pure logic (no assets), deterministic with fixed RNG seeds.

#### 1) Always triggers branch
- **Test name:** `alwaysTriggers`
- **Setup:** `SlotEngine.SlotConfig` with `triggerProbability = 1.0`; `Random(1234)`
- **Assertions (20 spins):**
  - `isEffectTriggered()` is **true** for every spin.
  - `getEffect()` is **present** for every spin.
  - `reels` are **all equal** (a triple).
  - Each value in `reels` **equals** the chosen effect’s `id`.
- **Guarantee:** When configured to always trigger, the engine:
  - produces a triple,
  - returns a non-empty effect,
  - and keeps **symbol ids consistent with `Effect.id`**.

#### 2) Never triggers branch
- **Test name:** `neverTriggers`
- **Setup:** `SlotEngine.SlotConfig` with `triggerProbability = 0.0`; `Random(5678)`
- **Assertions (20 spins):**
  - `isEffectTriggered()` is **false** for every spin.
  - `getEffect()` is **empty** for every spin.
  - `reels` are **not** a triple.
- **Guarantee:** When configured to never trigger, the engine:
  - does not return an effect,
  - and does not produce a triple.

### B) Unit Tests — `SlotAccelerationTest`
**Location:** `source/core/src/test/com/csse3200/game/components/slot/SlotAccelerationTest.java`  
- Validates auto-refill acceleration via a **refill speed multiplier**
- Confirms `setRefillSpeedMul(x)` is applied
- Headless-safe `TestGameTime`, spin-waits (no Thread.sleep)

### C）Tests for UI / Non-Deterministic Parts

Some classes are not practical to unit test due to rendering, user-interaction, or randomness. We validate them with manual or integration tests as described below.

### `SlotCardEntity` 
**Why not unit test:** Purely visual; behaviour depends on stage layout, render timing, and atlas assets.

**How to verify:**
- Open the level with the slot UI and spawn cards.
- Check that the card:
  - Loads the correct texture from `images/slot/cards/*`.
  - Scales and clamps width/height within the expected bounds.
  - Positions correctly relative to the slot frame and keeps aspect ratio on window resize.
- Trigger the “hero card” drop and confirm the slide/fall animation plays smoothly.

### `SlotMachineDisplay.java` 
**Why not unit test:** UI component driven by stage events and user input; relies on rendering and timed animations.

**How to verify:**
- Click the slot icon to open/close the popup; ensure focus and input are captured/released correctly.
- Press **Spin** and observe:
  - Reels spin and stop in sequence; result banner appears.
  - When a **triple** occurs, `dropTripleCards(...)`  is invoked and the corresponding animation plays.
- Resize the window; confirm all slot elements keep alignment and scale correctly.

### `SlotEffect.java` 
**Why not unit test:** Outcomes depend on RNG, world state, and multi-system interactions.

**How to verify:**
- **Destroy Enemy:** Trigger and confirm at least one on-screen enemy despawns with correct effects/sound.
- **Summon Enemy**:Spin until triggered;Spawns an enemy wave.
- **Hero Card Drop:** On hero triple, the card actor spawns and drops with the expected animation and lands in the UI slot.

> Tip: Use a high trigger probability in a local config or a developer toggle to reproduce each effect quickly during testing.

### General Integration Checks
- **Assets:** No missing textures or atlas regions.
- **Logs:** No errors/warnings during open, spin, stop, and effect application.
- **Performance:** Reels and drop animations remain smooth; no GC spikes or frame hitches.


---
<img width="1044" height="937" alt="slot_machine_class_diagram png " src="https://github.com/user-attachments/assets/0dd9c233-1407-446f-9867-7a7c5330d755" />




 

