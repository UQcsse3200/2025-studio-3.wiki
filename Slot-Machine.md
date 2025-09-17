## Introduction

A **special level** entered **from the world map**. Players spin three reels to trigger
weighted gameplay effects (freeze enemies, fog, destroy, gain/lose resources, summon enemy, etc.).
A **Hero triple** additionally drops a visual **hero card**.

## Key Components

- **SlotEngine**:
    Core RNG and weighted selection. Declares `enum Effect` with `id`, `displayName`, `defaultWeight`.
    Produces `int[] reels` and the chosen `Effect`.

- **SlotSymbols**:
  Maps symbol ids ⇆ atlas regions (e.g. `sym_coin`, `sym_ingot`, `sym_furnace`, `sym_lose`,
    `sym_freeze`, `sym_fog`, `sym_destroy`, `sym_slinger`).
 
- **SlotMachineDisplay**:
  LibGDX UI: frame + three reels; controls spin → sequential stop; detects triple;
    invokes `applyEffect(..)` and `dropTripleCards(..)` when needed.
  
- **SlotEffect**:
  Where gameplay impacts are implemented (award currency/metals, freeze, fog, destroy, lose, summon, etc.).

- **CardActor**:
  Lightweight Actor to render a card and play drop/fade animations (used by Hero triple).

- **SlotMachineArea / SlotMachineScreen**:
  The **special level** shell: asset load/unload, focus/input routing, return-to-map transition.
---

## Implementation

The slot machine is a stand-alone level you enter from the map. It renders a frame and three reels, spins them with easing, stops sequentially, resolves the outcome by weight, applies a gameplay effect (freeze/fog/destroy/gain/lose/summon…), and optionally drops a hero card when the triple symbol is the hero.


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

- **LOSE_METALS**:
Deducts a portion of metals.

- **FREEZE_ENEMY**:
 Applies a timed freeze to active enemies.

- **FOG_EVENT**:
 Spawns fog / reduces visibility for a period.

- **DESTROY_ENEMY**:
Immediately destroys enemy units.

- **DOUBLE_FURNACE**:
Temporarily doubles production/effect of a furnace/producer.

- **SUMMON_ENEMY**:
Spawns an enemy wave.

- **HERO_CARD**:
When a **triple** of the hero symbol appears, play **card drop** and  grant
    a hero-related reward.
 

