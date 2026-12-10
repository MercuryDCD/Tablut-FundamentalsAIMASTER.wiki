# 03 — Heuristics & Domain Knowledge

When tree search hits a non-terminal leaf node, static evaluation must estimate which side stands better. In chess, material counting works nearly symmetrically because both players share identical pieces and goals.

In Ashton Tablut, symmetry breaks completely: White commands 9 pieces (King + 8 defenders) trying to reach an outer edge, whereas Black commands 16 attackers trying to seal the board and capture the King.

This page explains all 24 domain features, exact geometric edge cases, single-pass loop fusion, draw contempt, and SVD collinearity filtering across `WhiteHeuristics.java`, `BlackHeuristics.java`, `HeuristicEvaluation.java`, and `HeuristicWeights.java`.

---

## 1. Asymmetric Game Models

* **White's Plan (Breakout & Fork Construction):** Clear inner cross-pawns (`e4, e6, d5, f5`) to open orthogonal lanes, keep defenders close as a protective escort shield, challenge Black's outer ring when necessary, and create **2 simultaneous escape rays** (a fork) so Black cannot intercept both in one turn.
* **Black's Plan (Perimeter Blockade & Swarm Containment):** Keep camp doorway pawns (`e2, e8, b5, h5`) plugged, occupy the 8-point Rhombus ring, preserve outer camp corners (`d9, f9, d1, f1, a4, a6, i4, i6`), link attackers into connected horizontal/vertical/diagonal chains, and swarm any King that breaks into the open field.

---

## 2. All 24 Calibrated Heuristic Weights (`HeuristicWeights.java`)

`HeuristicWeights.java` defines `NUM_WEIGHTS = 24` integer weights calibrated via Phase 17 Depth-5/6 CRN SPSA (`S2B_d5_all_best`), while `fromArray(int[])` supports lengths `15, 16, 17, 21, 22, 24` for backward compatibility. Note that `throneAnvilThreats` (`#20`) is shared symmetrically whenever the Throne `e5` is empty.

### 2.1 White Evaluation Terms (`WhiteHeuristics.java`)

| Weight Name | Value | Exact Feature Formulation |
| :--- | :---: | :--- |
| `whitePiece` | `316` | Material value per surviving White soldier (`whiteCount * w`). |
| `blackCaptured` | `107` | Bonus per captured Black soldier (`(16 - blackCount) * w`) *(frozen collinear in SPSA)*. |
| `kingDistance` | `49` | Penalty per step from King to nearest win square (`MIN_DISTANCE_TO_ESCAPE[kingSq] * w`). |
| `kingSingleEscape` | `1342` | Bonus when King off `e5` has 1 open escape ray; discounted to `w / 4` (25%) if Black can intercept in 1 move. |
| `kingDoubleEscape` | `18905` | Decisive bonus when King off `e5` commands $\ge 2$ open escape rays (unblockable fork). |
| `diamondOccupancy` | `51` | Bonus per pawn in the denser central Diamond: $\max(|D_1|, |D_2|)$ where $D_1 = \{d3, f4, d6, f7\}$ and $D_2 = \{f3, d4, f6, d7\}$. |
| `kingMobility` | `22` | Bonus per empty square the King can legally slide to orthogonally. |
| `kingVulnerabilityPenalty` | `73` | Penalty scaled by 3-zone custodian exposure severity (`evaluateKingVulnerability`), including counter-flank protection. |
| `kingDefenderShieldCohesion` | `18` | Sum of `(3 - chebyshev)` for all White pawns within Chebyshev distance $\le 2$ of the King. |
| `whitePawnDispersionPenalty` | `5` | Quadratic excess dispersion penalty `(manhattan - 3)^2` for pawns $> 3$ steps away (plus `+8` outer-ring / `+6` win-blocking penalties, exempting the 8 Rhombus squares). |
| `kingSafeForkThreat` | `447` | Proactive bonus per safe 1-move King slide creating $\ge 2$ escape corridors (`SAFE_FORKS`); awards `w / 3` (`149`) per safe 1-corridor step if `safeForks == 0`. |
| `kingThroneAbandonPenalty` | `146` | Graduated penalty for vacating `e5` without unblocked escapes (`w` if 0 corridors, `w / 2` if 1 interceptable corridor, `0` otherwise). |

### 2.2 Black Evaluation Terms (`BlackHeuristics.java`)

