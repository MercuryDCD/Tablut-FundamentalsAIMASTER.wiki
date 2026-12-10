# 06 — Offline Tuning Pipeline (SPSA)

Hand-tuning 24 heuristic weights fails quickly because all features interact. Raising `kingSingleEscape` changes how `kingDistance`, `kingSafeForkThreat`, `kingThroneAbandonPenalty`, and `rhombusBlockade` balance against one another—often making the overall engine weaker.

Instead of tuning manually, DajeGeppetto plays tens of thousands of self-play games in RAM and uses stochastic optimization to improve weights jointly.

This page covers `HeadlessTournament.java`, `train_spsa.py`, the multi-stage Depth-5/6 curriculum (`overnight_60s_pipeline.py`), `train_overnight.py`, atomic checkpointing, `apply_weights.py`, `AblationStudy.java`, and SVD feature auditing.

---

## 1. High-Throughput In-RAM Match Simulator (`HeadlessTournament.java`)

Playing over TCP sockets against `Server.jar` bottlenecks optimization through network serialization and GUI delays. `HeadlessTournament.java` bypasses networking completely, pitting `FastState` directly against `FastState` in RAM:

* **Solving the 67 MB/Game GC Bottleneck (`ThreadLocal<EngineContext>`):** Early simulator prototypes created new search stacks, move arrays, and Transposition Tables for each match—allocating over **67 MB of heap garbage per game** and stalling 8 worker threads under GC pauses. `HeadlessTournament` now binds one `EngineContext` (`SearchEngine`, move arrays, `UndoInfo`, and a compact **1 MB `2^16`-entry Transposition Table**) per thread inside Java `ThreadLocal`, reusing it across millions of moves with **0 heap churn**.
* **Paired Color-Balanced Matches with Common Random Numbers (CRN):** Games always execute in balanced pairs from the **exact same deterministic opening seed** (`--seed`):
  * Game $2k$: Candidate $A$ plays White vs. Candidate $B$ as Black.
  * Game $2k+1$: Candidate $B$ plays White vs. Candidate $A$ as Black from the exact same opening sequence.
  Opening-draw noise cancels across each pair (identical weights score **`50.00%`** by mathematical construction), while separate `winsAWhite` and `winsABlack` counters feed color-regression safety gates.
* **Opening Variety:** Each pair plays `--opening-book-plies 4` (weighted stochastic book moves) followed by `--opening-random-plies 2` seeded random legal moves to evaluate realistic, diverse middlegame transitions.

---

## 2. Simultaneous Perturbation Stochastic Approximation (SPSA)

Our evaluator holds $p = 24$ integer weights (`NUM_WEIGHTS = 24`). Because `COLLINEAR_INDICES = {1, 9, 13}` (`blackCaptured`, `whiteCaptured`, `kingContainment`) are exact linear copies of other terms, SPSA freezes them and optimizes **21 active orthogonal dimensions**.

### 2.1 Why SPSA Beats Finite Differences (2 Evaluations vs. 48)
Classical **Finite Differences** perturb each parameter $i = 1 \dots p$ one at a time ($\theta_i + c$ and $\theta_i - c$). For $p = 24$:

$$\text{Finite Differences Cost} = 2 \times 24 = 48 \text{ match batches per single update}$$

At $N = 100$ games per batch, taking **one single gradient step** requires $4{,}800$ simulated games—making multi-night tuning intractable under binary game outcomes (Win / Loss / Draw).

