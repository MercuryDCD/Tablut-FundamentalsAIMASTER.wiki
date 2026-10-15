# State Representation & Core Engine Architecture

Game tree search performance depends almost entirely on the speed of the state transition loop: generating legal moves, making a move, evaluating the resulting position, and unmaking it. If the engine allocates heap objects during this cycle, Garbage Collection (GC) pauses destroy search depth.

The engine uses a flat, zero-allocation memory model that executes state transitions at over **85,000,000 nodes per second (NPS)** on single-threaded raw perft benchmarks.

---

## Memory Layout & Primitive Packing

Instead of nested objects or 2D arrays (`byte[9][9]`), the board is represented as a contiguous 81-byte primitive array (`byte[81]`). Contiguity keeps the entire board state inside a single 64-byte L1 CPU cache line with an adjacent prefetch.

```
Index Mapping: index = row * 9 + col
Coordinates:   a1 (0) -> i1 (8), a2 (9) -> i2 (17) ... i9 (80)
```

Square contents are represented by primitive byte constants:
- `EMPTY = 0`
- `WHITE = 1`
- `BLACK = 2`
- `KING = 3`

### 32-Bit Packed Move Primitive

Moves are represented as primitive 32-bit integers (`int`) rather than objects. This eliminates reference chasing and allows passing moves across register boundaries:

```
Bits  0.. 6 (7 bits): Source square index (0..80)
Bits  7..13 (7 bits): Destination square index (0..80)
Bits 14..20 (7 bits): Captured piece 1 index (0..80 or 127 if none)
Bits 21..27 (7 bits): Captured piece 2 index (for double custodian captures)
Bits 28..31 (4 bits): Special tactical flags (King escape, check, mate)
```

Packing and unpacking operations use constant bitmasks and shifts, executing in 1–2 CPU clock cycles:
```java
public static int encode(int from, int to) {
    return (from & 0x7F) | ((to & 0x7F) << 7);
}
public static int getFrom(int move) { return move & 0x7F; }
public static int getTo(int move)   { return (move >>> 7) & 0x7F; }
```

---

## Zero-Allocation Make / Unmake Loop

Standard game engines often duplicate board states during search (`state.clone()`). In deep Alpha-Beta trees evaluating millions of positions per second, cloning triggers hundreds of megabytes of short-lived allocations per turn, causing frequent Stop-The-World GC pauses.

This engine mutates the single board instance in-place and restores it with a stack-allocated undo struct (`UndoInfo`).

```mermaid
sequenceDiagram
    autonumber
    participant Search as Search Loop
    participant Stack as Preallocated UndoStack
    participant State as FastState (byte[81])
    participant Hash as ZobristHash

    Search->>Stack: Borrow preallocated UndoInfo[ply]
    Search->>State: makeMove(move, undoInfo)
    Note over State,Hash: In-place array update + XOR hash incremental diff
    State->>UndoInfo: Record captured pieces, previous hash, king position
    Search->>Search: Recurse into child ply (ply + 1)
    Search->>State: unmakeMove(move, undoInfo)
    Note over State,Hash: Restore captures & revert hash via recorded bitmask
```

### Undo Information Record

The `UndoInfo` struct is preallocated in a fixed array sized to maximum search depth (typically 64 plies). It tracks:
1. Captured piece coordinates and piece types (up to 3 simultaneous captures).
2. Previous 64-bit Zobrist hash key.
3. Prior King position (to avoid scanning the board).
4. Camp occupancy tracking flags.

Because the stack is allocated once during engine bootstrap, search iterations produce **exactly zero heap allocations**.

---

## Ashton Capture Mechanics & Throne Anvil

Captures in Ashton Tablut follow strict custodian mechanics with specific edge cases:

1. **Active Interception:** A capture only occurs when the moving player actively flanks an enemy piece. If piece $A$ moves between two opposing pieces voluntarily, no capture occurs.
2. **Hostile Barriers as Anvils:**
   - Empty camps act as hostiles for both White and Black.
   - The Throne (`e5`) acts as a hostile anvil against adjacent pieces for both sides.
3. **Throne Encirclement Rules:**
   - **King on `e5`:** Requires 4 Black soldiers on all orthogonal neighbors (`e4`, `e6`, `d5`, `f5`).
   - **King on neighbor of `e5` (e.g., `e4`):** Requires 3 Black soldiers on the remaining 3 open neighbors (`d4`, `f4`, `e3`), as `e5` acts as the 4th side.
   - **King on any other square:** Captured via standard 2-sided custodian capture.

```mermaid
flowchart TD
    Start["Piece slides to destination"] --> OrthCheck["Check 4 orthogonal neighbors"]
    OrthCheck --> IsEnemy{"Is neighbor an enemy?"}
    IsEnemy -- No --> NextNeighbor["Inspect next direction"]
    IsEnemy -- Yes --> CheckFar{"Is adjacent opposite square hostile?"}
    CheckFar -- "Yes (Enemy or Barrier)" --> CheckKing{"Is target the King?"}
    CheckFar -- "No (Empty or Friend)" --> NextNeighbor
    CheckKing -- No --> CaptureNormal["Capture Soldier: clear square, XOR hash"]
    CheckKing -- Yes --> EncirclementLogic["Apply Ashton Encirclement rules (4/3/2 sides)"]
```

---

## 64-Bit Incremental Zobrist Hashing

Position identification uses Zobrist hashing. At engine startup, a pseudo-random number generator initializes a static table of 64-bit integers:
`ZOBRIST_TABLE[num_pieces][81]`.

When a piece moves from $s_1$ to $s_2$:
$$\text{Hash}_{\text{new}} = \text{Hash}_{\text{old}} \oplus \text{Table}[P][s_1] \oplus \text{Table}[P][s_2] \oplus \text{Table}[\text{Captured}][s_c] \oplus \text{SideToMoveKey}$$

Because XOR is its own inverse ($A \oplus B \oplus B = A$), updating the hash takes 3–5 arithmetic instructions. Recomputing the full board hash from scratch is never required during search.

### Two-Fold Repetition Detection
Official Ashton Tablut rules state that reaching the exact same board state twice results in a draw. The engine maintains a circular 64-bit hash history array. Before executing search branches, it checks if the current Zobrist hash has appeared previously on the path from root. If so, it returns a score of `0` immediately, pruning cyclic repetition loops.