| Weight Name | Value | Exact Feature Formulation |
| :--- | :---: | :--- |
| `blackPiece` | `98` | Material value per active Black soldier (`blackCount * w`). |
| `whiteCaptured` | `198` | Bonus per eliminated White soldier (`(8 - whiteCount) * w`) *(frozen collinear in SPSA)*. |
| `rhombusBlockade` | `56` | Base bonus per pawn on the 8 Rhombus vertices (`c2, g2, b3, h3, b7, h7, c8, g8`), with closure bonus at $\ge 7$ and 50% endgame halving (`blackCount < 10`). |
| `campFrontPreserved` | `70` | Bonus per camp doorway soldier remaining on `e2, e8, b5, h5` ("Keep the Fronts"). |
| `kingSurroundedThrone` | `47` | Bonus per hostile neighbor / barrier pressing the King on or near `e5` (`evaluateKingEncirclement`). |
| `kingContainment` | `39` | Center confinement reward `(8 - distFromCenter) * w` when $> 0$ *(frozen collinear in SPSA)*. |
| `blackMobility` | `10` | Count of legal orthogonal 1-step adjacent squares open to Black soldiers (`isBlackStepLegal`, respecting camp rules). |
| `blackConnectedChains` | `14` | Count of adjacent pairs of Black soldiers along horizontal, vertical, and both diagonal axes (`+1, +9, +10, +8`). |
| `kingOpenFieldContainment` | `12` | Swarm potential pulling Black pawns within 4 Manhattan steps of King when `distFromCenter >= 2`. |
| `campPinchTraps` | `39` | Count of White pawns adjacent to `IS_CAMP` walls where Black can slide to the opposite empty side in 1 move (`TacticalCutoffs.canBlackSlideTo`). |
| `throneAnvilThreats` | `29` | Empty-Throne anvil capture threats along `e4/e6/d5/f5` (`BlackHeuristics` vs White, AND `WhiteHeuristics` vs Black!). |
| `campPerimeterIntegrityPenalty` | `29` | Penalty per vacated outer camp corner (`d9, a6`, `f9, i6`, `d1, a4`, `f1, i4`) in board quadrants occupied by White pieces or King off `e5`. |

---

## 3. Core Geometric Concepts & Exact Algorithms

### 3.1 True 20-Exit Geometry vs. Ghost Citadels (`BoardConstants.MIN_DISTANCE_TO_ESCAPE`)
The outer perimeter of a $9 \times 9$ board spans 36 edge and corner squares:
* **16** legal escape squares.
* **4** corners (`a1, i1, a9, i9`), also flagged in `IS_WIN_SQUARE_FOR_KING`.
* **12** perimeter camp squares (plus 4 inner camp squares), which White pieces can **never** enter.

Measuring naive distance to the nearest board edge pulled early engines straight into impenetrable Black citadels (*ghost escapes*). `BoardConstants.MIN_DISTANCE_TO_ESCAPE[81]` precomputes exact minimum Manhattan distance strictly to the **20 legal target squares**.

### 3.2 Dynamic 8-Point Rhombus Ring (`BlackHeuristics.evaluateRhombusBlockade`)
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/heuristics_geometry.svg" alt="Black 8-Point Rhombus Blockade vs White Proactive SAFE_FORK and Shield Cohesion" width="100%"/>
</p>

Every orthogonal escape ray from the central $3 \times 3$ cross must pass through one of the **8 Rhombus vertices** (`c2, g2, b3, h3, b7, h7, c8, g8`):

$$\text{RhombusScore} = \begin{cases} \text{raw} / 2, & \text{if } \text{blackCount} < 10 \\ \text{raw}, & \text{otherwise} \end{cases}, \qquad \text{raw} = c \cdot w + \begin{cases} 3w, & c = 8 \\ 2w, & c = 7 \\ 0, & c \le 6 \end{cases}$$

* $c$: Number of Rhombus squares occupied by Black (`0..8`), $w$: `rhombusBlockade`.
* **Closure non-linearity:** Completing 7 or 8 vertices jumps sharply because almost all outer lanes are sealed.
* **Endgame halving (`blackCount < 10`):** When Black drops below 10 attackers, static ring occupation loses value compared to active King hunting, so the score is halved.

### 3.3 Proactive 2-Step Forks (`SAFE_FORKS`), Corridor Safety & Throne Retention
Static ray counts miss winning maneuvers that take one setup slide. When `openCorridors < 2`, `WhiteHeuristics` scans every 1-move legal slide of the King to square $S$ (even starting directly from the Throne `e5`):
1. **Unblockable Fork (`computeKingSafeForks` -> `isSafeForkSquare`):** Accepts square $S$ only if all three conditions hold:
   * Stepping to $S$ opens $\ge 2$ escape corridors (`countCorridorsFromSquare(state, sSq, kSq) >= 2`).
   * Black cannot immediately step onto $S$ (`!TacticalCutoffs.canBlackSlideTo(state, sSq)`).
   * Temporarily moving the King to $S$ is not exposed to a 1-move capture (`!hasImmediateKingCapture`).