**Plain intuition for SPSA:** **Simultaneous Perturbation Stochastic Approximation (SPSA)** flips all active weights at the same time in a random $\pm 1$ pattern $\Delta_k$. It runs just **two evaluations** per iteration ($\theta_k + c_k \Delta_k$ vs. $\theta_k - c_k \Delta_k$), regardless of how many parameters exist—delivering a 24× speedup per gradient step.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef state fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef perturb fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef sim fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef gate fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef save fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px

    Start["Weight Vector\ntheta_k (24)"]:::state --> GenDelta["Sample Delta_k\nin {-1, +1}^p"]:::perturb
    GenDelta --> VectorPlus["theta_plus =\ntheta_k + c*D"]:::perturb
    GenDelta --> VectorMinus["theta_minus =\ntheta_k - c*D"]:::perturb

    subgraph CRN["HeadlessTournament.java (Zero-Alloc ThreadLocal · Paired CRN Seeds)"]
        VectorPlus --> SimPlus["N Paired Games\ntheta_plus\n(seed s_k)"]:::sim
        VectorMinus --> SimMinus["N Paired Games\ntheta_minus\n(seed s_k)"]:::sim
    end

    SimPlus --> EvalPlus["y_plus =\n(W+0.5D)/Total\n+ winsABlack"]:::sim
    SimMinus --> EvalMinus["y_minus =\n(W+0.5D)/Total\n+ winsABlack"]:::sim

    EvalPlus --> GradCalc["Gradient g_k =\n(y+ - y-) /\n(2 * c_k * D)"]:::perturb
    EvalMinus --> GradCalc

    GradCalc --> Update["theta_{k+1} =\ntheta_k + a*g\n+ EMA Track"]:::perturb
    Update --> Gate{"Black Gate\nwr >= 0.52 &\nblack_ok?"}:::gate
    Gate -- "Promoted" --> Checkpoint["Atomic Save\nweights.json"]:::save
    Gate -- "Keep" --> NextIter["Next Iter k\nDecay a_k, c_k"]:::state
    Checkpoint --> NextIter
```

### 2.2 Mathematical Equations, Gain Schedules & Objective Function
At optimization step $k$:
1. Sample each active entry independently from a symmetric Bernoulli distribution: $\Delta_{k,i} \in \{-1, +1\}$.
2. Construct two opposing perturbations:

$$\theta_k^+ = \theta_k + c_k \Delta_k, \qquad \theta_k^- = \theta_k - c_k \Delta_k$$

3. Play paired CRN games and compute each configuration's match score $y = \frac{W + 0.5 \cdot D}{W + L + D}$ (with draw-suppression penalties when draw rates stagnate so parameters favor decisive play over passive repetition).
4. Compute all $p$ gradient components from those two evaluations and update:

$$g_{k,i}(\theta_k) = \frac{y(\theta_k^+) - y(\theta_k^-)}{2 c_k \Delta_{k,i}}, \qquad \theta_{k+1} = \theta_k + a_k g_k(\theta_k)$$

5. Decay perturbation radius $c_k$ and step size $a_k$ along Spall's asymptotically convergent schedule:

$$a_k = \frac{a}{(A + k + 1)^\alpha}, \qquad c_k = \frac{c}{(k + 1)^\gamma}$$

* $a$: Initial learning rate scalar; $c$: initial perturbation scale.
* $A$: Stability offset (typically $\sim 10\%$ of planned iterations) preventing oversized noisy jumps during early iterations.
* $\alpha = 0.602$, $\gamma = 0.101$: Theoretical decay exponents guaranteeing stochastic convergence under noisy win-rate measurements.

**Concrete 2-weight numerical example:** Suppose $\theta = [300, 50]$, $c_k = 10$, $a_k = 20$, and coin flips yield $\Delta = [+1, -1]$.
1. $\theta^+ = [310, 40]$ scores $y^+ = 0.60$; $\theta^- = [290, 60]$ scores $y^- = 0.40$.
2. Gradient estimate: $g_1 = \frac{0.60 - 0.40}{2 \cdot 10 \cdot (+1)} = +0.01$, $g_2 = \frac{0.60 - 0.40}{2 \cdot 10 \cdot (-1)} = -0.01$.
3. Updated weights: $\theta_{k+1} = [300 + 20(0.01), \; 50 + 20(-0.01)] = [300.2, 49.8]$ (before integer rounding and domain clamping).

---

## 3. Multi-Stage Depth-5/6 Overnight Pipeline (`scripts/overnight_60s_pipeline.py`)

Tuning all parameters together at shallow Depth 3 or 4 learns short-horizon tricks that break down in 60-second tournament searches (Depth 13–18). To bridge that horizon gap, `scripts/overnight_60s_pipeline.py` chains four Depth-5/6 stages totaling **38,668 self-play games**, while `scripts/train_spsa.py` supports focused stage presets (`material`, `positional`, `micro`, `tactical_compound`, `white_focus`, `all`) and `scripts/train_overnight.py` provides a compact 2-phase Depth 5 ($N=80$) $\to$ Depth 6 ($N=40$) runner with graceful `SIGINT` trapping.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/spsa_pipeline.svg" alt="Phase 17 Multi-Stage Depth-5/6 CRN SPSA Curriculum (38,668 Games)" width="100%"/>
</p>

### 3.1 Four-Stage Depth-5/6 Curriculum (38,668 Games)

| Stage | Checkpoint | Search Depth | Scope & Active Parameters | Iters | Games | Duration | Promotion Gate |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | `stage1_d5_white.json` | Depth 5 | `white_focus`: 11 White indices `[0, 2, 3, 4, 5, 6, 7, 17, 18, 21, 22]` (Black frozen) | `245` | `17,836` | `90.7m` | `wr >= 0.52` |
| **2A** | `stage2a_d6_white.json` | Depth 6 | `white_focus`: 11 White weights seeded from Stage 1 best | `72` | `3,192` | `92.5m` | `wr >= 0.52` |
| **2B** | `stage2b_d5_all.json` | Depth 5 | `all`: all **21 orthogonal weights** (`{1, 9, 13}` frozen) | `184` | `16,142` | `80.7m` | `wr >= 0.52` **AND** `winsABlack + 1 >= incumbentBlackWins` |
| **2C** | `stage2c_d6_all.json` | Depth 6 | `all`: deep joint 21D polish seeded from Stage 2B best | `33` | `1,498` | `52.5m` | `wr >= 0.52` |

### 3.2 Stage 3–5 Shootout, Certified Apply & Rollback Guard
1. **Stage 3 (Multi-Resolution Championship Shootout):** Pits every stage best and Exponential Moving Average (EMA) candidate against baseline `v0_pre_night_anchor.json` across three budgets: Depth 5 (`r1`), unlocked-depth `750 ms` (`r2`), and unlocked-depth `1200 ms` (`r3`), enforcing Black non-regression. **`S2B_d5_all_best`** won (`logs/checkpoints_overnight/selected_winner.json`).
2. **Stage 4 (Certified Apply & Rollback Guard):** `apply_weights.py` injects the winning vector into `HeuristicWeights.java`, compiles cleanly with `javac -encoding UTF-8`, and executes **all 12 pipeline regression suites**—automatically reverting to `v0_pre_night_anchor.json` if any suite fails.
3. **Stage 5 (Optional 60s Referee Validation):** Runs official 60s/move games on `Server.jar` (skipped with `--skip-server`).

```bash
python scripts/overnight_60s_pipeline.py --skip-server
```

---

## 4. Checkpointing, Weight Injection & Diagnostic Tools

### 4.1 Crash-Safe Atomic Checkpointing & Warm Restarts
Writing directly to `checkpoint_weights.json` risks corrupting hours of tuning if power fails or SSH drops mid-write. Instead, `train_spsa.py` serializes to a `.tmp` staging file and performs an atomic POSIX/Windows rename:

```python
temp_file = "checkpoint_weights.json.tmp"
with open(temp_file, "w") as f:
    json.dump(checkpoint_data, f, indent=2)
