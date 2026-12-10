# 05 — Concurrency & Lazy SMP

The official competition Virtual Machine provides **4 vCPUs**. Searching on a single thread leaves 75% of compute capacity idle and forfeits 1 to 2 full plies of lookahead depth.

This page explains how `ParallelSearchEngine.java` and `TranspositionTable.java` scale across 4 cores (**3.85x speedup**) using zero-lock **Lazy SMP**, a 134 MB 2-slot bucket Transposition Table backed by Java `VarHandle` Hyatt XOR verification, TOCTOU-free probing, worker diversification, and strict **0.0% CPU** compliance during the opponent's turn.

---

## 1. Concurrency Model: Why Lazy SMP Beats YBW

Parallel alpha-beta search historically uses one of two architectures:
1. **Work-Stealing / Tree Splitting (Young Brothers Wait — YBW):** Worker threads split subtrees at interior cut/all nodes via lock-protected work-stealing queues. In Tablut (30–60 moves per ply with >80% first-move beta cutoffs), queue allocations, mutex locks, and thread starvation on split points create severe coordination overhead that degrades speed.
2. **Lazy SMP (Shared Memory Parallelism):** All 4 threads run independent Iterative Deepening searches from the same root position. Workers pass zero messages and acquire zero tree locks; they share knowledge **solely through one lock-free Transposition Table**.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef coord fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef worker fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef tt fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef merge fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px

    Coord["ParallelEngine\nCoordinator\nvolatile stop"]:::coord

    subgraph Workers["Diversified Lazy SMP Worker Pool"]
        W0["Thread 0 (Master)\nIDS d=1,2,3..."]:::worker
        W1["Thread 1 (Helper)\nIDS d=2,3,4...\nSwap Top 5"]:::worker
        W2["Thread 2 (Helper)\nIDS d=1,2,3...\nSwap Top 5"]:::worker
        W3["Thread 3 (Helper)\nIDS d=2,3,4...\nSwap Top 5"]:::worker
    end

    Coord --> W0
    Coord --> W1
    Coord --> W2
    Coord --> W3

    TT[("Global TT\n2^23 (134 MB)\n2-Slot Bucket\nVarHandle XOR")]:::tt

    W0 <--> TT
    W1 <--> TT
    W2 <--> TT
    W3 <--> TT

    W0 --> Join["chooseBest\nForced-Loss\nProtected"]:::merge
    W1 --> Join
    W2 --> Join
    W3 --> Join
    Join --> Park["Join & Park\n0% CPU Idle"]:::coord
