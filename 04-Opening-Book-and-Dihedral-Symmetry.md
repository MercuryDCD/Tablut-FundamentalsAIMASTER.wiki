# 04 — Opening Book & Dihedral Symmetry

During turns 1–6 of a Tablut match, the branching factor sits at its maximum (50–60 legal moves per ply). Searching to Depth 6 from scratch wastes clock budget and risks stepping into well-known opening traps.

`OpeningBook.java` replaces early search with an $O(1)$ hash-map lookup that returns pre-verified opening moves in under **0.01 ms**, saving nearly 100% of the turn clock for deep middlegame tactics.

---

## 1. Square Symmetry: 8× Coverage via the $D_4$ Dihedral Group

Because the $9 \times 9$ Ashton board (including the Throne, 4 camps, 16 escape squares, and starting setup) is completely square-symmetric, any opening along the North axis has identical strategic meaning when rotated or mirrored onto the South, East, or West axis.

Mathematically, these 8 transformations form the **Dihedral Group $D_4$**:
* **4 Rotations:** $0^\circ$ (identity), $90^\circ$ clockwise, $180^\circ$, and $270^\circ$ clockwise.
* **4 Reflections (Mirrors):** Horizontal flip (mirror columns), Vertical flip (mirror rows), Main diagonal ($y = x$), and Anti-diagonal ($y = -x$).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/d4_symmetry.svg" alt="Dihedral Symmetry Group D4 — 8-Fold Opening Book Compression" width="100%"/>
</p>

### 1.1 Precomputed `TRANSFORM` and `INVERSE_TRANSFORM` Matrices
Rather than running trigonometric math during a game, `OpeningBook.java` populates two static lookup tables `[8][81]` once at startup:

| Symmetry Index | Operation | Forward Coordinate $(r', c')$ from $(r, c)$ |
| :---: | :--- | :--- |
| **0** | **Identity ($0^\circ$)** | $(r, c)$ |
| **1** | **Rotate $90^\circ$ CW** | $(c, 8 - r)$ |
| **2** | **Rotate $180^\circ$** | $(8 - r, 8 - c)$ |
| **3** | **Rotate $270^\circ$ CW** | $(8 - c, r)$ |
| **4** | **Horizontal Reflection** (mirror columns) | $(r, 8 - c)$ |
| **5** | **Vertical Reflection** (mirror rows) | $(8 - r, c)$ |
| **6** | **Main Diagonal Reflection** | $(c, r)$ |
| **7** | **Anti-Diagonal Reflection** | $(8 - c, 8 - r)$ |

For each square `sq = coord(r, c)` and transformed square `targetSq = coord(newR, newC)`, the static initializer stores both maps in tandem (`TRANSFORM[sym][sq] = targetSq` and `INVERSE_TRANSFORM[sym][targetSq] = sq`).

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef state fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef sym fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef probe fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef dec fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef fast fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px

    RawState["Board State S"]:::state --> Loop["Loop k = 0..7\nD4 Symmetries"]:::sym

    subgraph D4["Precomputed TRANSFORM[k][sq] Lookup"]
        Loop --> Rot["4 Rotations\n0/90/180/270"]:::sym
        Loop --> Ref["4 Reflections\nH, V, D1, D2"]:::sym
    end

    Rot --> HashCalc["Zobrist Hash_k\nProbe Book"]:::probe
    Ref --> HashCalc

    HashCalc --> BestScan{"Global Match\nin 8 Views?"}:::dec
    BestScan -- "Hit (D4 Scan)" --> MapBack["Map Move via\nINV_TRANS[k]"]:::fast
    MapBack --> BestMove["Reply (ε=0.0)\nin < 0.01 ms"]:::fast
    BestScan -- "Miss" --> Fallback["4-vCPU Lazy\nSMP Search"]:::state
