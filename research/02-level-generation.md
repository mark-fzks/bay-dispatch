# Level Generation Approaches for Sliding-Block Puzzles

## Academic Approaches

### Procedural Generation of Rush Hour Levels (CEUR-WS, Vol-3204)
- Paper: "Modeling and Solving the Rush Hour puzzle"
- Uses **Binary Decision Diagrams (BDDs)** to find hard initial configurations
- Focuses on number of "steps" (unit moves) rather than "moves" (variable-distance slides)
- Fogleman critique: steps-based difficulty is "unnatural" — players think in moves, not unit steps

### On the Hardness of 6×6 Rush Hour (Jelle van Assema)
- Explored the **entire configuration space** of 6×6 Rush Hour
- Took ~100 hours to run
- Fogleman's improved version: ~3 hours (C++, bitboards, canonical state optimization)

### Rush Hour Complexity
- Rush Hour is **PSPACE-complete** in the general case (N×N board)
- 6×6 is tractable but combinatorially massive
- Any solver/generator needs aggressive pruning

---

## Fogleman's Generation Approach (Recommended Reference)

### Phase 1: Enumerate All Candidate States
1. For each row, generate all valid horizontal piece placements (combinations of 2-cell and 3-cell pieces)
2. For the exit row (row 2): only the `[2]` placement is allowed (just the primary car)
3. For each column, generate vertical placements
4. Use progressive bitboards to check collisions — prune subtree immediately on collision
5. Apply canonical state check: if any piece can move up or left, skip this state (it's not the representative)

### Phase 2: Cluster Analysis per Candidate
For each candidate state:
1. **Solve**: BFS/DFS from the state to find all reachable states. If no goal state reachable → discard (unsolvable)
2. **Find hardest unsolved state**: BFS from all goal states backward → find state with max distance
3. **Check minimality**: Remove each piece one at a time, re-solve. If solution changes → keep the piece. If solution unchanged → piece is unnecessary → discard puzzle
4. **Check canonical**: The start state must be the "least" in its cluster (by bitboard comparison)

### Phase 3: Filter & Export
- Keep only puzzles passing all criteria
- Sort by difficulty (minimum moves)
- Export as 36-character board strings

---

## Simplified Generation for "Bay Dispatch"

Our game adds extra dimensions Rush Hour doesn't have:
- Multiple vehicle **colors** (not just one "primary")
- Vehicle **capacities** (4, 6, 8, 12)
- A **queue** of colored passengers
- **Loading bays** where vehicles dock
- **Win condition**: clear the queue (not just exit one car)
- **Lose condition**: bay deadlock

### Proposed Hybrid Approach: Generate → Place → Validate

```
for each difficulty tier:
    for level_num in 1..20:
        seed = base_seed + level_num
        while not valid:
            1. Place vehicles on grid (seeded RNG)
               - Respect capacity → size mapping
               - Assign colors to vehicles
            2. Generate passenger queue
               - Colors match vehicle colors
               - Total people per color ≤ total capacity of that color
            3. Solve the combined puzzle:
               - BFS over (grid_state, queue_state, bay_state)
               - Grid moves: standard Rush Hour sliding
               - Dock/Load actions: when vehicle at bay
               - Win: queue empty + all vehicles departed
               - Lose: deadlock (no legal action + queue not empty)
            4. Classify by solution length
            5. If difficulty in target range → keep
            6. Else → next seed
```

### Key Differences from Pure Rush Hour

| Aspect | Rush Hour | Bay Dispatch |
|---|---|---|
| Goal | Move red car to exit | Clear passenger queue |
| Vehicle roles | One primary, others are obstacles | All vehicles are functional (can dock/load) |
| State space | Grid only | Grid × queue × bays |
| Win condition | Single-cell check | Multi-step logistics resolution |
| Difficulty metric | Min moves to win | Min moves to win + queue management complexity |

### Difficulty Factors for Bay Dispatch

1. **Grid complexity** (inherited from Rush Hour):
   - Number of vehicles
   - Depth of blocking chains
   - Number of dead-end branches

2. **Queue management complexity** (new):
   - Color diversity in queue
   - Mismatch between queue order and vehicle accessibility
   - Capacity mismatches (e.g., 12-capacity vehicle with only 3 matching passengers in queue)
   - Bay pressure (how quickly bays fill with partial loads)

3. **Combined complexity**:
   - Must free a specific-colored vehicle from the grid while managing bay state
   - Tradeoffs: free vehicle A now (easier grid move) vs free vehicle B (better queue match)
