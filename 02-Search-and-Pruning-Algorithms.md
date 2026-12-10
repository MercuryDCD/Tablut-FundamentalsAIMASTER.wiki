# 02 — Search & Pruning Algorithms

In Ashton Tablut, a typical board has 30 to 60 legal moves. Searching every sequence 6 plies ahead explores billions of boards, which exceeds a 60-second clock by orders of magnitude.

To reach Depth 13–18 on 4 vCPUs (`100M–340M` nodes per move at 60s), the search engine discards provably irrelevant subtrees without changing the optimal choice—achieving a measured **40.5x node pruning reduction** over raw alpha-beta.

This page explains `SearchEngine.java`, `MoveOrderer.java`, `QuiescenceSearch.java`, and `TacticalCutoffs.java` in full mathematical and algorithmic detail.

---

## 1. Core Search Framework (`SearchEngine.java`)

Engine constants fix the scoring scale and tree bounds:
* `INFINITY = 1_000_000`, `WIN_SCORE = 100_000`, `WIN_THRESHOLD = 99_000`
* `MAX_DEPTH = 32`, `DEFAULT_BRANCHING_FACTOR = 3.2`

### 1.1 Negamax with Alpha-Beta Pruning
White maximizes the board score, while Black minimizes it. Instead of duplicating code in separate `minValue` and `maxValue` routines, **Negamax** negates child scores and flips the bounds at each ply:

