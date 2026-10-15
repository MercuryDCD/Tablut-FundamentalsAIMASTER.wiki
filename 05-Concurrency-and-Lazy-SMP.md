# Concurrency & Lazy SMP Architecture

Tournament evaluation environments typically provide multi-core CPU machines (e.g., 4 vCPUs) without GPU acceleration. Scaling game tree search across multiple threads requires managing thread synchronization overhead.

Older approaches like Young Brothers Wait Concept (YBWC) or root move splitting require complex locks, thread signaling, and dynamic work stealing. In practice, lock contention and thread starvation at shallow depths degrade parallel efficiency.

This engine implements **Lazy SMP (Symmetric Multi-Processing)** paired with a **Lockless Hyatt Transposition Table**.

```mermaid
flowchart TD
    subgraph Threads["Lazy SMP Coordinator (4 Worker Threads)"]
        T0["Master Thread 0 (Depth d, d+1, d+2...)"]
        T1["Worker Thread 1 (Depth d+1 offset, alternate moves)"]
        T2["Worker Thread 2 (Depth d+1 offset, randomized ordering)"]
        T3["Worker Thread 3 (Depth d+2 offset)"]
    end

    subgraph Memory["Shared Memory (Zero Contention)"]
        TT[("Lockless Transposition Table (Hyatt XOR)")]
    end

    T0 <-->|"Lockless Read / Write"| TT
    T1 <-->|"Lockless Read / Write"| TT
    T2 <-->|"Lockless Read / Write"| TT
    T3 <-->|"Lockless Read / Write"| TT

    T0 -->|"Time Expired / Best Move Found"| Stop["Raise Volatile Stop Flag"]
    Stop --> T1
    Stop --> T2
    Stop --> T3
```

---

## The Lazy SMP Concept

In Lazy SMP, every thread runs its own independent Iterative Deepening Search from the root position. The threads do not communicate via message queues or mutexes; their sole point of coordination is the **shared Transposition Table (TT)**.

Why it works:
1. When Thread 0 explores a strong branch and stores its evaluation and best move in the TT, Thread 1 immediately picks up that move as its Tier 1 candidate.
2. Because Alpha-Beta efficiency depends heavily on move ordering, threads searching slightly different depths or with slight move ordering offsets prune subtrees for each other.
3. No threads ever block waiting for siblings to complete. CPU core utilization stays at 100% throughout the entire turn budget.

### Thread Offsetting Strategy
If all 4 threads searched the exact same tree in lockstep, they would duplicate work. The coordinator injects subtle search divergence:
- **Master Thread (T0):** Searches depths sequentially: $1, 2, 3, 4, \dots$
- **Worker 1 (T1):** Starts with an offset: skips depth 1 and starts directly at depth 2.
- **Worker 2 (T2):** Searches with an expanded aspiration window to explore unorthodox tactical sacrifices.
- **Worker 3 (T3):** Reverses the ordering of quiet moves at the root.

---

## Hyatt Lockless XOR Transposition Table

The Transposition Table is accessed millions of times per second. Using standard Java synchronization (`synchronized`, `ReentrantLock`) would cause thread contention that stalls the search.

The engine uses Robert Hyatt's lockless XOR scheme. Each TT entry stores a 64-bit verification key and a 64-bit data payload packed into parallel primitive arrays (`long[]`):

```java
// Packing: score (16 bits), depth (8 bits), flag (2 bits), move (14 bits), age (8 bits)
long data = packData(score, depth, flag, move, age);
long keyXorData = zobristKey ^ data;

// Lockless write
tableData[index] = data;
tableKeyXorData[index] = keyXorData;
```

### Concurrent Read Verification
When a thread reads from slot `index`:
```java
long data = tableData[index];
long keyXorData = tableKeyXorData[index];

// Validate atomic consistency
if ((keyXorData ^ data) == currentZobristKey) {
    // Entry is guaranteed valid and uncorrupted by torn writes
    return unpackScore(data);
}
```

If another thread writes to the slot concurrently and causes a torn read (reading new data with an old key), the XOR check fails:
$$(\text{keyXorData}_{\text{old}} \oplus \text{data}_{\text{new}}) \ne \text{currentZobristKey}$$
The read is treated as a cache miss, and the thread continues standard search. No locks, no atomics (`AtomicLong`), and zero CPU cache-coherency ping-pong.

---

## Thread Coordination & Emergency Cutoff

The search coordinator manages worker lifecycles:

1. **Root Move Election:** Only the Master Thread (T0) reports the final move to the game client. Worker threads exist purely to populate and deepen the shared Transposition Table.
2. **Volatile Stop Flag:** A single `volatile boolean stopFlag` controls search termination. When the master thread's time control raises the flag, all worker threads break out of their recursive loops within a few hundred microseconds and terminate gracefully.
