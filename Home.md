# DajeGeppetto — Ashton Tablut Engine Technical Wiki

Welcome to the technical documentation for **DajeGeppetto**, an autonomous Ashton Tablut engine built for the UNIBO Tablut Challenge (A.A. 2026/2027).

This wiki explains every subsystem at full technical depth. Every section starts with the plain core intuition, then presents the exact data structures, mathematical formulas, edge cases, and Java implementation.

The engine is written in zero-allocation Java 9+ (`VarHandle` concurrency, primitive arrays, stack-allocated undo structs) and runs strictly on CPU inside a restricted Linux Virtual Machine (4 vCPUs, 8 GB RAM, 30 GB disk, no GPU, and no internet access).

---

## 1. Ashton Tablut: Rules and Board Topology

Ashton Tablut is an asymmetric Nordic board game played on a $9 \times 9$ grid (81 squares, labeled `a1` to `i9`). An outnumbered defending garrison tries to escort its King to the edge, while a larger attacking army tries to surround and capture the King.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/ashton_board.svg" alt="Ashton Tablut Official 9x9 Board Topology &amp; Starting Setup" width="100%"/>
</p>

### 1.1 The Two Teams
* **White (Defenders):** 1 King ($K$) starts at the center Throne (`e5`, index `40`), guarded by 8 White soldiers ($W$) arranged in an orthogonal cross (`d5, f5, e4, e6, c5, g5, e3, e7`). White wins immediately when the King steps onto any perimeter **Escape square**.
* **Black (Attackers):** 16 Black soldiers ($B$) start inside 4 outer encampments (4 soldiers per camp). Black wins immediately by capturing the White King.

### 1.2 Special Squares and Geometric Barriers
1. **The Castle / Throne (`e5`, square `40`):**
   * Only the King may occupy the Throne at the start of the game.
   * Once the King vacates `e5`, no piece (not even the King) may step onto or pass through it again.
   * An empty Throne blocks sliding movement and acts as a hostile wall (**anvil**) for captures on both teams.
2. **The Citadels / Camps (16 squares):**
   * **North (Camp ID 0):** `d9, e9, f9, e8` — **South (Camp ID 1):** `d1, e1, f1, e2`
   * **West (Camp ID 2):** `a4, a5, a6, b5` — **East (Camp ID 3):** `i4, i5, i6, h5`
   * White pieces may never enter or cross any camp square.
   * Black soldiers may move freely within their starting camp before leaving it. Once a Black soldier steps outside its camp (`CAMP_ID == -1`), it may never re-enter any camp.
   * Camps act as hostile capture walls against adjacent enemy pieces, with an official Ashton asymmetry: Black treats **all 16** camp squares as capture anvils, whereas White treats only the **12 non-entrance** camp squares (`IS_CAMP_ANVIL`, excluding the 4 camp doorways `a5, i5, e1, e9`) as capture anvils.
3. **Escape Squares (16 official exits + 4 corners = 20 perimeter win squares):**
   * The 16 official escape squares sit on the outer border excluding corners and camps: `b1, c1, g1, h1`, `b9, c9, g9, h9`, `a2, a3, a7, a8`, and `i2, i3, i7, i8`.
   * Under `GameAshtonTablut` rules, reaching row 0, row 8, col 0, or col 8 wins for White; therefore `BoardConstants.IS_WIN_SQUARE_FOR_KING` flags all 20 non-camp perimeter squares (16 escapes + 4 corners `a1, i1, a9, i9`, though any path to a corner already passes through an escape square).

### 1.3 Movement, Custodian Captures, Draw, and Stalemate
* **Orthogonal Sliding Movement:** Every piece moves horizontally or vertically like a chess rook across any number of unoccupied legal squares. Jumping over pieces, the Throne, or forbidden camps is illegal.
* **Active Custodian Capture:** An enemy soldier is captured when your move sandwiches it along a row or column between two hostile squares (two of your pieces, or one of your pieces and a hostile anvil). Voluntary passive entry between two enemy pieces does **not** trigger a capture.
* **Special King Capture Rules:**
  * **Inside the Throne (`e5`):** Black must occupy all **4 orthogonal neighbors** (`e6, e4, d5, f5`).
  * **Adjacent to the Throne (`e4, e6, d5, f5`):** Black must occupy all **3 remaining free orthogonal sides** (the Throne serves as the 4th hostile side).
  * **Open Field (anywhere else):** Black captures the King via standard 2-sided custodian capture (2 Black soldiers, or 1 Black soldier + Throne/Camp anvil).
