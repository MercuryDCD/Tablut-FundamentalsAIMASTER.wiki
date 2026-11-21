# DajeGeppetto — Ashton Tablut Engine Technical Wiki

Welcome to the technical documentation for **DajeGeppetto**, an autonomous Ashton Tablut engine developed for the UNIBO Tablut Challenge (A.A. 2026/2027). This wiki covers the internal design, data representations, search algorithms, heuristic formulations, concurrency models, and automated optimization pipelines powering the engine.

The engine is built in zero-allocation Java, targeting execution in restricted tournament environments (Debian Linux, 4 vCPUs, 8 GB RAM, no GPU, offline execution).

---

## 1. Ashton Tablut: Rules and Board Topology

Ashton Tablut is an asymmetric, medieval Nordic board game played on a $9 \times 9$ grid (81 squares, labeled `a1` to `i9`). The game models a siege where an outnumbered defending garrison protects their King against a surrounding army.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/master/assets/ashton_board.svg" alt="Ashton Tablut Official 9x9 Board Topology &amp; Starting Setup" width="100%"/>
</p>

### 1.1 The Forces
* **White (Defenders):** 1 King ($K$) positioned at the center Throne (`e5`) and 8 Soldiers ($W$) guarding the four orthogonal cross-axes (`d5, f5, e4, e6, c5, g5, e3, e7`). White wins by navigating the King to any of the peripheral escape squares.
* **Black (Attackers):** 16 Soldiers ($B$) deployed in 4 perimeter encampments (citadels), with 4 soldiers per camp. Black wins by capturing the White King.

### 1.2 Special Squares & Geometric Barriers
1. **The Castle / Throne (`e5`):**
   * Located at the exact board center (`sq = 40`).
   * Only the King may occupy the Throne.
   * Once vacated, no piece may re-enter.
   * Acts as an impassable physical barrier for all sliding moves.
   * Acts as a hostile capture barrier (anvil) for both White and Black against adjacent enemy pieces.
2. **The Citadels / Camps (16 squares):**
   * North: `d9, e9, f9, e8`
   * South: `d1, e1, f1, e2`
   * West: `a4, a5, a6, b5`
   * East: `i4, i5, i6, h5`
   * White pieces cannot enter or pass through any camp square under any condition.
   * Black pieces can move freely within their initial camp until they exit. Once a Black soldier vacates its camp, it cannot re-enter any camp on the board.
   * Camps act as hostile capture barriers (anvils) against adjacent pieces. In Ashton rules, White can use non-entrance camp squares as capture anvils, while Black treats all 16 camp squares as hostile capture barriers.
3. **Escape Squares (16 perimeter squares):**
   * Outer border coordinates excluding corners and camp exits: `b1, c1, g1, h1`, `b9, c9, g9, h9`, `a2, a3, a7, a8`, `i2, i3, i7, i8`.
   * When the King reaches any escape square, White immediately wins.

### 1.3 Mechanics of Movement & Capture
* **Movement:** Pieces slide orthogonally (rook-like) any number of unoccupied squares without jumping over intervening pieces, the Throne, or forbidden camps.
* **Active Custodian Capture:** A soldier is captured when an active move sandwiches it between two opposing hostile entities (two opposing soldiers, or one opposing soldier and a hostile barrier such as the Throne or a Camp). Passive moves do not trigger captures: moving between two enemies voluntarily is safe.
* **King Capture Mechanics:**
  * **On the Throne (`e5`):** Must be surrounded on **all 4 orthogonal sides** by Black soldiers.
  * **Adjacent to the Throne (`e4, e6, d5, f5`):** Must be surrounded on **all 3 free orthogonal sides** by Black soldiers, with the Throne acting as the 4th barrier.
  * **In the Open Field:** Captured via standard 2-sided custodian capture between two Black soldiers, or between one Black soldier and an anvil barrier (Throne or Camp).

---

## 2. Engine Specifications

The engine relies on a modular, zero-allocation design optimized for cache locality and rapid tree expansion:

