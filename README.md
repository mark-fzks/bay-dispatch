# Bay Dispatch — Game Design Research

> Deep research into sliding-block traffic puzzles, level generation algorithms, and competitive landscape to inform the design of Bay Dispatch.

## Research Documents

| # | Document | What It Covers |
|---|---|---|
| 1 | [Rush Hour Mechanics](research/01-rush-hour-mechanics.md) | Core mechanics, bitboard representation, move semantics, terminology, combinatorial explosion data, difficulty metrics, canonical state optimization |
| 2 | [Level Generation](research/02-level-generation.md) | Academic approaches (BDDs, full enumeration), Fogleman's 3-phase generation pipeline, adapted approach for Bay Dispatch (grid × queue × bays state space), difficulty factors |
| 3 | [Similar Games](research/03-similar-games.md) | Rush Hour, Unblock Me, Color Cars Slide Puzzle, Parking Jam/Car Jam, competitive positioning matrix |
| 4 | [MVP Design](research/04-mvp-design.md) | Recommended MVP scope, data model, UI layout, level JSON format, difficulty tiers, generation pipeline, technology stack, open questions for review |
| 5 | [**Corrected Mechanic**](research/05-corrected-mechanic.md) | Confirmed: Rush Hour-style sliding + forward exits to bays, perpendicular blocking, lane blocking, combined state space |

## Key Findings

### Market Position
**Bay Dispatch occupies a unique niche** — no existing game combines Rush Hour's sliding-block puzzle with color-matching passenger logistics and capacity management. The closest competitor (Color Cars Slide Puzzle) has only 50K downloads and poor ratings, suggesting a wide-open opportunity.

### Technical Feasibility
- 6×6 Rush Hour has ~27 billion possible states but only ~476K "interesting" puzzles
- Full enumeration takes ~3 hours (optimized C++), but seeded generation with BFS validation takes milliseconds per puzzle
- BFS works for combined state space: `grid × queue × bays` — tractable for pre-computation
- Difficulty is quantifiable via minimum-moves-to-solve

### Risk: State Space Explosion
The combined state space (grid × queue × bays) is larger than pure Rush Hour. The generation pipeline must be validated early — a spike task to implement BFS on the combined state and confirm it completes in reasonable time for typical puzzle sizes.

## Sources

- **Michael Fogleman:** "Solving Rush Hour, the Puzzle" (2018) — [article](https://www.michaelfogleman.com/rush/), [code](https://github.com/fogleman/rush)
- **CEUR-WS Vol-3204:** "Modeling and Solving the Rush Hour puzzle"
- **Jelle van Assema:** "On the Hardness of 6×6 Rush Hour"
- **101 Computing:** "Rush Hour Backtracking Algorithm" — [article](https://www.101computing.net/rush-hour-backtracking-algorithm/)
- **ArXiv 2410.15644:** "Procedural Content Generation in Games: A Survey with Insights on Emerging LLM Integration"

## Repository
- `main` branch: research documents (this)
- Future: game source code in a separate branch or repo

---

*Research conducted May 2026. Ready for review and feedback before MVP decomposition.*
