# Search & Pruning Algorithms

The core search engine relies on Negamax with Alpha-Beta pruning, enhanced by modern tournament chess engine techniques: Principal Variation Search (PVS), Aspiration Windows, Quiescence Search, and a multi-tiered move ordering pipeline.

---

## Negamax Formulation & Mate Distance

Alpha-Beta search operates within the Negamax framework, exploiting the zero-sum symmetry of two-player games:
$$\max(a, b) = -\min(-a, -b)$$

Terminal mate scores are normalized by current search ply:
- **Winning Score:** $+\text{WIN\_SCORE} - \text{ply}$
- **Losing Score:** $-\text{WIN\_SCORE} + \text{ply}$

Subtracting the ply distance forces the engine to favor the shortest sequence to win, and to delay inevitable losses as long as possible when defending. When storing mate scores in the Transposition Table, distances are converted to ply-independent values so cached entries remain valid across different subtrees.

```mermaid
flowchart TD
    Node["negamax(depth, alpha, beta)"] --> TTProbe["Probe Transposition Table"]
    TTProbe --> TTCutoff{"TT Hit with sufficient depth?"}
    TTCutoff -- "Exact or Bounds Cutoff" --> ReturnTT["Return TT Score"]
    TTCutoff -- "Miss / Shallow" --> GenMoves["Generate Legal Moves"]
    GenMoves --> Order["Order Moves (TT -> Wins -> Captures -> Killers -> History)"]
    Order --> Loop{"Iterate through ordered moves"}
    Loop -- "First Move (PV)" --> FullSearch["Full Window Search [alpha, beta]"]
    Loop -- "Later Moves" --> PVS["PVS Zero-Window Search [alpha, alpha+1]"]
    PVS --> NeedsResearch{"Score > alpha and < beta?"}
    NeedsResearch -- Yes --> FullSearch
    NeedsResearch -- No --> CheckBeta{"Score >= beta?"}
    FullSearch --> CheckBeta
    CheckBeta -- "Yes (Beta Cutoff)" --> RecordKiller["Store Killer & TT LowerBound"]
    RecordKiller --> Prune["Break & Prune Remaining Siblings"]
    CheckBeta -- No --> NextMove["alpha = max(alpha, score) -> Next Move"]
```

---

## Principal Variation Search (PVS) & Aspiration Windows

In a well-ordered tree, the first move evaluated is the best move with high probability ($>80\%$). Searching subsequent sibling moves with a wide $[\alpha, \beta]$ window is wasteful.

PVS tests every move after the first with a null-window search:
$$[\alpha, \alpha + 1]$$

1. If the scout search fails low ($\text{score} \le \alpha$), the move is proven inferior without searching the full subtree.
2. If the scout search returns a score higher than $\alpha$ without exceeding $\beta$, our assumption failed. The engine widens the window and re-searches the node with $[\text{score}, \beta]$.

### Aspiration Windows
Iterative Deepening Search (IDS) yields a stable score estimate $V$ at depth $d-1$. Instead of starting depth $d$ with $[-\infty, +\infty]$, the search window is bounded to:
$$[V - \delta, V + \delta]$$
where $\delta$ is a tight margin (typically 30–50 millipawns). If search fails low or fails high, the window is expanded exponentially ($2\delta, 4\delta$) until it covers the true score. This narrow initial window triggers early alpha and beta cutoffs throughout the upper plies of the tree.

---

## Quiescence Search

Evaluating non-terminal leaf positions directly with a heuristic function produces the **Horizon Effect**: the engine might evaluate a board where a White soldier is about to be captured on the very next ply as advantageous, simply because the capture falls just outside the search horizon.

The engine extends search at depth 0 using Quiescence Search (`qSearch`):

```java
int qSearch(int alpha, int beta, int ply) {
    int standPat = evaluate();
    if (standPat >= beta) return beta;
    if (alpha < standPat) alpha = standPat;

    int[] tacticalMoves = generateCapturesAndEscapeThreats();
    for (int move : tacticalMoves) {
        makeMove(move);
        int score = -qSearch(-beta, -alpha, ply + 1);
        unmakeMove(move);

        if (score >= beta) return beta;
        if (score > alpha) alpha = score;
    }
    return alpha;
}
```

### Tactical Scope
Unlike chess, where quiescence focuses exclusively on captures, Ashton Tablut requires tracking:
1. **Custodian captures** of both White and Black soldiers.
2. **King escape threats**: Moves that place the King onto a corridor with an unblockable path to the perimeter must be evaluated dynamically to prevent sudden tactical blindspots.

---

## Move Ordering Cascade

Move ordering efficiency determines whether Alpha-Beta approaches its theoretical optimal branching factor:
$$b_{\text{optimal}} = \sqrt{b_{\text{random}}}$$

Moves are generated into a preallocated array and ordered using an in-place selection sort with a multi-tiered priority scoring system:

| Priority Band | Score Range | Move Category | Mechanism |
| :--- | :--- | :--- | :--- |
| **Tier 1** | `1,000,000` | Transposition Table Move | The best move discovered in prior searches or shallower depths. |
| **Tier 2** | `900,000` | Direct Winning Moves | Immediate King escapes or decisive 4-sided King captures. |
| **Tier 3** | `500,000` + material | Tactical Captures | MVV-LVA (Most Valuable Victim - Least Valuable Attacker) heuristic. |
| **Tier 4** | `100,000` / `80,000` | Killer Moves | Two quiet moves per ply that previously caused a beta cutoff. |
| **Tier 5** | `0` .. `50,000` | History Heuristic | A table `history[from][to]` incremented by $\text{depth}^2$ on cutoffs. |

Sorting happens on-demand: the move generator finds the highest-scoring move in a single pass and swaps it to the front. If a beta-cutoff occurs on move 1 or 2, the remaining 40+ legal moves are never sorted.

---

## Dynamic Time Management

Tournament rules mandate hard timeouts per turn (e.g., 60s, 30s, or 15s). Exceeding the deadline forfeit the match.

The engine uses a two-tier time control model:

1. **Predictive Soft Cutoff:** Before launching depth $d+1$, the engine checks elapsed time against the allocated budget:
   $$T_{\text{allocated}} = \frac{T_{\text{remaining}}}{\text{estimated\_turns\_left}} \times \text{safety\_margin}$$
   If the previous depth consumed more than $40\%$ of the remaining budget, the engine skips depth $d+1$ and returns the best move from depth $d$.
2. **Emergency Hard Cutoff:** Inside the recursive search loop, checking the system clock on every node incurs substantial system call overhead. The engine inspects time only every 4,096 nodes using a fast bitwise mask:
   ```java
   if ((nodeCount & 4095) == 0) {
       if (System.currentTimeMillis() >= hardDeadline) {
           stopSearch = true;
       }
   }
   ```
   When `stopSearch` is raised, search functions return immediately, unwinding the call stack to emit the best verified move from the last completed iteration.