* **Repetition Draw & Stalemate:** Repeating the exact same board state (piece layout + active turn) **twice** ends the game in an immediate draw. Having zero legal moves on your turn loses by stalemate.

---

## 2. Decision & Search Pipeline (Big Picture)

When `Server.jar` broadcasts a new board state on the engine's turn, DajeGeppetto selects its move through three latency-tiered stages:

1. **Instant Opening Book (< 0.01 ms):** During turns 1–6, `OpeningBook` scans all 8 symmetries of the $D_4$ dihedral group and replies immediately with the highest-weight verified move ($\varepsilon = 0.0$ deterministic mode), preserving 100% of the clock budget.
2. **Analytic Forced-Mate Shortcut (0–6 ms):** `TacticalCutoffs` checks in $O(1)$ time if the King has $\ge 1$ unblocked escape corridor, if Black has a 1-move King capture, or if the King outside `e5` commands an unblockable 2-corridor fork.
3. **Multi-Core Iterative Deepening Search (4 vCPUs):** Otherwise, 4 worker threads run lockless Lazy SMP Iterative Deepening (`depth = 1..32`) with Principal Variation Search, guarded Late Move Reductions, Singular Extensions, Quiescence Search, and a shared 134 MB 2-slot Transposition Table until the two-tier time manager halts the search.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef io fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef fast fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef search fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef eval fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef decision fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px

    A["Referee TCP\nPort 5800/5801"]:::io --> B["Agent Client\n4-Byte Framing"]:::io
    B --> C["StateAdapter\nJSON -> State"]:::io
    C --> TC["TacticalCutoff\nO(1) Mate/Fork"]:::fast
    TC -- "No Forced Win" --> D["ParallelEngine\n4-vCPU SMP"]:::search

    subgraph Pipeline["Decision & Search Pipeline"]
        D --> E{"OpeningBook\nD4 Probe?"}:::decision
        E -- "Book Hit" --> F["Instant D4\n<0.01ms · ε=0"]:::fast
        E -- "Miss" --> G["IDS Search\nPVS + LMR"]:::search
        G --> H["MoveOrderer\nTT>Win>Cap>Kil"]:::search
        H --> I["FastState\nbyte[81] Undo"]:::search
        I <--> J[("2-Slot TT\n134MB Lockless\nVarHandle XOR")]:::search
        G --> K["Quiescence\nDelta + Escape"]:::eval
        K --> L["HeuristicEval\n24 Weights\n1-Pass Fusion"]:::eval
    end

    TC -- "Win (< 5 ms)" --> M["Send Action\nPark (0% CPU)"]:::io
    F --> M
    G --> M
    M --> A
