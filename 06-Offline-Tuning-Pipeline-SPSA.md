# Offline Tuning Pipeline (SPSA)

Evaluating positions effectively requires balancing dozens of heuristic weights: material ratios, corridor threats, swarm gradients, and blockade anchor points. Tuning these weights by hand is slow, unscientific, and prone to local optima.

The engine uses an automated offline optimization pipeline based on **Simultaneous Perturbation Stochastic Approximation (SPSA)** running over a zero-overhead headless tournament simulator.

---

## Headless Simulation Harness

Running matches through the official referee server (`Server.jar`) introduces socket serialization overhead, GUI rendering delays, and file I/O latency. A single match can take 15–30 seconds, making large-scale parameter tuning impractical.

The engine includes `HeadlessTournament`, an in-memory simulation runner:
- Simulates `FastState vs FastState` completely inside CPU registers and L1 cache.
- Bypasses TCP sockets, JSON serialization, and GUI dispatch threads entirely.
- Executes complete 50-ply matches in **under 15 milliseconds** per thread.
- Scales across all available CPU cores, enabling batches of 10,000+ matches per hour on standard multi-core hardware.

---

## SPSA Optimization Algorithm

Standard finite-difference gradient estimation requires perturbing each parameter one by one. For $P$ parameters, computing a single gradient step requires $2P$ evaluations. With 15+ heuristic weights, each iteration would require hundreds of matches.

SPSA approximates the entire gradient vector using only **two measurements**, regardless of the dimension of the parameter space.

```mermaid
flowchart TD
    Weights["Current Weight Vector W_k"] --> Perturb["Generate Bernoulli Vector Delta_k in {-1, +1}^p"]
    
    Perturb --> PlusState["W_plus = W_k + c_k * Delta_k"]
    Perturb --> MinusState["W_minus = W_k - c_k * Delta_k"]

    PlusState --> SimPlus["Run Batch Matches (W_plus vs Baseline)"]
    MinusState --> SimMinus["Run Batch Matches (W_minus vs Baseline)"]

    SimPlus --> EvalPlus["Score Y_plus (Win Rate)"]
    SimMinus --> EvalMinus["Score Y_minus (Win Rate)"]

    EvalPlus & EvalMinus --> Grad["Approximate Gradient: g_k = (Y_plus - Y_minus) / (2 * c_k * Delta_k)"]
    Grad --> Update["Update Weights: W_(k+1) = W_k + a_k * g_k"]
    Update --> Checkpoint["Atomic JSON Checkpoint"]
    Checkpoint --> NextIter["k = k + 1 -> Next Iteration"]
```

### Mathematical Formulation

At iteration $k$:
1. **Random Perturbation:** A perturbation vector $\Delta_k \in \{-1, +1\}^p$ is generated using independent symmetric Bernoulli distributions.
2. **Dual Evaluations:** Two candidate parameter sets are constructed:
   $$\vec{w}_k^+ = \vec{w}_k + c_k \Delta_k, \quad \vec{w}_k^- = \vec{w}_k - c_k \Delta_k$$
3. **Simulated Tournament:** Both candidate sets play a round-robin tournament of $N$ games (swapping colors to eliminate first-player bias) against a fixed baseline, yielding win scores $Y_k^+$ and $Y_k^-$.
4. **Gradient Approximation:** The simultaneous gradient component for parameter $i$ is estimated as:
   $$\hat{g}_{ki} = \frac{Y_k^+ - Y_k^-}{2 c_k \Delta_{ki}}$$
5. **Parameter Update:**
   $$\vec{w}_{k+1} = \vec{w}_k + a_k \hat{g}_k$$

### Gain Sequences & Decay Schedules
The step sizes $a_k$ (learning rate) and $c_k$ (perturbation magnitude) decay over time to guarantee convergence:
$$a_k = \frac{a}{(k + 1 + A)^\alpha}, \quad c_k = \frac{c}{(k + 1)^\gamma}$$
Standard Spall coefficients are applied: $\alpha = 0.602$, $\gamma = 0.101$, and stability constant $A \approx 10\% \text{ of max iterations}$.

---

## Objective Loss Function & Draw Penalization

In Ashton Tablut, engines with high draw rates often mask tactical weaknesses. The objective scoring function rewards decisive play:

$$\text{Score} = \frac{N_{\text{wins}} + 0.15 \cdot N_{\text{draws}}}{N_{\text{total}}}$$

By weighting draws at only $0.15$ (rather than standard chess $0.50$), SPSA heavily penalizes passive strategies that cycle moves to force repetition draws. This pressure drove the engine to develop aggressive White escape branches and active Black containment swarms.

---

## Atomic Checkpointing & Live Parameter Injection

Training runs can span days across thousands of iterations. The tuning pipeline writes parameter updates atomically to avoid corruption:

```python
# Atomic write pattern in Python tuning coordinator
temp_file = "weights_checkpoint.json.tmp"
with open(temp_file, "w") as f:
    json.dump(current_weights, f, indent=2)
os.replace(temp_file, "checkpoint_weights.json")
```

The Java engine includes a runtime configuration loader. It inspects `checkpoint_weights.json` on initialization and hot-reloads the weights vector without requiring re-compilation of the codebase.
