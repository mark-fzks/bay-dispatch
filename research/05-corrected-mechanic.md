# Bay Dispatch — Corrected Game Mechanic

> *Updated after user clarification — this IS Rush Hour-style sliding, but with forward exits, bays, passengers, and capacity management.*

---

## Core Mechanic

### Grid & Sliding
- **6×6 grid**, Rush Hour-style
- Vehicles occupy 2–3 consecutive cells
- Horizontal vehicles slide **left/right** only
- Vertical vehicles slide **up/down** only
- **Perpendicular blocking:** a horizontal car blocks vertical movement through its cells, a vertical truck blocks horizontal movement through its cells
- **Forward blocking:** a car in front blocks the car behind (same lane/column)

### Vehicles
- Each vehicle has a **color** and a **capacity** (4, 6, 8, or 12)
- Capacity maps to size: 4/6 → 2-cell, 8/12 → 3-cell
- Vehicles are visible on the grid — you slide them to navigate toward the bays

### Bays
- **4 loading bays** at the front/bottom edge of the grid
- A bay is a designated cell where vehicles dock
- To use a bay: slide a vehicle so it aligns with the bay cell, then it **drives forward** off the grid into the bay

### Passenger Queue
- **~20 people visible** at the front
- Each person has a **color** matching vehicle colors
- People board in FIFO order — only the front person can be picked up
- Queue advances as people are removed

### Loading & Departure
- Vehicle at bay → matching-color people from queue front board automatically
- Boards up to vehicle capacity
- **Full vehicle** → departs entirely, bay frees up ✅
- **Partial vehicle** → stays at bay, occupies that slot 🚫

### Win / Lose
- **Win:** Queue empty + all vehicles departed
- **Lose:** Front person's color unmatched by any vehicle at bays AND all 4 bays occupied by stalled partial-load vehicles

---

## Example Turn

```
Grid (6×6) — vertical cars drive ↓ to bays:

    0 1 2 3 4 5
   ┌─┬─┬─┬─┬─┬─┐
 0 │ │ │🔵│🔵│ │ │   🔵 Bus (cap 8, H, row 0)
   ├─┼─┼─┼─┼─┼─┤   🔴 Car (cap 4, H, row 2)  
 1 │ │🔴│  │  │🟢│
   ├─┼─┼─┼─┼─┼─┤   🟢 Truck (cap 12, V, col 4)
 2 │🟡│🔴│  │  │🟢│
   ├─┼─┼─┼─┼─┼─┤   🟡 Van (cap 6, V, col 0)
 3 │🟡│ │  │  │🟢│
   ├─┼─┼─┼─┼─┼─┤
 4 │ │ │  │  │ │ │
   ├─┼─┼─┼─┼─┼─┤
 5 │ │🚪│🚪│🚪│🚪│   ← 4 bays at bottom
   └─┴─┴─┴─┴─┴─┘

Queue: 🔴🔴🔴🔴🔵🔵🔵🔵🔵🟢🟢🟢🟡🟡🟡🟡🟡🟡...
```

**Problem:** The 🔵 bus needs to reach a bay, but 🟢 truck blocks its down-path. The 🔴 car is blocked by 🟡 van ahead of it. Must clear blockers.

**Solution skeleton:**
1. Slide 🟡 van sideways to free 🔴 car
2. Slide 🔴 car down to bay → load 4 reds → **departs** (bay 1 frees)
3. Slide 🟢 truck left to free 🔵 bus
4. Slide 🔵 bus down to bay → load 8 blues → **departs**
5. ...continue until queue empty

---

## Key Differences from Classic Rush Hour

| Aspect | Classic Rush Hour | Bay Dispatch |
|---|---|---|
| Goal | Move red car to single exit on right | Clear all passengers through any bay |
| Vehicle roles | One primary car, others are obstacles | ALL vehicles are functional (can load passengers) |
| Exit mechanic | Car reaches rightmost cell on row 2 | Car reaches bay cell, then drives forward off grid |
| State complexity | Grid only | Grid + queue + bay occupancy |
| Lose condition | None (just stuck) | Bay deadlock — irreversible failure |
| Difficulty metric | Min moves to exit red car | Min moves to clear queue + bay management |

---

## Difficulty Factors

1. **Grid navigation** (Rush Hour complexity):
   - Number and arrangement of vehicles
   - Depth of perpendicular blocking chains
   - How many vehicles must be moved to free a target vehicle

2. **Queue matching** (new):
   - Color diversity vs vehicle diversity
   - Queue order constraints (FIFO)
   - Capacity mismatches (e.g., 12-cap vehicle, only 3 matching people in near queue)

3. **Bay pressure** (new):
   - How many partial loads before all bays clog
   - Sequencing: which vehicle to free first based on queue AND grid accessibility
   - Tradeoff: extract easy-to-reach "wrong color" vehicle vs clear path to hard-to-reach "right color" vehicle