```

---

## 3. Engine Specifications at a Glance

| Component | Architecture & Implementation Detail | Measured Performance |
| :--- | :--- | :--- |
| **State Representation** | Flat `byte[81]` board array + stack-allocated `UndoInfo` (`captured[3]`) + incremental 64-bit Zobrist hash | **85,048,952 NPS** (raw Depth-4 Perft: `19,159,224` nodes in `0.22s`) |
| **Tree Search** | Negamax $\alpha$-$\beta$, IDS (Depth 13–18 @ 60s), PVS, Aspiration Windows ($\Delta = 120$), Guarded LMR, Singular Extensions (`cap < 1`), Root Anti-Hanging Tie-Breaker | **>25,000,000 NPS** (`100M–340M` nodes/move @ 60s) |
| **Tactical Cutoffs** | $O(1)$ analytic 1-ply win and unblockable 2-corridor escape fork cutoff (`TacticalCutoffs.java`) | **0–6 ms** zero-search mate dispatch |
| **Transposition Table** | $2^{23}$ entries (`134 MB`) in $2^{22}$ two-slot buckets (Slot 0 Depth-Preferred + Slot 1 Always-Replace), Hyatt Lockless XOR via `VarHandle` opaque access + memory fences | **134 MB RAM**, 0 mutex locks, 0 torn reads, `probeRaw` TOCTOU-free |
| **Opening Book** | Global 8-symmetry $D_4$ best-weight scan, deterministic greedy ($\varepsilon = 0.0$): 29 canonical systems, 41 `addLine` sequences, 117 canonical / 936 symmetric states, `startPly` counter-lines, Throne invariant | **< 0.01 ms** lookup latency |
| **Heuristics** | 24 SPSA-tuned features (`S2B_d5_all_best`; 21 active orthogonal dimensions after SVD audit), single-pass 81-square loop fusion, zero-centered draw contempt | **30,940,593 evals/sec** on 1 core |
| **Concurrency** | Lazy SMP across 4 vCPUs (staggered depths + top-5 root swaps), forced-loss-protected `isBetterWorkerResult`, `timeSafetyRatio = 0.96` (`82%` soft cutoff + partial-depth adoption) | **3.85x speedup** on 4 vCPUs; **0.0% CPU** on opponent turn |
| **Memory Pressure** | Zero heap allocations inside search, quiescence, move generation, and evaluation loops | **0 bytes/sec** GC churn |
| **Move Ordering** | 5 tiers (TT Move > Win > Captures > Killers > History + King Advance/Slide) + lazy on-demand `selectBest` + root minimax sorting | **40.5x** node pruning reduction |
| **Quiescence Search** | Stand-pat fail-soft cutoff, dynamic delta margin (`714 cp` with frozen weights), tactical King bypass, `qsPly == 0` distance-$\le 2$ quiet extension, full in-place tactical sort | Resolves horizon traps up to `MAX_QS_DEPTH = 6` |
| **Verification** | 8 core certification suites (`verify_local.ps1` / `verify_vm.sh`), 12 pipeline suites, 17 Java test classes total, offline VM checklist | Frozen for UNIBO submission |

---

## 4. Wiki Navigation

1. [**01 — State Representation & Bit Architecture**](01-State-Representation-and-Bit-Architecture): Flat `byte[81]` board layout, `FastState` fields, `MoveGenerator` rook-ray & citadel rules, 32-bit packed `Move`, stack `UndoInfo`, Ashton captures, and 64-bit Zobrist XOR hashing.
2. [**02 — Search & Pruning Algorithms**](02-Search-and-Pruning-Algorithms): Negamax $\alpha$-$\beta$, distance-to-mate scoring, PVS, Aspiration Windows, Guarded LMR, Singular Extensions, Quiescence dynamic delta pruning, $O(1)$ `TacticalCutoffs`, $b_{\text{eff}}$ branching calibration, lazy `MoveOrderer`, `leavesFriendlyPieceHanging`, GHI safety, and 2-slot TT mechanics.
3. [**03 — Heuristics & Domain Knowledge**](03-Heuristics-and-Domain-Knowledge): Full 24 calibrated weights, 20-exit geometry, 8-point Rhombus closure/endgame rules, `SAFE_FORKS`, `evaluateKingVulnerability` 3-zone severity math, shield cohesion vs quadratic dispersion, empty-Throne anvils on both sides, SVD collinearity audit, single-pass fusion, and zero-centered contempt.
4. [**04 — Opening Book & Dihedral Symmetry**](04-Opening-Book-and-Dihedral-Symmetry): $D_4$ group symmetries, `TRANSFORM` / `INVERSE_TRANSFORM` index math, global 8-orientation lookup & weight merge, outer-cross sanitization, `startPly` counter-lines (Line 0A–0D & Line 29), Throne retention invariant, and `BookBuilder` / `mine_openings.py`.
5. [**05 — Concurrency & Lazy SMP**](05-Concurrency-and-Lazy-SMP): Lazy SMP vs YBW trade-offs, `2^23` 2-slot bucket replacement/promotion/demotion policy, `VarHandle` opaque access + `loadLoadFence`/`storeStoreFence` Hyatt XOR locklessness, TOCTOU-safe `probeRaw`, ply-normalized mate storage, worker diversification, `isBetterWorkerResult`, and 0% opponent-turn CPU.
6. [**06 — Offline Tuning Pipeline (SPSA)**](06-Offline-Tuning-Pipeline-SPSA): Zero-allocation `HeadlessTournament` (`ThreadLocal<EngineContext>`), Paired CRN seeding, Finite-Difference vs SPSA cost proof, gain schedules ($\alpha, \gamma, A$), Black non-regression gate, 4-stage Depth-5/6 curriculum (`38,668` games), `train_overnight.py`, atomic `os.replace`, `apply_weights.py`, `AblationStudy`, and SVD covariance audit.
7. [**07 — Protocol, CLI & Execution**](07-Protocol-CLI-and-Execution): 4-byte Big-Endian TCP framing, `StateAdapter` 2D-to-1D conversion, capture-triggered `historyCount = 0` server sync, bitwise `& 4095` deadline polling, `timeSafetyRatio = 0.96` & `82%` dynamic cutoff, 0% CPU socket blocking, `runmyplayer.sh`, and full local test/match/tournament scripts.
8. [**08 — VM Deployment & Verification Guide**](08-VM-Deployment-and-Verification-Guide): Complete operational runbook for VirtualBox import, credential preservation, UTF-8 compilation, LF sanitization, automated scripts + all 10 manual invariant verification commands, `clean_vm.sh`, `.ova` export, and `generate_submission_manifest.ps1`.
