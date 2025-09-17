## Introduction

A **special level** entered **from the world map**. Players spin three reels to trigger
weighted gameplay effects (freeze enemies, fog, destroy, gain/lose resources, summon enemy, etc.).
A **Hero triple** additionally drops a visual **hero card**.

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

The slot machine is a stand-alone level you enter from the map. It renders a frame and three reels, spins them with easing, stops sequentially, resolves the outcome by weight, applies a gameplay effect (freeze/destroy/gain/summon…), and optionally drops a hero card when the triple symbol is the hero.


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

- **Unit tests — SlotEngine**
  - **Weighted distribution**: with a fixed RNG seed, long-run frequencies roughly follow `defaultWeight`.
  - **Triple detection**: arrays like `{x,x,x}` are true; otherwise false.
  - **Hero triple path**: on `HERO_ID` triple, `dropTripleCards(...)` is invoked once and `applyEffect(...)` still runs.

- **Unit tests — SlotEffect (with mocks)**
  - **Gain resources**: services called with correct deltas.
  - **Freeze enemy**: enemies receive a `frozen` flag; cleared after duration; AI/movement paused while active.
  - **Destroy enemy**: selected enemies are disposed; no NPE on empty selection.
  - **Summon enemy**: spawner creates the configured count within nav bounds.

- **Integration tests — UI/flow**
  - **Spin → Stop → Resolve**: spin button disables during animation; reels stop L→M→R; effect applied; button re-enabled.
  - **Card drop**: with hero triple, at least one `CardActor` appears, animates, and self-disposes.
  - **Persistence**: leaving the slot level keeps currency/resource/state deltas.

- **Asset integrity checks**
  - **Reel atlas**: every used `sym_*` region exists in `core/assets/images/slot_reels.atlas`.
  - **Card mapping**: any id that should show a card resolves to a file under `images/slot/cards/`.

- **Edge cases**
  - Weights are positive; zero/negative are ignored or rejected.
  - Effect handlers catch/log exceptions; the level never crashes.
  - Missing atlas region shows a fallback glyph; the effect still applies.

 