2. **Single-Corridor Bridge (`computeKingSafeSingleCorridors`):** Inside the central $3 \times 3$ fortress, Black camp shadows keep `openCorridors == 0`. Whenever `safeForks == 0`, safe 1-move slides yielding 1 corridor earn `kingSafeForkThreat / 3`.
3. **75% Corridor Interception Discount:** If the King currently has `openCorridors == 1` exiting at `exitSq`, `isSingleCorridorInterceptable` walks every square along the escape ray to `exitSq`; if `canBlackSlideTo` reaches any ray square in 1 move, `kingSingleEscape` drops to `kingSingleEscape / 4` (25%).
4. **Graduated Throne Penalty (`kingThroneAbandonPenalty`):** Leaving `e5` incurs `0` penalty when `hasUnblockedEscape` (`openCorridors >= 2 || (openCorridors == 1 && !intercepted) || safeForks > 0 || safeSingles > 0`). Otherwise, leaving with `1` intercepted corridor pays `50%` (`73`), and leaving with `0` corridors pays the full `146`.

### 3.4 Three-Zone King Vulnerability (`evaluateKingVulnerability`)
Custodian risk changes completely depending on where the King stands:
1. **King on `e5` (Throne):** Needs 4 Black attackers. Counts adjacent Black soldiers (`0..3`), jumping to severity `4` when `3` sides are occupied (1 move from mate).
2. **King Adjacent to `e5` (`e4, e6, d5, f5`):** Needs 3 Black attackers. Returns severity `4` when `2` sides are occupied, otherwise `surroundingBlacks * 2`.
3. **King in the Open Field:** Inspects horizontal (East/West) and vertical (North/South) axes separately, treating `BLACK`, `IS_CAMP`, and empty `THRONE` as hostile:
   * Both ends hostile: `+4` threats (lethal capture configuration).
   * 1 end hostile + opposite empty: `+1` threat if guarded by an orthogonal `WHITE` soldier (`hasAdjacentWhiteSoldier`), else `+2`.
   * 1 end hostile + opposite `WHITE` defender: axis neutralized (`0` threats) and increments `counterFlankProtection` (`+1`).
   * **Hard tactical floor:** If `threats >= 4`, returns `threats` untouched; otherwise returns `Math.max(0, threats - counterFlankProtection)`.

### 3.5 Shield Cohesion, Dispersion, Open-Field Swarm & Quadrant Integrity
* **Escort Shield (`kingDefenderShieldCohesion`):** Sums `(3 - max(|r_w - r_k|, |c_w - c_k|))` for every White soldier within Chebyshev distance `<= 2`.
* **Quadratic Dispersion (`whitePawnDispersionPenalty`):** Active only when `openCorridors < 2`. Every White soldier beyond Manhattan distance `3` incurs:

