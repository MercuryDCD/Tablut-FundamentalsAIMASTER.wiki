# Opening Book & Dihedral Symmetry

In tournament matches, spending search time on the first 3–5 moves is inefficient. The initial board topology has known optimal responses that clear escape channels for White and establish perimeter blockades for Black.

Storing every opening variation explicitly would inflate book size. Because the $9 \times 9$ Ashton Tablut board is square and symmetric, the engine leverages the **$D_4$ Dihedral Symmetry Group** to compress opening knowledge by an exact factor of 8.

---

## $D_4$ Group Theory & Coordinate Mapping

The symmetry group of a square ($D_4$) consists of 8 isometric transformations:
1. **$R_0$**: Identity ($0^\circ$).
2. **$R_{90}$**: $90^\circ$ clockwise rotation.
3. **$R_{180}$**: $180^\circ$ rotation.
4. **$R_{270}$**: $270^\circ$ clockwise rotation.
5. **$H$**: Horizontal reflection across the central vertical axis (`e`-file).
6. **$V$**: Vertical reflection across the central horizontal axis (row 5).
7. **$D_1$**: Main diagonal reflection ($a1 \leftrightarrow i9$).
8. **$D_2$**: Anti-diagonal reflection ($a9 \leftrightarrow i1$).

```mermaid
flowchart TD
    Board["Incoming Board State S"] --> Symmetries["Apply 8 D4 Transformations"]
    
    subgraph D4["Dihedral Group Operations"]
        R0["R0: Identity"]
        R90["R90: 90° Rotate"]
        R180["R180: 180° Rotate"]
        R270["R270: 270° Rotate"]
        H["H: Horizontal Flip"]
        V["V: Vertical Flip"]
        D1["D1: Main Diagonal Flip"]
        D2["D2: Anti-Diagonal Flip"]
    end

    Symmetries --> R0
    Symmetries --> R90
    Symmetries --> R180
    Symmetries --> R270
    Symmetries --> H
    Symmetries --> V
    Symmetries --> D1
    Symmetries --> D2

    R0 --> Canon["Canonical Key: min(ZobristHash(T_k(S)))"]
    R90 --> Canon
    R180 --> Canon
    R270 --> Canon
    H --> Canon
    V --> Canon
    D1 --> Canon
    D2 --> Canon

    Canon --> BookLookup[("Opening Book Hash Table")]
    BookLookup --> TransMove["Inverse Transform Best Move T_k^(-1)(M)"]
    TransMove --> Play["Play Move in 0 ms"]
```

### Precomputed Transformation Tables

Rather than calculating matrix rotations dynamically during search, the engine precomputes two static primitive 2D arrays at startup:
- `TRANSFORM[8][81]`: Maps square index $s \in [0..80]$ under symmetry transformation $k \in [0..7]$.
- `INVERSE_TRANSFORM[8][81]`: Maps the transformed square index back to the canonical physical board coordinate.

When an opening position is evaluated, the engine computes the 64-bit Zobrist hash of all 8 symmetric equivalents:
$$K_{\text{canonical}} = \min_{k=0..7} \text{Hash}(T_k(S))$$

The minimum 64-bit integer is chosen as the canonical representative. If $K_{\text{canonical}}$ exists in the opening book, the stored canonical move $M_{\text{canonical}}$ is retrieved and mapped back to the physical board using the inverse transformation:
$$M_{\text{real}} = T_k^{-1}(M_{\text{canonical}})$$

This lookup runs in **$< 0.01\text{ ms}$** without any trigonometric or floating-point calculations.

---

## Canonical Opening Lines

The opening book contains hand-curated master lines covering turns 1 through 5:

### 1. White Strategy: Clearing Cross-Pawns
At the start, the King at `e5` is hemmed in by 4 White defenders at `{e4, e6, d5, f5}`. The opening book executes coordinated clearing moves:
- Moving `e4 -> e3` or `e4 -> e2` to open the vertical escape corridor toward the South camp.
- Moving `d5 -> c5` to clear the horizontal corridor toward the West perimeter.
- If Black commits heavily to one quadrant, White branches to an alternative axis, threatening an escape fork by turn 4.

### 2. Black Strategy: Erecting the Perimeter Web
Black pieces in camps must not rush blindly toward the center. Doing so leaves camp exits open and creates gaps White can slip through. The book prioritizes:
- **Camp-Exit Anchoring:** Moving `e8 -> e7` and `e2 -> e3` to plug central channels while keeping the camps hostile.
- **Rhombus Setup:** Moving flank soldiers (`b5 -> c5` or `h5 -> g5`) to form interlocking capture barriers.

---

## Fallback & Book Exit

Once the board enters an unknown variation (either because turn 5 has passed or the opponent played an off-book move), the book lookup returns `0` (null move).

The engine transitions into the Iterative Deepening Search (IDS) loop, warming up the Transposition Table with depth 1 without latency spikes or thread stalls.
