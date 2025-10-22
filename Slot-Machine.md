## Introduction

A **Hero triple** additionally drops a visual **hero card**，and it should support dragging. Additionally, it can be "planted" on the map (the planting function is to be developed).
A **special level** entered **from the world map**. Players spin three reels to trigger
weighted gameplay effects (freeze enemies, fog, destroy, gain/lose resources, summon enemy, etc.).


## Key Components

- **SlotEngine**:
    Core RNG and weighted selection. Declares `enum Effect` with `id`, `displayName`, `defaultWeight`.
    Produces `int[] reels` and the chosen `Effect`.

- **SlotSymbols**:
  Maps symbol ids ⇆ atlas regions (e.g. `sym_coin`, `sym_freeze`,`sym_destroy`).
 
- **SlotMachineDisplay**:
  LibGDX UI: frame + three reels; controls spin → sequential stop; detects triple;
    invokes `applyEffect(..)` and `dropTripleCards(..)` when needed.
  
- **SlotEffect**:
  Where gameplay impacts are implemented (award metals, freeze, destroy, summon, etc.).

- **CardActor**:
  Lightweight Actor to render a card and play drop/fade animations (used by Hero triple).

- **SlotMachineArea / SlotMachineScreen**:
  The **special level** shell: asset load/unload, focus/input routing, return-to-map transition.

## Implementation

The slot machine is a stand-alone level you enter from the map. It renders a frame and three reels, spins them with easing, stops sequentially, resolves the outcome by weight, drops a hero card when the triple symbol is the hero, and applies a gameplay effect (freeze/destroy/gain/summon…)


1. **Enter Level**：  
   Load atlases and textures; create `SlotMachineDisplay` UI; intercept input.

2. **Spin → Stop → Resolve**：
Spin: user taps the spin button ⇒ SlotMachineDisplay.spin() starts tweened rotation on all 3 reels.
Stop: reels stop sequentially SlotSymbols.id → atlas region.
Resolve: after last reel stops.

3. **Effects Catalogue**

- **GAIN_COINS**:
Increases currency (via CurrencyService).

- **GAIN_METALS**:
  Awards ingots/metals to progression/storage.

- **FREEZE_ENEMY**:
 Applies a timed freeze to active enemies.

- **DESTROY_ENEMY**:
Immediately destroys enemy units.

- **SUMMON_ENEMY**:
Spawns an enemy wave.

- **HERO_CARD**:
When a **triple** of the hero symbol appears, play **card drop** and  grant
    a hero-related reward.

## Testing

### A) Current Unit Tests — `SlotEngineTest`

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

### B）Tests for UI / Non-Deterministic Parts

Some classes are not practical to unit test due to rendering, user-interaction, or randomness. We validate them with manual or integration tests as described below.

### `CardActor.java` 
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
  - Currency HUD updates appropriately when effects award/consume currency.
- Resize the window; confirm all slot elements keep alignment and scale correctly.

### `SlotEffect.java` 
**Why not unit test:** Outcomes depend on RNG, world state, and multi-system interactions.

**How to verify:**
- **Gain Coins / Gain Metals:** Spin until triggered; confirm wallet/resources increase by the configured amount.
- **Freeze Enemy:** Spawn enemies, trigger freeze; enemies stop moving/attacking for the duration, then resume.
- **Destroy Enemy:** Trigger and confirm at least one on-screen enemy despawns with correct effects/sound.
- **Summon Enemy**:Spin until triggered;Spawns an enemy wave.
- **Hero Card Drop:** On hero triple, the card actor spawns and drops with the expected animation and lands in the UI slot.

> Tip: Use a high trigger probability in a local config or a developer toggle to reproduce each effect quickly during testing.

### General Integration Checks
- **Assets:** No missing textures or atlas regions.
- **Logs:** No errors/warnings during open, spin, stop, and effect application.
- **Performance:** Reels and drop animations remain smooth; no GC spikes or frame hitches.


---

![Slot Machine UML](https://github.com/UQcsse3200/2025-studio-3/wiki/images/slot_machine_uml.png)





 

