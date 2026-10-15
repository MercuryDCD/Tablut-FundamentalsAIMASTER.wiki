# Heuristics & Domain Knowledge

Ashton Tablut is fundamentally asymmetric. White commands high mobility and a win condition based on velocity (reaching the border), while Black holds a 2:1 numerical superiority ($16$ vs $8$) and must build an airtight containment web.

A symmetric evaluation function will fail. The engine relies on specialized evaluation modules that balance positional geometry, corridor control, and tactical structures.

```mermaid
flowchart LR
    State["FastState"] --> FeatExtract["Extract Tactical Features"]

    subgraph Eval["Evaluation Components"]
        Mat["Asymmetric Material Balance"]
        Corridor["King Corridors & Escape Forks"]
        Blockade["Black Rhombus & Citadel Anvils"]
        Swarm["Containment Distance Field"]
        Mobility["Legal Move Freedom"]
    end

    FeatExtract --> Mat
    FeatExtract --> Corridor
    FeatExtract --> Blockade
    FeatExtract --> Swarm
    FeatExtract --> Mobility

    Mat --> LinearComb["Linear Combination: sum(w_i * f_i)"]
    Corridor --> LinearComb
    Blockade --> LinearComb
    Swarm --> LinearComb
    Mobility --> LinearComb

    LinearComb --> Out["Final Score (relative to SideToMove)"]
```

---

## Evaluation Components

### 1. Asymmetric Material Balance
Soldiers have different tactical values depending on which side controls them:
- **White Soldier:** Worth significantly more than a Black soldier because White starts with only 8 defenders. Losing a single defender severely degrades the King's escort.
- **Black Soldier:** Can be traded aggressively if the trade maintains a closed perimeter around the Throne.

The base material score is calculated as:
$$\Delta M = w_{\text{white\_piece}} \cdot N_{\text{white}} - w_{\text{black\_piece}} \cdot N_{\text{black}}$$

### 2. King Corridors & Escape Forks
The King wins by reaching any of the 16 perimeter escape squares. Evaluation tracks:
- **Free Paths to Perimeter:** Raycasts along all four orthogonal directions from the King's current coordinate. If a ray has no pieces, no camps, and no Throne between the King and an escape square, an immediate win threat is declared.
- **Double-Threat Forks:** If the King controls two orthogonal escape paths simultaneously, Black cannot block both in a single turn. The engine detects this topology and assigns a decisive near-mate score ($> 80,000$).

### 3. Rhombus Blockade & Citadel Anvils
For Black, the winning strategy is not chasing the King directly, but occupying key anchor squares outside the camps to form a closed perimeter:
- **Rhombus Formation:** Anchoring Black pieces on `{c5, e3, g5, e7}` and `{d4, f4, d6, f6}`. These squares prevent the King from ever breaking into the outer quadrants.
- **Citadel Hostility:** Camps act as unpassable walls for White and as permanent capture anvils. A Black soldier placed adjacent to an empty camp controls the adjacent squares without risk of being flanked from the camp side.

### 4. Swarm Containment Gradient
When the King leaves the Throne, Black pieces must converge to prevent him from reaching an open corridor. 

Earlier engine iterations suffered from "standoff draws" where Black pieces circled the board without closing in. To solve this, the engine uses a **Swarm Distance Field**:
$$\text{SwarmScore} = \sum_{b \in \text{BlackPieces}} \text{Dist}(b, \text{King})$$
where $\text{Dist}(b, \text{King})$ is the Chebyshev distance ($\max(|x_b - x_k|, |y_b - y_k|)$). Minimizing this sum creates a continuous gradient that pulls Black soldiers toward the King like a gravitational field, eliminating passive waiting moves.

### 5. Keep Fronts & Pin Barriers
White defenders positioned directly adjacent to the King (acting as a "Keep Front") protect him from 2-sided custodian pinches. The engine rewards formations where:
1. Defenders flank the King on orthogonal sides.
2. Defenders are backed by an edge or barrier so they cannot be captured from behind.

---

## Mathematical Formulation

The final board evaluation is a weighted linear combination of extracted feature scores:

$$\text{Eval}(S) = \sum_{i=1}^{n} w_i \cdot f_i(S)$$

| Parameter ($w_i$) | Feature Description ($f_i$) | Strategic Purpose |
| :--- | :--- | :--- |
| `W_PIECE` | Count of active White soldiers | Preserves escort formation |
| `B_PIECE` | Count of active Black soldiers | Attrition and swarm strength |
| `K_ESCAPE_1` | 1 unblocked move to an escape square | Near-terminal escape threat |
| `K_ESCAPE_2` | Unblockable 2-way escape fork | Forces decisive White win |
| `B_RHOMBUS` | Black pieces on rhombus anchor points | Perimeter blockade stability |
| `SWARM_DIST` | Total Chebyshev distance from Black to King | Active King containment |
| `K_MOBILITY` | Orthogonal squares accessible to the King | Board control & escape options |
| `B_CITADEL_GUARD`| Black soldiers guarding camp exits | Prevents White flank runs |

The weight vector $\vec{w}$ is not hand-tuned; it is optimized offline using the SPSA pipeline over hundreds of thousands of simulated games.