| Architectural Component | Implementation Detail | Performance Profile |
| :--- | :--- | :--- |
| **State Representation** | Flat 81-byte array (`byte[81]`) with incremental 64-bit Zobrist hashing | **85,048,952 NPS** (raw Perft) |
| **Tree Traversal** | Negamax $\alpha$-$\beta$, Iterative Deepening (Depth 13–18 @ 60s), PVS, Aspiration Windows ($\Delta=120$), LMR (King-proximity guarded), Singular Extensions, Partial-Depth Adoption | **>25,000,000 NPS** (100M–340M nodes/move @ 60s) |
| **Tactical Cutoffs** | $O(1)$ analytic score-bounded mate & escape pruning (`TacticalCutoffs.java`) | **0-node instant cutoff** (0–6 ms) |
| **Transposition Table** | 2-Slot Bucket (Depth-Preferred / Always-Replace), `VarHandle` Opaque Hyatt Lockless XOR, $2^{23}$ entries | **134 MB RAM**, 0 locks, 0 torn reads |
| **Opening Book** | Global $D_4$ Dihedral symmetry best-weight lookup (deterministic $\varepsilon=0.0$): 29 canonical systems (41 lines, 117 canonical / 936 $D_4$ states), Throne retention, Line 29 flank counters | **<0.01 ms** response time |
| **Heuristics** | 24 SPSA-calibrated features (21 active orthogonal dims in SPSA; `S2B_d5_all_best`), single-pass loop fusion, graduated Throne-abandon & Rhombus-contest exemption, zero-centered draw contempt | **30,940,593 evals/sec** |
| **Concurrency** | Lazy SMP across 4 vCPUs with forced-loss-protected `isBetterWorkerResult`, zero-allocation context recycling, `VarHandle` Hyatt XOR TT | **3.85x speedup** on 4 vCPUs |
| **Memory Allocation** | Zero heap allocation in search loops; preallocated stack arrays and structs | **0 bytes/sec** GC pressure |
| **Move Ordering** | 5-tier cascade: TT PV $\to$ Winning Moves $\to$ Captures $\to$ Killers $\to$ History + Root Minimax Score Sort | **40.5x** node pruning factor |
| **Tactical Search** | Quiescence search with stand-pat, dynamic delta margin, `qsPly == 0` quiet escape extension, deadline stop, and full tactical sorting | Horizon effect resolved |
| **Development Status** | **Tournament-Certified Release (Phase 17):** Frozen Java engine + Depth-5/6 CRN SPSA weights (`38,668` self-play games), 8 core / 12 pipeline / 17 total Java test suites passing | Submission-ready for UNIBO VM |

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

## 3. Wiki Navigation

The documentation is organized across distinct engineering modules:

1. [**01 — State Representation & Bit Architecture**](01-State-Representation-and-Bit-Architecture): Board layout, primitive move packing, stack-allocated undo structs, Ashton capture execution, and 64-bit Zobrist hashing.
2. [**02 — Search & Pruning Algorithms**](02-Search-and-Pruning-Algorithms): Negamax, Iterative Deepening, Principal Variation Search (PVS), Aspiration Windows, Singular Extensions, $O(1)$ Tactical Cutoffs, dynamic branching calibration, and root anti-hanging filters.
3. [**03 — Heuristics & Domain Knowledge**](03-Heuristics-and-Domain-Knowledge): 24 SPSA-calibrated domain features, 2-step proactive escape forks (`SAFE_FORKS`), King shield cohesion, Rhombus-contest exemption, graduated Throne-abandon penalty, zero-centered draw contempt, and SVD covariance analysis.
4. [**04 — Opening Book & Dihedral Symmetry**](04-Opening-Book-and-Dihedral-Symmetry): $D_4$ group theory (8-fold spatial reduction), global best-weight symmetry lookup, Throne retention sanitization, Line 29 flank counter-system, automated opening miner, and sub-millisecond lookups.
5. [**05 — Concurrency & Lazy SMP**](05-Concurrency-and-Lazy-SMP): Multi-core scaling on 4 vCPUs, 2-slot bucket lockless Transposition Table via `VarHandle` Hyatt XOR masking ($2^{23}$ entries / 134 MB), `isBetterWorkerResult` forced-loss protection, and opponent-turn 0% CPU suppression.
6. [**06 — Offline Tuning Pipeline (SPSA)**](06-Offline-Tuning-Pipeline-SPSA): Headless CRN simulator, Black non-regression gating, 4-stage Depth-5/6 overnight pipeline (`overnight_60s_pipeline.py`, 38,668 games), multi-resolution shootouts, atomic checkpoints, and SVD/PCA orthogonality audit.
7. [**07 — Protocol, CLI & Execution**](07-Protocol-CLI-and-Execution): TCP wire framing, dynamic time management (`timeSafetyRatio = 0.96`, 82% soft cutoff, Verified Partial-Depth Root Adoption), UTF-8 competition scripts, and local testing harnesses.
8. [**08 — VM Deployment & Verification Guide**](08-VM-Deployment-and-Verification-Guide): Complete step-by-step procedure for deploying, building, verifying offline execution, auditing CPU/disk invariants, and certifying the player inside the official Debian competition Virtual Machine before submission.