$$\text{negamax}(S, \alpha, \beta) = \max_{m \in \text{Moves}(S)} \bigl( -\text{negamax}(S', -\beta, -\alpha) \bigr)$$

* $S$: Current board state, and $S'$ is the child state produced by move $m$.
* $\alpha$: Best score the active player can already guarantee (**lower bound**).
* $\beta$: Best score the opponent allows before refusing this branch (**upper bound**).

Whenever a move returns `score >= beta`, the opponent already holds a strictly better option earlier in the tree and will never let play reach $S$. The loop terminates remaining siblings (**beta cutoff**).

### 1.2 Distance-to-Mate Scoring
When the search reaches a terminal state at `ply` steps from the root, it adjusts `WIN_SCORE = 100_000`:

```java
int score = (winner == myTurn) ? (WIN_SCORE - ply) : (-WIN_SCORE + ply);
```

* Subtracting `ply` ensures a faster **mate in 1** (`99,999`) beats a slower **mate in 5** (`99,995`).
* Adding `ply` to a losing score (`-99,995` beats `-99,999`) forces the losing side to delay defeat as long as possible, maximizing chances for an opponent error.

### 1.3 Iterative Deepening Search (IDS)
A fixed-depth search cannot survive a hard tournament clock: if the deadline hits mid-search, no complete root move is ready.

**Iterative Deepening** executes consecutive depth passes $d = 1, 2, 3, \dots, 32$. Every completed depth yields a fallback move, seeds the shared Transposition Table, and sorts `rootMoves` by depth-$d$ scores so depth $d+1$ prunes dramatically more branches.

---

## 2. Node Expansion Flow, Pruning & Extensions

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef entry fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef tt fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef pvs fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef qs fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef dec fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef cut fill:#7f1d1d,stroke:#ef4444,color:#fee2e2,stroke-width:1.5px

    A["pvs(depth,\nalpha, beta)"]:::entry --> B{"depth <= 0?"}:::dec
    B -- "Yes" --> C["Quiescence\nDelta + Escape"]:::qs
    B -- "No" --> D["Probe 2-Slot\nLockless TT"]:::tt

    D --> E{"TT Hit &\nDepth >= d?"}:::dec
    E -- "Valid Bound" --> F["Return Cached\nScore / Cutoff"]:::tt
    E -- "Miss/Shallow" --> G["Score Moves\nSingular +1"]:::pvs

    G --> I["selectBest\n(moveIndex)"]:::pvs
    I --> J{"First Move?\n(PV Candidate)"}:::dec
    J -- "Yes" --> K["Full Window\n-pvs(d-1)"]:::pvs
    J -- "No" --> LMR{"Late Quiet &\nKing Safe?"}:::dec

    LMR -- "Reduce R" --> L1["LMR Scout\n-pvs(d-1-R)"]:::pvs
    LMR -- "King Guard" --> L2["Full Scout\n-pvs(d-1)"]:::pvs

    L1 --> M{"Score > alpha?"}:::dec
    L2 --> M
    M -- "Fail High" --> N["Re-Search Full\n-pvs(d-1)"]:::pvs
    M -- "No" --> O["Keep alpha"]:::entry

    K --> P{"score >= beta?"}:::dec
    N --> P
    O --> P

    P -- "Beta Cutoff" --> Q["Store TT LOWER\nUpdate Killers\nReturn beta"]:::cut
    P -- "No" --> R["alpha = max\nStore EXACT/UP"]:::pvs
```

### 2.1 Principal Variation Search (PVS / NegaScout)
**Plain intuition:** With strong move ordering, the first candidate move is almost always best. Instead of paying full search cost for every remaining move, PVS sends a fast **null-window scout** $[-\alpha - 1, -\alpha]$ that asks a binary question: *"Can this move beat $\alpha$?"* Only if a move beats $\alpha$ (failing high inside $(\alpha, \beta)$) do we re-search it with the full window $[-\beta, -\alpha]$.

```java
if (i == 0 || !usePVS) {
    // Principal Variation candidate: full window
    score = -negamax(state, nextDepth, -beta, -alpha, ply + 1, nextExt);
} else {
    // Zero-width scout search: tests only whether move beats alpha
    score = -negamax(state, nextDepth, -alpha - 1, -alpha, ply + 1, nextExt);

    // Surprise fail-high inside (alpha, beta): re-search with full window
    if (score > alpha && score < beta && !stopped) {
        score = -negamax(state, nextDepth, -beta, -alpha, ply + 1, nextExt);
    }
}
```

**Concrete example:** Suppose move `i = 0` sets `alpha = +40` with `beta = +100`.
1. For move `i = 1`, PVS tests the null window `[-41, -40]`.
2. Almost all inferior moves fail low immediately (`<= +40`) after probing 1–2 refutations.
3. In Depth-5 controlled benchmarks, PVS reduced total nodes by **7.7%** and wall-clock time by **31.7%**.

### 2.2 Aspiration Windows
For depths $d \ge 4$, we already know the previous iteration's root score $S_{d-1}$. Instead of opening with $[-1{,}000{,}000, +1{,}000{,}000]$, the root narrows the initial search window:

$$[\alpha, \beta] = [S_{d-1} - \Delta, \; S_{d-1} + \Delta], \qquad \Delta = 120 \text{ centipawns}$$

* $S_{d-1}$: Final minimax root score from Depth $d - 1$.
* $\Delta$: Half-width (`120` cp, roughly 38% of a White soldier).

If the true score falls inside $(\alpha, \beta)$, tighter bounds prune far more aggressively. On any fail-low (`score <= alpha`) or fail-high (`score >= beta`), the root widens immediately to `[-\text{INFINITY}, +\text{INFINITY}]` and re-searches that depth cleanly.

### 2.3 Guarded Late Move Reductions (LMR)
Moves sorted late in an ordered list rarely beat the first move. For `depth >= 3` and `i >= 3`, late **quiet** moves are tested at reduced depth first:

$$R = \text{clamp}\!\left(1, \; d - 2, \; \left\lfloor 0.75 + \frac{\ln(d) \cdot \ln(i)}{2.25} \right\rfloor\right)$$

* $d$: Remaining depth at the current node.
* $i$: Move index in the sorted move list (`i >= 3`).

**Mandatory King-Proximity Safety Guard:** LMR **never** reduces a move (`R = 0`) when any tactical risk exists:
* The move moves the **King** or executes a **capture**.
* The King is currently threatened (`kingThreatenedAtEntry`) or steps within escape-corridor danger after the move.
* A singular tactical extension is active (`nextExt > extensions`).

If a reduced scout beats `alpha`, the engine immediately re-searches that move at full depth (`nextDepth`) before concluding.

### 2.4 Singular Tactical Extensions
Fixed-depth trees can miss forced tactics occurring 1 ply past the horizon. At interior nodes where `depth > 0`, `extensions < 1`, and `ply < MAX_DEPTH - 2`, `SearchEngine` and `ParallelSearchEngine` extend remaining depth by `+1` ply (`nextDepth = depth` instead of `depth - 1`) if:
1. **Single Legal Reply:** The active side has only 1 legal move (`numMoves == 1`), **or**
2. **Horizon King Crisis (`depth <= 2`):** Either Black faces a King outside the Throne with exactly `1` open escape corridor (`TacticalCutoffs.countKingEscapeCorridors == 1`), **or** White faces imminent custodian King danger (`WhiteHeuristics.evaluateKingVulnerability >= 4`).

The cumulative extension cap (`extensions < 1`, max `+1` ply along any path) prevents exponential search explosion while resolving forced tactical sequences cleanly.

### 2.5 Quiescence Search & Dynamic Delta Pruning (`QuiescenceSearch.java`)
**The Horizon Effect:** If search stops at Depth 0 right after White captures a pawn, a static evaluation scores White ahead even if Black captures White's King on the very next ply.

**Quiescence Search (QS)** continues past Depth 0 searching **strictly tactical moves** up to `MAX_QS_DEPTH = 6`:
1. **Stand-Pat Fail-Soft Bound:** Evaluates static score (`standPat`). If `standPat >= beta`, returns `standPat` directly (assuming the side to move can refuse bad trades).
2. **Dynamic Delta Pruning (`DELTA_MARGIN = 400`):** Instead of a rigid static margin, QS computes the largest single-pawn swing under the active weights:
   $$\text{maxPawnGain} = \max\bigl(w_{\text{whitePiece}} + w_{\text{whiteCaptured}}, \; w_{\text{blackPiece}} + w_{\text{blackCaptured}}\bigr)$$
   With the frozen weights (`316 + 198 = 514 cp`), `effectiveDelta = Math.max(400, maxPawnGain + 200) = 714 cp`. If `standPat + effectiveDelta < alpha`, quiet-capture branches are pruned fail-soft (`return standPat + effectiveDelta`).
3. **Tactical Bypass & `qsPly == 0` Escape Extension:** Delta pruning is turned **off** whenever `MIN_DISTANCE_TO_ESCAPE[kingSq] <= 2` (with King off Throne) or `isKingThreatened == true`. Additionally, strictly at root QS (`qsPly == 0`), quiet King slides ending at `MIN_DISTANCE_TO_ESCAPE[to] <= 2` are included to block escape horizon blindness without triggering QS tree blowup at `qsPly >= 1`.
4. **Full Tactical Sorting & Clock Poll:** `sortTacticalMoves` insertion-sorts all candidate tactical moves in place inside preallocated `qsScoreStack[qsDepth]` (`win > multi-capture > single capture > King advance/evasion > escort`), and checks `hardDeadlineMs` / `coordinator.stopped` every `1024` nodes (`(qsNodes & 1023) == 0`).

### 2.6 $O(1)$ Score-Bounded Analytic Cutoffs (`TacticalCutoffs.java`)
Before expanding nodes at the root or interior tree plies, `TacticalCutoffs.detectForcedTacticalMate(state, ply)` verifies three exact rules in constant $O(1)$ time:
1. **White 1-Ply Escape:** On White's turn, if the King is outside `e5` and `hasImmediateKingEscape` detects $\ge 1$ unobstructed ray to `IS_WIN_SQUARE_FOR_KING`, return `WIN_SCORE - (ply + 1)`.
2. **Black 1-Ply King Capture:** On Black's turn, if `hasImmediateKingCapture` detects any legal Black move capturing the King in 1 turn, return `WIN_SCORE - (ply + 1)`.
3. **Black Facing Unblockable 2-Corridor Fork:** On Black's turn with no 1-move capture, if the King outside `e5` commands `countKingEscapeCorridors >= 2`, Black can intercept at most 1 ray; White wins on the next ply, returning `-(WIN_SCORE - (ply + 2))`.

On any forced root win, the engine dispatches in **0–6 ms**, saving nearly 100% of the turn clock. *(Finding 1-move **setups** toward 2-corridor forks is separate and scored inside `WhiteHeuristics.computeKingSafeForks`.)*

---

## 3. Dynamic Effective Branching & Move Ordering

### 3.1 Dynamic Effective Branching Calibration ($b_{\text{eff}}$)
Iterative Deepening must predict whether Depth $d+1$ has enough time left based on Depth $d$'s duration $T_d$:

$$T_{d+1} \approx T_d \times b_{\text{eff}}$$

Static branching constants either waste clock on forced endgames or cause timeouts during wide middlegames. Starting at $d \ge 3$, `SearchEngine` and `ParallelSearchEngine` calibrate $b_{\text{eff}}$ via exponential smoothing:

$$b_{\text{eff}} \leftarrow 0.65 \, b_{\text{eff}} + 0.35 \cdot \text{clamp}\!\left(2.2, \; 3.5, \; \frac{T_d}{T_{d-1}}\right)$$

* $T_d, T_{d-1}$: Measured durations of the last two completed depths.
* On forced tactical endgames where move ordering prunes heavily ($T_d / T_{d-1} \approx 2.2$), $b_{\text{eff}}$ decreases toward `2.2`, allowing deeper plies.
* When branching widens ($T_d / T_{d-1} \ge 3.5$), $b_{\text{eff}}$ rises toward `3.5` so the soft cutoff triggers safely at `82%` of allocated time.

### 3.2 Five-Tier Move Ordering Cascade (`MoveOrderer.java`)
Alpha-beta reaches $O(b^{d/2})$ best-case efficiency only when strong moves are searched first:

| Tier | Move Classification | Score Priority | Description & Purpose |
| :---: | :--- | :--- | :--- |
| **1** | **Transposition Table Move** | `1,000,000` | Best move cached from prior depth or transposition |
| **2** | **Winning Moves** | `900,000` | King sliding directly to an escape square (`IS_WIN_SQUARE_FOR_KING`) |
| **3** | **Custodian Captures** | `850,000` (King) / `500,000` + `100,000 * count` | `SCORE_CAPTURE_KING` (`850k`) or capturing 1–3 enemy pawns |
| **4** | **Killer Moves** | `100,000` / `80,000` | Quiet moves that caused recent beta cutoffs at the same ply |
| **5** | **History & King Advance** | `0 .. 50,000` + King bonuses | `history[from][to] += depth * depth`, plus `(distFrom - distTo) * 4,000` escape advance and `slideDist * 500` King slide bonuses |

* **Lazy On-Demand Selection (`selectBest`):** Rather than sorting all 50 moves upfront ($O(N^2)$), `scoreMoves` scores moves in one linear pass $O(N)$, and `selectBest(moveIndex)` scans only `[moveIndex .. numMoves - 1]` to swap the best remaining move into slot `moveIndex`. Because move `0` or `1` triggers a beta cutoff over 80% of the time at cut-nodes, $>90\%$ of sorting work disappears.
* **Inter-Turn Persistence (`prepareNextSearch()`):** Between turns, history scores age by half (`>>>= 1`) and killer slots shift down by 2 plies (`killerMoves[p] = killerMoves[p + 2]`), retaining tactical refutation context across the match.
* **Root Minimax Sorting (`sortRootByScores`):** After each finished IDS depth, root moves are sorted by exact minimax scores so Depth $d+1$ preserves exact PV stability.

### 3.3 Root Anti-Hanging Move Tie-Breaker (`leavesFriendlyPieceHanging`)
Near-equal root candidates (within `ANTI_HANGING_TIE_TOLERANCE = 30` cp of `bestScoreThisDepth`) can hide 1-ply hanging piece blunders (*en prise*).

`leavesFriendlyPieceHanging(rootState, move)` detects new threats with zero heap allocations using `ThreadLocal<HangingContext>` and two 64-bit bitmasks (`maskLo`, `maskHi` covering 81 squares):
1. Marks all friendly pieces threatened **before** the candidate move (`preMask`).
2. Plays the move temporarily and marks all friendly pieces threatened **after** (`postMask`, plus any 1-ply opponent win).
3. Flags the move only if the moved piece itself hangs (`hungMoved`) or a previously safe friendly piece becomes newly exposed (`postMask & ~preMask != 0`), ignoring unrelated pre-existing threats.
4. When the top move flags as hanging, the root tests non-hanging candidates within `30` cp using a 1-ply null-window verification search around `threshold = bestScoreThisDepth - 30` (`-negamax(depth - 1, -threshold, -(threshold - 1))`) and picks the safest verified option.

---

## 4. Two-Fold Repetition, Capture Resets, and GHI Safety

Under Ashton Tablut rules, repeating the exact same board state **twice** causes a draw.

### 4.1 Tracking History & Irreversible Capture Reset (`lastCapturePly`)
The engine checks two Zobrist hash logs: `gameHistory[]` (real server moves) and `searchPath[]` (active recursive branch). Because capturing a piece reduces total piece count permanently, no position before a capture can ever repeat later.

Tracking `lastCapturePly` along the recursion lets `isRepetition` skip `gameHistory` whenever `lastCapturePly > 0` and scan `searchPath` strictly from `lastCapturePly` onward.

### 4.2 Graph History Interaction (GHI) Transposition Safety
**The GHI problem:** Position $P$ can be reached by two different transpositions: Path $A$ cycles back to an ancestor state (so $P$ evaluates as a draw), whereas Path $B$ is cycle-free (where $P$ is a forced win). Storing Path $A$'s cyclic draw score inside the global Transposition Table would poison Path $B$.

**The safeguard:** `SearchEngine` and `ParallelSearchEngine` increment `repetitionEventCounter` whenever a repetition occurs. Before saving an entry to the Transposition Table, each node verifies `repetitionEventCounter == repAtEntry`. If any cycle occurred inside its subtree, the score is marked path-dependent and **skipped from TT storage**.

---

## 5. Time Control Integration & 2-Slot Transposition Table

### 5.1 Two-Tier Time Management & Partial-Depth Adoption
* **Allocated Budget:** `allocatedTimeMs = timeoutMs * 0.96` (`57.6s` on a `60s` clock), leaving a `4%` safety margin (`2.4s`) for thread joins and TCP socket framing.
* **Tier 1 (Soft Cutoff at 82%):** Between depths, if `elapsed >= 0.82 * allocatedTimeMs` **and** `elapsed + 0.50 * (T_d * b_eff) > allocatedTimeMs`, Depth $d+1$ does not start.
* **Tier 2 (Hard Cutoff at 96%):** Every `4096` nodes (`(nodesVisited & 4095) == 0`), the search tests `System.currentTimeMillis() >= hardDeadlineMs` and sets `stopped = true`.
* **Verified Partial-Depth Root Adoption:** If the hard deadline interrupts Depth $d+1$ **after** `rootMoves[0]` completed and a non-hanging candidate achieved a full in-window PVS score (`alpha < bestScoreThisDepth < beta`), the engine safely adopts that deeper improvement instead of discarding partial work.

### 5.2 2-Slot Bucket Transposition Table (`2^23` Entries / 134 MB)
The shared Transposition Table organizes $2^{23}$ (`8,388,608`) entries into $2^{22}$ two-slot buckets:
* **Slot 0 (`2 * b`, Depth-Preferred):** Keeps deeper nodes; replaced only when `depth >= oldDepth` or stale (`oldAge != currentAge`). Displaced entries demote to Slot 1.
* **Slot 1 (`2 * b + 1`, Always-Replace):** Retains recent local transpositions without evicting deep strategic nodes. Probing inspects Slot 0 first, then Slot 1, normalizing mate distances (`WIN_THRESHOLD` adjustment via `scoreToTt`/`scoreFromTt`) relative to search `ply`.