os.replace(temp_file, "checkpoint_weights.json")
```

When chaining stages, `--warm-restart` loads the trained parameter values while resetting session iteration index $k = 0$ so $a_k$ stays exploratory rather than decaying toward zero. On Windows, the pipeline invokes `SetThreadExecutionState` to prevent OS sleep mid-run.

### 4.2 Weight Injection (`scripts/apply_weights.py`)
```bash
python scripts/apply_weights.py --input checkpoint_weights.json --compile
```
Reads `best_weights` (or `active_weights`) from JSON, patches constants inside `HeuristicWeights.java`, recompiles with UTF-8 encoding into `bin/`, and verifies compilation.

### 4.3 Covariance Audit, Benchmark & Ablation Suites
* **Feature Covariance & SVD Audit (`scripts/analyze_feature_covariance.py` + `FeatureMatrixGenerator.java`):** Generates `20,000` self-play board positions in RAM, exports $\mathbf{X} \in \mathbb{R}^{N \times 24}$ to `feature_matrix.csv`, checks Pearson correlation $|r| > 0.85$, and computes SVD singular values and condition number $\kappa(\mathbf{X})$ to prevent gradient cancellation:
  ```bash
  python scripts/analyze_feature_covariance.py --states 20000 --generate
  ```
* **In-RAM Head-to-Head Benchmark (`scripts/run_tournament.py`):** Evaluates calibrated vs. baseline weight vectors via color-balanced `HeadlessTournament` sets, computing Elo differential and 95% confidence intervals.
* **Java 4-Pillar Ablation Benchmark (`AblationStudy.java`):** Measures isolated impact of Turn-1 opening safety, material-aware draw contempt, Quiescence King evasion, and integrated heuristics directly inside the JVM.