```

**Why it speeds up:** When Helper 1 explores a deeper branch and writes its best move and exact/lower bound to the shared Transposition Table, Master 0 reads that cached entry moments later via another move transposition, skipping entire subtrees or ordering the refutation first.

---

## 2. Lockless 2-Slot Transposition Table (`TranspositionTable.java`)

At 25+ million nodes per second across 4 threads, concurrent reads and writes frequently target the exact same slot. Without synchronization or protection, a thread can observe a **torn read**—combining part of an old entry with part of a new entry—and return a garbage move or bogus cutoff.

Traditional Java locks (`synchronized`, `ReentrantLock`) serialize access and destroy throughput. Instead, `TranspositionTable.java` pairs **Bob Hyatt's Lockless XOR Verification** with Java 9+ **`VarHandle` opaque array semantics** and hardware memory fences.

### 2.1 Memory Footprint & 64-Bit Field Packing (`134 MB`)
The table allocates $2^{23} = 8{,}388{,}608$ entries organized into $4{,}194{,}304$ **two-slot buckets** (`bucketMask = (size >>> 1) - 1`), consuming **~134 MB** across two flat `long[]` arrays (plus `LongAdder` hit/miss/cutoff counters for lock-free diagnostics):

```java
private final long[] tableLocks = new long[size]; // stores zobristHash ^ data
private final long[] tableData  = new long[size]; // packed 64-bit entry
```

Every `packData(score, move, depth, flag, age)` encodes 5 fields into one `long`:
* **Bits `23..0` (24 bits):** `score` (two's-complement signed integer, ply-normalized for mates).
* **Bits `39..24` (16 bits):** `bestMove` (packed `Move` bits `0..13`, unsigned).
* **Bits `47..40` (8 bits):** `depth` (remaining search depth).
* **Bits `55..48` (8 bits):** `flag` (`FLAG_NONE=0`, `FLAG_EXACT=1`, `FLAG_LOWER_BOUND=2`, `FLAG_UPPER_BOUND=3`).
* **Bits `63..56` (8 bits):** `age` (incremental search turn `currentAge`, updated by `newSearch()`).

Notice how `unpackScore` restores the signed 32-bit `int` using bit 23 sign extension:
```java
int s = (int) (data & 0xFFFFFFL);
if ((s & 0x800000) != 0) {
    s |= 0xFF000000; // Sign-extend 24-bit negative scores back to 32-bit int
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/bit_architecture.svg" alt="64-Bit Packed Transposition Table Entry and 2-Slot Bucket Hierarchy" width="100%"/>
</p>

### 2.2 2-Slot Bucket Replacement, Promotion & Demotion Policy
Each bucket `b = (int)(zobristHash & bucketMask)` holds two contiguous slots (`slot0 = b << 1`, `slot1 = slot0 | 1`). `TranspositionTable.record` handles three explicit cases:
1. **Hit in Slot 0 (Depth-Preferred):** Overwrites Slot 0 only if `depth >= oldDepth0 || oldAge0 != currentAge` (preserving `unpackMove(data0)` if new `bestMove == NO_MOVE`).
2. **Hit in Slot 1 (Always-Replace):** If the updated entry is strictly deeper than Slot 0 (`depth > oldDepth0`) or Slot 0 is stale (`oldAge0 != currentAge`), Slot 0 is **demoted** to Slot 1 (`writeSlot(slot1, data0, lock0)`) and the new entry is **promoted** into Slot 0. Otherwise Slot 1 updates in place.
3. **Miss in Both Slots:** If Slot 0 is empty (`FLAG_NONE`), stale, or `depth >= oldDepth0`, any valid Slot 0 entry demotes to Slot 1 and the new entry takes Slot 0; otherwise the new entry writes into Slot 1 without evicting the deeper Slot 0 entry.

### 2.3 Ply-Normalized Mate Distance (`scoreToTt` / `scoreFromTt`)
A forced win found at `ply = 4` (`WIN_SCORE - 4` = mate in 4 plies from root) represents a **mate in 0 plies from the stored node**. If read later via transposition at `ply = 2`, returning `WIN_SCORE - 4` would lie about distance-to-mate!

Therefore, `TranspositionTable` stores mate scores relative to the node (`score >= WIN_THRESHOLD -> score + ply`; `<= -WIN_THRESHOLD -> score - ply`) and subtracts/adds the reader's `ply` back inside `scoreFromTt` on probe.

### 2.4 Lockless XOR + `VarHandle` Fences + TOCTOU-Safe `probeRaw`
Even without mutexes, the JIT compiler or CPU could reorder reads/writes unless memory barriers are explicit. `TranspositionTable` enforces exact ordering:

```java
// Writer (writeSlot): write payload FIRST, fence, then publish XOR key
DATA_VH.setOpaque(tableData, slot, data);
VarHandle.storeStoreFence();
LOCK_VH.setOpaque(tableLocks, slot, zobristHash ^ data);

// Reader (probeRaw): read XOR key FIRST, fence, then read payload
long lock = (long) LOCK_VH.getOpaque(tableLocks, slot);
VarHandle.loadLoadFence();
long data = (long) DATA_VH.getOpaque(tableData, slot);

if ((lock ^ data) == zobristHash && unpackFlag(data) != FLAG_NONE) {
    return data; // Verified immutable 64-bit snapshot
}
```

* **Why `probeRaw` beats returning a slot index:** Calling separate getters (`getDepth(slot)`, `getScore(slot)`) after probing introduces a **TOCTOU (Time-of-Check to Time-of-Use) race**: another worker might overwrite `tableData[slot]` in between calls! `probeRaw` returns the verified 64-bit `long data` snapshot on the stack so all unpacked fields (`score`, `move`, `depth`, `flag`) come strictly from the same atomic entry.
* **Concrete torn-read example:** Suppose Thread 0 overwrites Position $A$ (`0xAAAA`) with Position $B$ (`0xBBBB`). If Thread 1 reads `lock_A` (`0xAAAA ^ data_A`) and then `data_B`, `(lock_A ^ data_B) != 0xAAAA` unless `data_A == data_B` or random 64-bit collision ($2^{-64}$). Thread 1 treats it as a harmless cache miss and probes Slot 1 or searches normally.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef write fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef mem fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef read fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef dec fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef hit fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef miss fill:#7f1d1d,stroke:#ef4444,color:#fee2e2,stroke-width:1.5px

    subgraph Writer["Thread 0 (Lockless Writer)"]
        W1["Pack 64-bit\ntableData"]:::write --> W2["DATA_VH\n.setOpaque()"]:::write
        W2 --> W3["storeStoreFence\nLOCK_VH.set()"]:::write
    end

    subgraph Shared["Shared Heap Arrays (Zero Locks · 134 MB)"]
        TableData[("tableData\n[2^23]")]:::mem
        TableLocks[("tableLocks\n[2^23]")]:::mem
        W2 -. "Opaque Write" .-> TableData
        W3 -. "Opaque Write" .-> TableLocks
    end

    subgraph Reader["Thread 1 (Lockless Reader: Slot 0 -> Slot 1)"]
        P1["lock =\ngetOpaque()"]:::read
        P2["loadLoadFence\ndata = get()"]:::read
        TableLocks -. "Opaque Read" .-> P1
        TableData -. "Opaque Read" .-> P2
        P1 --> Check{"(lock ^ data)\n== hash?"}:::dec
        P2 --> Check
        Check -- "Consistent" --> Valid["Cache HIT\nMove, Score,\nDepth, Flags"]:::hit
        Check -- "Torn/Miss" --> Miss["Harmless MISS\nProbe Slot 1"]:::miss
    end
```

---

## 3. Worker Diversification & Forced-Loss-Protected Selection

Running 4 identical searches wastes 3 threads repeating identical work. `ParallelSearchEngine.java` diversifies its `HelperWorker` pool (Threads `1..3`) with zero allocation (`preallocated rootMoves`, `history`, `killers` per worker):

1. **Staggered Starting Depth:** Master 0 starts at Depth `1`; Helper `threadId` starts at `1 + (threadId % 2)` (so Helpers 1 and 3 start at Depth `2` and pre-warm deeper TT entries, while Helper 2 starts at Depth `1`).
2. **Top-5 Root Move Swap (`completedDepth == 0`):** Each helper keeps `rootMoves[0]` (the main PV/TT candidate) first, then swaps `rootMoves[1]` with `rootMoves[1 + (threadId % Math.min(numRootMoves - 1, 5))]`. On Depth 2 onward, every worker uses `sortRootByScores` to track true minimax ordering while keeping TT cross-pollination rich.

### 3.1 Reconciling Workers Safely (`isBetterWorkerResult`)
When the deadline expires and all workers join, `chooseBestWorker` filters candidates through strict priority rules:
1. **Faster Forced Mate Wins:** Any worker reporting `score >= WIN_THRESHOLD` beats non-win lines; between two wins, strictly higher score (shorter `WIN_SCORE - ply`) wins.
2. **Forced-Loss Depth Guard:** A shallower result can **never** replace a deeper worker's proven forced loss (`<= -WIN_THRESHOLD`), preventing short-horizon optimism from ignoring a deeper mate threat.
3. **Survival & Delay Preference:** At equal or greater depth, a non-loss heuristic score (`> -WIN_THRESHOLD`) always beats a forced loss; between two forced losses, the line with the higher score (longest delay before defeat) wins.
4. **Deeper Completed Search + Verified Partial-Depth Adoption:** Each worker tracks its own partial Depth $d+1$ improvement whenever `rootMoves[0]` completed, an in-window PVS candidate beat `alpha < bestScoreThisDepth < beta`, and `!bestMoveHangs`.

---

## 4. Strict Adversary-Turn Invariant (0.0% CPU)

Official tournament rules disqualify any player whose threads remain active during the opponent's turn:
1. When Master finishes or reaches `hardDeadlineMs`, it sets `volatile boolean coordinator.stopped = true`.
2. `ParallelSearchEngine.search` blocks on `helperFutures[i].get()` until **every helper thread** unwinds out of `negamax` / `QuiescenceSearch` and enters `ExecutorService` idle state (`WAITING`).
3. `TablutAgentClient` dispatches the JSON action over TCP and enters `DataInputStream.readFully()`, blocking at OS kernel level with **0.0% CPU usage** across all 4 cores.