$$\text{DispersionPenalty} = \sum_{w, \; d(w, K) > 3} \Bigl( \bigl(d_{\text{Manhattan}}(w, K) - 3\bigr)^2 + P_{\text{outer}}(w) \Bigr) \times \text{whitePawnDispersionPenalty}$$

  where the extra anti-stranding term $P_{\text{outer}}(w)$ triggers on outer rings (`r <= 1 || r >= 7 || c <= 1 || c >= 7`), adding `+8` (unless `isRhombusContestSquare(r, c)` is true on `c2, g2, b3, h3, b7, h7, c8, g8` so White can break Black's blockade) plus `+6` if `IS_WIN_SQUARE_FOR_KING[sq]` (self-blocking an exit).
* **Open-Field Swarm (`kingOpenFieldContainment`):** Once the King steps outside the central $3 \times 3$ zone ($|r_k - 4| + |c_k - 4| \ge 2$), each Black pawn within 4 Manhattan steps adds:

$$\text{SwarmScore} = \sum_{b \in \text{BlackPieces}} \max\bigl(0, \; 5 - d_{\text{Manhattan}}(b, K)\bigr) \times \text{kingOpenFieldContainment}$$

* **Camp Perimeter Integrity (`campPerimeterIntegrityPenalty`):** Checks four board quadrants (`NW`, `NE`, `SW`, `SE`). Each quadrant activates only when a White pawn sits in that quadrant OR the King (`kSq != THRONE`) sits there; thus on the symmetric opening board `abandonedCorners == 0`. Active quadrants penalize each missing Black pawn on `(d9, a6)`, `(f9, i6)`, `(d1, a4)`, or `(f1, i4)`.
* **Empty-Throne Anvils (`throneAnvilThreats`):** Whenever `board[e5] == EMPTY`, both `BlackHeuristics` and `WhiteHeuristics` check the 4 Throne neighbors (`e4, e6, d5, f5`) to see if an enemy piece sits there with an empty approach square behind it (`e3, e7, c5, g5`) reachable in 1 legal slide (`canBlackSlideTo` / `canWhiteSlideTo`).

### 3.6 Collinearity & SVD Covariance Audit (`analyze_feature_covariance.py`)
When two features move in exact lockstep, SPSA gradient perturbations cancel each other out. `FeatureMatrixGenerator.java` exports feature matrix $\mathbf{X} \in \mathbb{R}^{N \times 24}$ across self-play positions (e.g. `--states 20000`), and `scripts/analyze_feature_covariance.py` inspects the Pearson correlation matrix $\mathbf{R}$, flags pairs with $|r| > 0.85$, and evaluates the SVD condition number $\kappa(\mathbf{X})$.

The audit exposed **3 exact linear dependencies** (`|r| = 1.000`):
1. `blackCaptured` (`#1`) $\leftrightarrow$ `blackPiece` (`#12`)
2. `whiteCaptured` (`#9`) $\leftrightarrow$ `whitePiece` (`#0`)
3. `kingContainment` (`#13`) $\leftrightarrow$ `kingDistance` (`#2`)

SPSA therefore freezes `COLLINEAR_INDICES = {1, 9, 13}` and optimizes **21 active orthogonal dimensions**.

---

## 4. Single-Pass Fusion, Negamax Sign & Zero-Centered Contempt

To eliminate redundant 81-square memory scans, `WhiteHeuristics` fuses shield cohesion and dispersion into one loop over `board[0..80]`, and `BlackHeuristics` fuses chains, mobility, open-field swarm, pinch traps, and quadrant flags into one pass—reaching **30,940,593 evaluations/sec** on one core with zero heap allocations.

$$\text{Score}_{\text{White}}(S) = \text{WhiteHeuristics}(S, w) - \text{BlackHeuristics}(S, w)$$

$$\text{Evaluate}(S) = \begin{cases} +\text{Score}_{\text{White}}(S), & \text{if } \text{turn} = \text{WHITE} \\ -\text{Score}_{\text{White}}(S), & \text{if } \text{turn} = \text{BLACK} \end{cases}$$

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart LR
    classDef state fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef white fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef black fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef math fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef out fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px

    subgraph Extract["Single-Pass 81-Square Loop Fusion"]
        S["FastState\nbyte[81]"]:::state --> W["WhiteHeuristic\n12 Terms\nSAFE_FORKS"]:::white
        S --> B["BlackHeuristic\n12 Terms\nRhombus/Swarm"]:::black
    end

    subgraph Combine["Zero-Sum Linear Differential"]
        W --> W_Score["W = w·f_white"]:::white
        B --> B_Score["B = w·f_black"]:::black
        W_Score --> Diff["Delta = W - B"]:::math
        B_Score --> Diff
    end

    subgraph Negamax["Negamax Polarity"]
        Diff --> Polarity{"turn == WHITE?"}:::math
        Polarity -- "Yes" --> RetWhite["Return +Delta"]:::out
        Polarity -- "No" --> RetBlack["Return -Delta"]:::out
    end
```

### 4.1 Zero-Centered Contempt / Draw Evaluation (`HeuristicEvaluation.evaluateDraw`)
On the asymmetric starting board (9 White vs. 16 Black), `evaluateFromWhitePerspective(new FastState(), weights)` yields a non-zero static bias `whiteBaselineOffset = computeInitialWhiteBias(weights)`.

If a 2-fold repetition scored `0`, whichever player held a negative baseline score would chase draws on Move 2 (**the Draw Attraction Trap**). Instead, `evaluateDraw(state, whiteBaselineOffset)` anchors draws at `whiteBaselineOffset` shifted by clamped material contempt (`1 White ≈ 2 Black`):

$$\text{whiteContempt} = \text{clamp}\!\bigl(-300, \; +300, \; ((2 \cdot \text{whiteCount}) - \text{blackCount}) \cdot 50\bigr)$$

$$\text{Draw}_{\text{White}}(S) = \text{whiteBaselineOffset} - \text{whiteContempt}$$

With `negamax` sign inversion for Black, equal-material positions remain draw-neutral while whichever side holds extra material rejects repetition draws and an outnumbered defender welcomes fortress draws.
