# Rush Hour Mechanics — Reference Analysis

> Source: Michael Fogleman, "Solving Rush Hour, the Puzzle" (July 2018)
> URL: https://www.michaelfogleman.com/rush/
> Code: https://github.com/fogleman/rush

## Core Mechanics

### Grid
- **6×6 board**, 36 cells
- Pieces are **axis-locked**: horizontal pieces move only left/right, vertical only up/down
- Pieces occupy 2 or 3 consecutive cells along their axis
  - "Cars" = 2-cell pieces
  - "Trucks" = 3-cell pieces
- The **primary piece** (red car) is always horizontal, 2 cells, on row 2 (exit row)
- Goal: primary piece reaches the exit on the right edge

### Move Semantics
- **Step**: moving a piece by exactly one cell
- **Move**: moving a piece by N steps at once (the standard user action)
- All moves are **reversible** — the state space forms an undirected graph
- A **cluster** is the connected component of all mutually reachable states

### Adding Walls
- Walls are **fixed, single-cell obstacles** — not in original Rush Hour, but common in digital clones
- Walls dramatically increase puzzle complexity
- Fogleman's database includes up to 2 walls

---

## Terminology

| Term | Definition |
|---|---|
| Primary Piece | The "red car" — must reach the exit. Always 2-cell horizontal on row 2 |
| Goal State | Primary piece at the rightmost position on its row (doesn't need to "exit," just reach |
| Unsolved State | A state maximally far from any goal — no move can make it harder |
| Minimal Puzzle | Every piece matters — removing any piece changes the solution |
| Cluster | Connected component of mutually reachable states |
| Canonical State | The "least" state in a cluster (by bitboard comparison), used to deduplicate |

---

## Interesting Puzzle Rules (Fogleman's Criteria)

A puzzle is "interesting" (worth keeping in the database) if:

1. **No full row/col of same orientation** — horizontal pieces can't fill an entire row, vertical can't fill an entire column. These form immovable walls. Not fun.
2. **Only primary piece on exit row** — no other horizontal piece may appear on row 2. Otherwise other cars could exit too.
3. **One entry per cluster** — no two database entries should be reachable from each other
4. **Fully unsolved** — the entry state cannot be made harder by any move
5. **Minimal** — every piece is necessary; removing any piece alters the solution
6. **Complete** — every cluster satisfying rules 1-5 is included

---

## Combinatorial Explosion

| Board Size | Time to Solve* | Interesting Puzzles | Total States | States (1 Wall) |
|---|---|---|---|---|
| 4×4 | 0.01s | 32 | 9,303 | 43,927 |
| 5×5 | 6.2s | 1,730 | 6,795,363 | 51,444,144 |
| **6×6** | **3h 10m** | **476,118** | **27,103,652,325** | **287,592,039,683** |
| 7×7 | ??? | ??? | ??? | ??? |

*\* iMac 3.4 GHz Intel Core i5 (4 cores)*

**Key insight:** ~27 billion possible 6×6 states, but only ~476K "interesting" puzzles (0.0018%). 
Even so, the hardest puzzle requires **51 moves** (no walls). With 1 wall: **60 moves**.

---

## Bitboard Representation

Fogleman uses 64-bit integers for bitboards (36 squares fit in 64 bits):

```
00 01 02 03 04 05
06 07 08 09 10 11
12 13 14 15 16 17
18 19 20 21 22 23
24 25 26 27 28 29
30 31 32 33 34 35
```

Three bitboards per state:
- `All` — every occupied cell
- `Horz` — cells occupied by horizontal pieces
- `Vert` — cells occupied by vertical pieces

**Why separate Horz/Vert:** The less-than comparison for canonical state uses them. Without separation, two different states could have the same `All` mask.

---

## Move Generation & Validation

### Checking if a piece can move left:
```python
(((Horz >> 1) & ~RightColumn) | (Vert >> 6)) & ~All
```
- Shift horizontal mask right by 1 → emulates moving left
- Must clear the rightmost column (bits wrap around)
- Shift vertical mask down by 6 (board width) → emulates moving up
- `& ~All` → removes cells blocked by other pieces
- Result non-zero → some piece can move

### Enumerating All Possible Boards
For each row, the valid horizontal piece placements are combinations of 2-pieces and 3-pieces. Then columns are enumerated, checking collisions with the progressive bitboard. As soon as a collision is found, that subtree is pruned.

---

## Difficulty Quantification

Fogleman uses **minimum moves to solve** as the difficulty metric:
- The most common puzzle difficulty is **11 moves**
- Hard puzzles (40+ moves) are rare — exponential drop-off
- Difficulty histogram follows a roughly normal distribution
- Hardest documented: 51 moves (0 walls), 60 moves (1 wall), 58 moves (2 walls)

**Other potential difficulty factors** (not used by Fogleman):
- Number of dead-end branches in the cluster graph
- Bottleneck nodes (must-pass states)
- Cluster size (larger cluster = more options = potentially easier)
- Graph diameter / eccentricity of the start state
