## Introduction

A **Hero triple** additionally drops a visual **hero card**，and it should support dragging. Additionally, it can be "planted" on the map (the planting function is to be developed).
A **special level** entered **from the world map**. Players spin three reels to trigger
weighted gameplay effects (freeze enemies, fog, destroy, gain/lose resources, summon enemy, etc.).


## Key Components

- **SlotEngine**:
    Core RNG and weighted selection. Declares `enum Effect` with `id`, `displayName`, `defaultWeight`.
    Produces `int[] reels` and the chosen `Effect`.

- **SlotSymbols**:
  Maps symbol ids ⇆ atlas regions (e.g. `sym_coin`, `sym_ingot`, `sym_furnace`,
    `sym_freeze`,`sym_destroy`, ).
 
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

This section documents the **actual unit tests** currently in the repo for the slot machine, how to run them, what they guarantee about our logic, and what to add next.

---

### 1) Current Unit Tests — `SlotEngineTest`

**Location:** `com.csse3200.game.components.slot.SlotEngineTest`  
**Scope:** pure logic (no assets), deterministic with fixed RNG seeds.

### 2) Always triggers branch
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

### 3) Never triggers branch
- **Test name:** `neverTriggers`
- **Setup:** `SlotEngine.SlotConfig` with `triggerProbability = 0.0`; `Random(5678)`
- **Assertions (20 spins):**
  - `isEffectTriggered()` is **false** for every spin.
  - `getEffect()` is **empty** for every spin.
  - `reels` are **not** a triple.
- **Guarantee:** When configured to never trigger, the engine:
  - does not return an effect,
  - and does not produce a triple.




 

