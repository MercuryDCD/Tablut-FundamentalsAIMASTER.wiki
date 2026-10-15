# Tablut AI Agent Architecture & Technical Wiki

Welcome to the engineering documentation for the autonomous Ashton Tablut tournament agent.

This engine is built in modern Java, engineered from scratch for high-throughput tree search on constrained CPU hardware. It features a zero-allocation state model, parallel Alpha-Beta search with lockless concurrency, an 8-fold compressed opening book, and an automated SPSA parameter tuning pipeline.

```mermaid
flowchart TD
    subgraph Referee["Official Match Environment"]
        Server["Referee Server (TCP Socket)"]
    end

    subgraph Client["Engine Architecture"]
        Comm["TCP Client<br/>(4-byte Big-Endian Framing)"]
        Book["Opening Book<br/>(D4 Dihedral Symmetry)"]
        Search["Iterative Deepening Search<br/>(PVS + Aspiration)"]
        SMP["Lazy SMP Coordinator<br/>(4 CPU Workers)"]
        TT["Lockless Transposition Table<br/>(Hyatt 64-bit XOR)"]
        Eval["Parameterized Evaluation Engine"]
        State["FastState Engine<br/>(81-byte Array, Zero-GC Undo)"]

        Comm <-->|JSON Actions| Server
        Comm --> Book
        Book -->|Miss or Turns > 5| Search
        Search --> SMP
        SMP <-->|Read / Write| TT
        SMP --> State
        SMP --> Eval
    end
```

---

## Ashton Tablut Overview

Ashton Tablut is an ancient Nordic tafl game played on a 9 × 9 board with asymmetric forces and objectives:

- **White (Defenders):** 1 King (K) starting at the central Throne (`e5`) protected by 8 White Soldiers (W). 
  - *Objective:* Navigate the King to any of the 16 peripheral escape squares.
- **Black (Attackers):** 16 Black Soldiers (B) positioned in 4 perimeter camps (4 per camp).
  - *Objective:* Capture the White King before he escapes.

### Special Squares & Rules

1. **The Throne (`e5`):**
   - Only the King may enter. Once vacated, no piece may step on it.
   - It acts as an obstacle for movement and a hostile anvil for captures against adjacent pieces.
2. **Camps (Citadels - 16 squares across 4 edge areas):**
   - White pieces can never enter or traverse camps.
   - Black pieces start in camps and may move freely within their camp until they leave. Once a Black piece exits a camp, it can never re-enter any camp.
   - Camps act as hostile capture barriers (even when empty).
3. **Capture Mechanics:**
   - Pieces move orthogonally (rook-like) without jumping.
   - Regular custodian capture: A piece is removed when flanked on two opposite sides by hostile pieces or barriers. Captures are strictly active (stepping between two hostiles voluntarily is safe).
   - **King Encirclement:**
     - Inside the Throne (`e5`): Must be surrounded on **all 4 sides** by Black soldiers.
     - Adjacent to the Throne: Must be surrounded on **all 3 open sides** (the Throne acts as the 4th side).
     - Open board: Captured like a normal soldier between two opposing hostiles.

---

## Architectural Highlights

- **85M+ NPS State Engine:** `FastState` represents the board as a flat 81-byte array with bit-packed 32-bit moves and stack-allocated undo structs. Zero heap allocations during search tree traversals.
- **Advanced Tactical Search:** Principal Variation Search (PVS) with Aspiration Windows, Iterative Deepening (IDS), Quiescence Search over captures and escape checks, and multi-tiered move ordering.
- **Lockless Lazy SMP:** Linear search speedup across multi-core CPU instances using a Hyatt lockless XOR Transposition Table without thread synchronization overhead.
- **Dihedral Group Symmetry (D4):** An 8-fold opening book compression using precomputed coordinate maps for all 4 rotations and 4 reflections.
- **Automated SPSA Tuning:** Continuous parameter optimization running over headless in-memory matches to balance heuristic weights without manual trial and error.

---

## Wiki Structure

Explore the dedicated chapters below for detailed specifications, mathematical formulations, and implementation patterns:

1. **[[01. State Representation & Core Engine|01-State-Representation-and-Bit-Architecture]]**: Flat byte arrays, zero-GC make/unmake cycles, Zobrist hashing, and rule verification.
2. **[[02. Search & Pruning Algorithms|02-Search-and-Pruning-Algorithms]]**: PVS, Aspiration Windows, Quiescence Search, dynamic time management, and move ordering.
3. **[[03. Heuristics & Domain Knowledge|03-Heuristics-and-Domain-Knowledge]]**: Escape corridors, double-threat forks, rhombus blockades, citadel anvils, and swarm distance gradients.
4. **[[04. Opening Book & Dihedral Symmetry|04-Opening-Book-and-Dihedral-Symmetry]]**: Mathematical formulation of D4 group symmetry, coordinate rotation matrices, and canonical lines.
5. **[[05. Concurrency & Lazy SMP|05-Concurrency-and-Lazy-SMP]]**: Multi-threaded tree search, thread offsetting, and atomic Hyatt lockless 64-bit Transposition Tables.
6. **[[06. Offline Tuning Pipeline (SPSA)|06-Offline-Tuning-Pipeline-SPSA]]**: Headless simulation harness, Simultaneous Perturbation Stochastic Approximation, loss functions, and atomic weight checkpoints.
7. **[[07. Protocol, CLI & Deployment|07-Protocol-CLI-and-Execution]]**: 4-byte big-endian TCP framing, dynamic timeout budgets, opponent-turn zero CPU invariants, and VM deployment standards.
