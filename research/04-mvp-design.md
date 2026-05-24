# Bay Dispatch — MVP Design Recommendations

## Game Summary

A hybrid puzzle combining **Rush Hour** (sliding-block grid) with **color-matching logistics**. Navigate colored vehicles through a congested grid to reach loading bays, pick up matching passengers from a queue, and clear the queue before bay deadlock.

---

## MVP Scope

**Single stage** — one mechanic, working end-to-end.

### In Scope
- 6×6 sliding grid (Rush Hour mechanics)
- 2-cell and 3-cell vehicles with colors and capacities (4/6/8/12)
- Passenger queue (20 visible, color-coded)
- 4 loading bays
- Auto-load: matching-color passengers board docked vehicles
- Full vehicle → departs (bay frees)
- Partial vehicle → stalls (bay blocked)
- Win: queue empty + all vehicles departed
- Lose: front passenger unmatched + all bays occupied
- 3 playable levels (easy, hard, extreme) as JSON files
- Basic UI: Canvas grid, vehicle colors, bay indicators, queue panel

### Out of Scope (for MVP)
- Multiple stages / world map
- Player profiles / cloud saves
- Sound effects / music
- Animations beyond basic sliding
- PWA / offline mode / service worker
- Level editor

---

## Core Data Model

```typescript
// Vehicle on the grid
interface Vehicle {
  id: string;
  color: string;        // matches passenger colors
  capacity: number;     // 4, 6, 8, or 12
  row: number;
  col: number;
  length: number;       // 2 or 3 (maps to capacity)
  orientation: 'H' | 'V';
  docked: boolean;      // currently at a bay?
  filled: number;       // passengers currently loaded
  departed: boolean;
}

// Person in queue
interface Person {
  color: string;
}

// Bay slot
interface Bay {
  vehicle: Vehicle | null;  // null = empty bay
}

// Full game state
interface GameState {
  vehicles: Vehicle[];
  queue: Person[];
  bays: [Bay, Bay, Bay, Bay];  // exactly 4
  moves: number;
}
```

---

## UI Layout (Mobile-First)

```
┌──────────────────────────┐
│     [Game Title]    ⚙    │
├──────────────────────────┤
│                          │
│     ┌─┬─┬─┬─┬─┬─┐       │
│     │ │🟦│🟦│ │ │       │
│     ├─┼─┼─┼─┼─┼─┤       │
│     │🔴│🔴│ │ │🟩│       │  ← 6×6 Grid
│     ├─┼─┼─┼─┼─┼─┤       │    (Canvas)
│     │🟨│ │ │ │🟩│       │
│     ├─┼─┼─┼─┼─┼─┤       │
│     │🟨│ │ │ │🟩│       │
│     ├─┼─┼─┼─┼─┼─┤       │
│     │ │ │ │ │ │ │       │
│     ├─┴─┴─┴─┴─┴─┤       │
│     │🚪 🚪 🚪 🚪│  ← Bays│
│     └───────────┘       │
├──────────────────────────┤
│ Queue: 🔴🔴🔴🔵🔵🟢🟡🟡 │  ← Shows 10-20
│        🔴🟢🟡🟡🟡🔵🔵🔵 │    people ahead
├──────────────────────────┤
│  Moves: 12    [↺ Reset]  │
└──────────────────────────┘
```

**Controls:**
- Tap vehicle → highlights it
- Swipe left/right/up/down (along vehicle axis) → slides
- OR: Tap vehicle → tap destination cell
- Vehicle auto-docks when it reaches a bay cell
- Auto-loading happens immediately on dock

---

## Level JSON Format

```json
{
  "id": "easy_01",
  "tier": "easy",
  "seed": 42,
  "difficulty": 8,
  "grid": {
    "width": 6,
    "height": 6,
    "bays": [5, 11, 17, 23]  // cell indices for 4 bays
  },
  "vehicles": [
    {"id": "red_bus", "color": "red", "capacity": 8, "row": 0, "col": 2, "length": 3, "orientation": "H"},
    {"id": "blue_car", "color": "blue", "capacity": 4, "row": 2, "col": 0, "length": 2, "orientation": "H"},
    {"id": "green_truck", "color": "green", "capacity": 12, "row": 1, "col": 4, "length": 3, "orientation": "V"},
    {"id": "yellow_van", "color": "yellow", "capacity": 6, "row": 3, "col": 0, "length": 2, "orientation": "V"}
  ],
  "queue": [
    {"color": "red"}, {"color": "red"}, {"color": "red"}, {"color": "red"},
    {"color": "blue"}, {"color": "blue"}, {"color": "blue"}, {"color": "blue"},
    {"color": "green"}, {"color": "green"}, {"color": "green"},
    {"color": "yellow"}, {"color": "yellow"}
  ],
  "minMoves": 8
}
```

---

## Difficulty Tiers

| Tier | Colors | Vehicles | Queue Length | Target Moves | Bay Pressure |
|---|---|---|---|---|---|
| **Easy** | 2 | 3–4 | 8–12 people | 5–12 | Low — obvious matches |
| **Hard** | 3 | 5–7 | 15–20 people | 13–25 | Medium — requires sequencing |
| **Extreme** | 4 | 7–10 | 20–30 people | 26–45 | High — capacity mismatches force stalls |

---

## Generation Pipeline

```
Seed → Random Vehicle Placement → Validate (no full rows/cols)
     → Random Queue Generation → Validate (capacity ≥ demand per color)
     → BFS Solve → Classify difficulty
     → Export as level_N.json
```

**BFS state:** `(gridState, queueState, bayState)`
- Actions: slide any vehicle, or load passengers at occupied bay
- Win: queue empty AND all vehicles departed
- Lose: no legal actions AND queue not empty

---

## Technology Stack (MVP)

- **Single HTML file** with embedded CSS/JS
- **Canvas 2D** for grid rendering
- **Vanilla JS** — zero dependencies
- **Level data:** Embedded JSON or fetched from `levels/` directory
- **Deployment:** Static hosting (GitHub Pages)

---

## Mechanic Confirmation (from user)

- ✅ Rush Hour-style sliding: axis-locked, perpendicular blocking
- ✅ Cars drive **forward off the grid** to reach bays (not sideways to a single exit)
- ✅ Grid sliding + queue management + bay logistics = combined state space
- ✅ Forward blocking matters too (cars in same column block each other)
- ✅ Both sideways sliding AND perpendicular blocking are present

## Open Questions for Review

1. **Bay placement:** Bays are at the bottom edge. Only vertical cars can drive forward into bays directly. Horizontal cars must either: (a) reach a bay via a sideways exit, or (b) only serve as blockers/obstacles. Which?

2. **Can vehicles of same color share bays?** If a red bus (capacity 8) is partially filled with 3 reds and stalls, can a second red car dock at another bay and take remaining reds? **Recommendation: Yes** — adds strategic depth.

3. **What happens when queue runs out of a color mid-load?** Vehicle stays partially filled, bay blocked. This IS the lose-condition pressure.

4. **Can a stalled vehicle ever leave?** Only if the queue later produces more matching people. Since queue is FIFO and vehicle is stuck, this is unlikely. **Recommendation: Stalled vehicles are stuck forever** — core tension.

5. **Move counter: steps or slides?** Slides (variable-distance moves) feel more natural. A slide of 3 cells = 1 move.

6. **Grid size?** 6×6 fits Rush Hour conventions and is tractable for BFS generation. Larger grids explode combinatorially.