```

### 1.2 Global 8-Symmetry Scan & Inverse Projection
When `OpeningBook.addLine` registers a line, it stores each state's Zobrist hash directly in `Map<Long, List<BookEntry>> book` with ply-decayed priority `weight = Math.max(1, initialWeight - i * 5)` (unless a deeper entry is explicitly added with higher weight).

At runtime, `lookupMove(state)` scans **all 8 symmetries** globally (`sym = 0..7`) instead of returning on the first match (`sym = 0`), preventing rotated tactical lines from being shadowed:
1. Transforms `state` into orientation `sym` using `applyTransformation(state, transformed, sym)` and hashes it via `ZobristHash.computeInitialHash(transformed)`.
2. For each `BookEntry` matching that hash, projects the move back into real board squares and verifies legality:
   ```java
   int from = INVERSE_TRANSFORM[sym][Move.getFrom(entry.move)];
   int to   = INVERSE_TRANSFORM[sym][Move.getTo(entry.move)];
   int actualMove = Move.encode(from, to);
   if (isMoveLegal(state, actualMove)) { ... }
   ```
3. Deduplicates identical `actualMove` entries across symmetries, preserving the **highest `entry.weight`**.
4. Calls `selectMove(combined)`, which picks the top-weight move deterministically in tournament mode (`greedy = true`, `epsilon = 0.0`).

**Concrete example:** Line 0B stores `1. e4 -> d4` followed by `1... i4 -> e4` (weight `130`). If an opponent plays the $90^\circ$-rotated move `1. d5 -> d6`:
* Orientation `sym = 0` might match a lower-weight line (`95`), whereas `sym = 3` maps the board onto Line 0B (`130`).
* Scanning all 8 orientations selects weight `130`, projects `i4 -> e4` back through `INVERSE_TRANSFORM[3]`, and immediately executes the winning capture **`d1 -> d5`**.

### 1.3 Coverage & Footprint
* **29 canonical opening systems** (**41 `addLine` sequences** spanning turns 1 to 6).
* **117 canonical board states** stored in `HashMap` (`OpeningBook.size() == 117`).
* **936 $D_4$-symmetric positions** recognized in `< 0.01 ms`.

---

## 2. Opening Strategy, Counter-Lines & Safety Invariants

### 2.1 White Outer-Cross Sanitization (Avoiding Turn-1 Self-Hanging)
At Move 1, White's 8 soldiers lock all 4 orthogonal axes around `e5`.
* **Preferred Turn-1 Outer-Cross Openings (weight `145`):** Lines 10, 12, 14, and 17 clear outer cross defenders (`e7 -> f7`, `e7 -> d7`, `c5 -> c4`, `g5 -> g6`) so the King stays safe behind inner blockers while lateral lanes open.
* **Why Turn-1 inner-cross moves are sanitized out:** Advancing an inner defender like `1. e4 -> d4` leaves `e3` unguarded; Black immediately captures `e3` via `1... i4 -> e4` using the South camp (`e2/e1`) as an anvil.

### 2.2 Black Principles: Keep the Fronts & Rhombus Deployment
* **Keep the Fronts:** Camp doorway pawns (`e2, e8, b5, h5`) remain anchored on exits unless immediate defense requires sliding elsewhere.
* **Rhombus Blockade:** Flanking pawns move cleanly onto the 8-point ring (`b5 -> b3`, `h5 -> h7`, `e2 -> c2`, `e8 -> g8`), sealing White inside the central $5 \times 5$ area.

### 2.3 Selective `startPly` Filtering & Asymmetric Counter-Systems
When adding counter-lines against an opponent's inaccuracy, the engine must know **how to punish** the opponent's move without ever playing that mistake itself. `addLine(uciMoves, initialWeight, startPly)` advances moves `0 .. startPly - 1` on a scratch `FastState` without inserting them into `book`, saving entries **only** for `i >= startPly`:
* **Black Punishments (`startPly = 1`):** Lines 0A, 0B, and 0D store Black tactical captures (`i4 -> e4`, `b5 -> c5`, `h5 -> g5`) in response to unsafe White moves (`e4 -> d4`, `c5 -> c7`, `g5 -> g7`).
* **Empirical Peer Counter-Lines:** Include responses against early flank probes (`d1 -> d3` countered by `d4 -> c4` / `d5 -> d6` in Lines 25–26 at `startPly = 2`, and `f1 -> f4` countered by `d2 -> d3` in Lines 27–28 at `startPly = 4`).
* **Line 29 White Flank Counter-System vs. `1... e2 -> g2`:** Against `1. e7 -> f7, 1... e2 -> g2`, six graduated `addLine` calls with even-ply `startPly = 2, 4, 6` (weights `135, 145, 155`) teach White replies (`2. e6 -> c6`, `2. f5 -> f3`, `3. d5 -> d6`, `4. f5 -> f4` vs `b5b3`, `h5h7`, `e8c8`) while leaving Black's repertoire completely untouched.

### 2.4 The Throne Retention Invariant
Earlier lines moved the King voluntarily off `e5` on Move 3 (`e5 -> e4`). Benchmarks exposed a dual failure:
1. Inside `e5`, Black needs **4** attackers to capture the King; once on `e4`, Black needs only **2** attackers (or 1 plus the empty Throne/camp anvil).
2. Vacating `e5` activates `e5` as a permanent hostile capture anvil (`throneAnvilThreats`) splitting White's defense.

`OpeningBook.addLine` enforces a strict runtime invariant forbidding any opening move from `e5`:

```java
if (from == BoardConstants.THRONE) {
    throw new IllegalArgumentException("Suicidal opening move from Throne detected: " + uci);
}
```

---

## 3. Operational Modes & Offline Opening Tools

### 3.1 Tournament vs. Training Modes
* **Tournament Mode (`greedy = true`, default `epsilon = 0.0`):** Strictly deterministic selection of the highest-weight legal move across all 8 symmetries (`epsilon > 0.0` enables optional $\varepsilon$-greedy secondary exploration).
* **Self-Play Tuning Mode (`greedy = false`):** Samples moves randomly with probability proportional to `entry.weight` (`Math.max(1, weight)`), generating diverse realistic middlegames for offline SPSA training.

### 3.2 Offline Expansion Tools (`BookBuilder.java` & `scripts/mine_openings.py`)
* **`BookBuilder.java`:** Runs 4-thread `ParallelSearchEngine` continuations (Depth 6–7) from canonical openings and prints verified `addLine(...)` snippets.
* **`scripts/mine_openings.py`:** Parses official referee server logs (`logs/*_server.log`), aggregates canonical $D_4$ trajectories up to `--max-plies 6`, computes win rates, and emits sanitized `addLine(...)` candidates above `--min-winrate 0.70` validated against the Throne retention rule:
  ```bash
  python scripts/mine_openings.py --logs-dir logs --max-plies 6 --min-winrate 0.70
  ```
