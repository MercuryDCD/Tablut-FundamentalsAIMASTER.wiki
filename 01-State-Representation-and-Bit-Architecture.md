# 01 — State Representation & Bit Architecture

A game-playing engine spends almost all of its CPU time generating moves, testing custodian captures, and rolling back board updates. Because deep search visits tens of millions of positions per second, slow heap memory lookups or object allocations quickly become the main bottleneck.

In Java, allocating objects like `new Board()` or `new Move()` at every recursive call fills up the heap and forces the **Garbage Collector (GC)** to pause execution threads. Under a strict 60-second clock, even one unexpected GC pause risks a timeout forfeit.

This page explains the zero-allocation domain layer across `BoardConstants.java`, `FastState.java`, `Move.java`, `MoveGenerator.java`, `UndoInfo.java`, and `ZobristHash.java`.

---

## 1. Flat 81-Byte Memory Layout (`FastState.java` & `BoardConstants.java`)

`FastState` stores the board inside a single one-dimensional primitive byte array paired with primitive scalars for instant $O(1)$ counters and rule checks:

```java
public final byte[] board = new byte[81]; // 0..80 (row * 9 + col)
public byte turn;         // BoardConstants.WHITE_TURN (1) or BLACK_TURN (2)
public byte kingSquare;   // Direct 0..80 index of the White King
public byte whiteCount;   // Active White soldiers (0..8)
public byte blackCount;   // Active Black soldiers (0..16)
public byte winner;       // WINNER_NONE (0), WHITE (1), BLACK (2), DRAW (3)
public long zobristHash;  // Incremental 64-bit board fingerprint
```

Each square index follows row-major arithmetic `sq = row * 9 + col`, running from `0` (`a1`, bottom-left) to `80` (`i9`, top-right):

```text
   Index = row * 9 + col

        a(0)  b(1)  c(2)  d(3)  e(4)  f(5)  g(6)  h(7)  i(8)
      +-----+-----+-----+-----+-----+-----+-----+-----+-----+
 8(9) |  72 |  73 |  74 |  75 |  76 |  77 |  78 |  79 |  80 |
 7(8) |  63 |  64 |  65 |  66 |  67 |  68 |  69 |  70 |  71 |
 6(7) |  54 |  55 |  56 |  57 |  58 |  59 |  60 |  61 |  62 |
 5(6) |  45 |  46 |  47 |  48 |  49 |  50 |  51 |  52 |  53 |
 4(5) |  36 |  37 |  38 |  39 |  40 |  41 |  42 |  43 |  44 |  (e5 = 40)
 3(4) |  27 |  28 |  29 |  30 |  31 |  32 |  33 |  34 |  35 |
 2(3) |  18 |  19 |  20 |  21 |  22 |  23 |  24 |  25 |  26 |
 1(2) |   9 |  10 |  11 |  12 |  13 |  14 |  15 |  16 |  17 |
 0(1) |   0 |   1 |   2 |   3 |   4 |   5 |   6 |   7 |   8 |
      +-----+-----+-----+-----+-----+-----+-----+-----+-----+
```

### 1.1 Architectural Trade-Off: `byte[81]` vs. 128-Bit Bitboards
In chess ($8 \times 8 = 64$ squares), engines pack pieces into 64-bit integers (`long`) and scan sliding rays in single CPU instructions (`popcnt`, `tzcnt`).

Ashton Tablut has **81 squares**, so a single 64-bit word cannot represent the board. Using two 64-bit `long` words creates split-word overhead:
* Crossing the boundary between square 63 (`a8` index 63) and square 64 (`b8` index 64) forces extra shifts, masks, and branches along orthogonal rays.
* Tablut sliding rules depend not only on occupancy, but also on whether the destination belongs to the moving Black pawn's original citadel.

By contrast, `byte[81]` uses zero split-word math and occupies just 81 bytes. Because x86-64 CPUs transfer memory in 64-byte **L1 cache lines**, the entire board array sits comfortably inside **two adjacent cache lines** (`128` bytes), giving near-zero latency lookups (`board[sq]`) at **85,048,952 nodes per second** in Depth-4 Perft (`19,159,224` nodes in `0.22s`).

### 1.2 Precomputed Static Geometry (`BoardConstants.java`)
To eliminate runtime divisions and geometry checks inside the search loop, `BoardConstants` initializes immutable lookup tables once at JVM startup:

```java
public static int coord(int r, int c) { return r * 9 + c; }
public static int row(int sq)         { return sq / 9; }
public static int col(int sq)         { return sq % 9; }
```

* **Pieces:** `EMPTY = 0`, `WHITE = 1`, `BLACK = 2`, `KING = 3`; Center Throne: `THRONE = 40` (`e5`).
* **`IS_CAMP[81]`:** `true` on all 16 camp squares (`d9, e9, f9, e8`, `d1, e1, f1, e2`, `a4, a5, a6, b5`, `i4, i5, i6, h5`).
* **`CAMP_ID[81]`:** Returns `0` (North), `1` (South), `2` (West), `3` (East), or `-1` for normal squares.
* **`IS_ESCAPE[81]`:** `true` on the 16 official perimeter escape squares.
* **`IS_WIN_SQUARE_FOR_KING[81]`:** `true` on all 20 non-camp perimeter squares (16 escapes + 4 corners `a1, i1, a9, i9`).
* **`IS_CAMP_ANVIL[81]`:** `true` on the 12 non-entrance camp squares acting as capture walls for White (excluding `a5, i5, e1, e9`).
* **`MIN_DISTANCE_TO_ESCAPE[81]`:** True minimum Manhattan distance from each square strictly to the 20 legal win squares.
* **`SQUARE_NAME[81]`:** Preformatted algebraic names (`SQUARE_NAME[40] == "e5"`).

---

## 2. Ray-Cast Move Generation (`MoveGenerator.java`)

Tablut pieces slide orthogonally like rooks across empty squares. `MoveGenerator.generateMoves(state, moveList, offset)` writes all legal moves into a preallocated `int[MAX_MOVES]` array (`MAX_MOVES = 256`; typical branching factor is `30–60`, strictly under `150` max legal moves).

For every square holding an active piece, the generator scans four orthogonal directions (`East +1`, `West -1`, `North +9`, `South -9`):
* **White (`WHITE` or `KING`):** The ray advances until it hits the board edge, any occupied square (`board[target] != EMPTY`), `THRONE` (`e5`), or any camp square (`IS_CAMP[target]`).
* **Black (`BLACK`):** `scanBlackRay` records `fromCampId = CAMP_ID[sq]` and checks each destination square:
  * If `targetCampId == -1` (normal board square), the move is legal and the ray continues.
  * If `targetCampId != -1` and `fromCampId == targetCampId`, the Black pawn is still sliding inside its own **starting camp**—legal, so the move is emitted and the ray continues.
  * If `targetCampId != -1` and `fromCampId != targetCampId` (either the pawn started outside `-1`, or reached a different citadel), the square is forbidden and the ray terminates (`break`).

Notice that because `FastState` enforces the same rule on every move, a Black soldier that leaves its camp (`fromCampId == -1`) can never step onto or slide through any citadel again.

---

## 3. Packing a Move into One 32-Bit Integer (`Move.java`)

Every board coordinate ranges from `0` to `80`, which fits in **7 bits** ($2^7 = 128 > 80$). A complete move therefore requires only 14 bits total and fits inside one primitive 32-bit `int` passed by value in CPU registers:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/MercuryDCD/Tablut-FundamentalsAIMASTER/assets/bit_architecture.svg" alt="Zero-Allocation Memory Layout and Primitive Bit-Packing" width="100%"/>
</p>

```java
public final class Move {
    public static final int NULL_MOVE = 0;
    private static final int COORD_MASK = 0x7F; // 7 bits (0..127)

    public static int encode(int from, int to) {
        return (from & COORD_MASK) | ((to & COORD_MASK) << 7);
    }

    public static int getFrom(int move) {
        return move & COORD_MASK;
    }

    public static int getTo(int move) {
        return (move >>> 7) & COORD_MASK;
    }
}
```

* Bits `0..6` (7 bits): `from` square (`0..80`).
* Bits `7..13` (7 bits): `to` square (`0..80`).
* Bits `14..31`: unused (`0`), reserving upper bits without affecting 16-bit Transposition Table storage (`move & 0xFFFF`).
* Debugging helpers `Move.toUci(move)` (`"e4e3"`) and `Move.toString(move)` (`"e4->e3"`) format strings only outside hot search loops.

**Concrete bit-packing example:** Moving the King from `e5` (`sq = 40`) to `e4` (`sq = 31`):
1. `from = 40` (`0101000`₂) fills bits `0..6`.
2. `to = 31` (`0011111`₂) shifts left 7 bits into bits `7..13`: `31 << 7 = 3968`.
3. Bitwise OR yields `40 | 3968 = 4008` (`0x0FA8`), recovered via `4008 & 0x7F = 40` and `(4008 >>> 7) & 0x7F = 31`.

---

## 4. Zero-Allocation Make and Unmake (`UndoInfo.java`)

Copying an 81-byte array at millions of tree nodes wastes memory bandwidth. Instead, `SearchEngine` maintains **one single mutable `FastState`** and a stack of `MAX_DEPTH` preallocated `UndoInfo` structs—one struct per search ply:

```java
public final class UndoInfo {
    public int capturedCount;
    public final int[] capturedSquares = new int[3];
    public final byte[] capturedPieces = new byte[3];
    public byte oldKingSquare;
    public byte oldTurn;
    public long oldZobristHash;

    public void reset() {
        this.capturedCount = 0;
    }

    public void addCapture(int sq, byte piece) {
        capturedSquares[capturedCount] = sq;
        capturedPieces[capturedCount] = piece;
        capturedCount++;
    }
}
```

**Why is the capture array size capped at 3?** When a piece slides along an orthogonal ray and stops on square `to`, the square behind it along the motion ray was empty. Thus, the moved piece can flank enemies in at most three orthogonal directions: straight ahead and to its left and right. Capturing more than 3 pieces in one Ashton move is geometrically impossible.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef fwd fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef rec fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef undo fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef dec fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px

    subgraph Forward["Traversing Forward: makeMove(move, undo)"]
        A["Reset UndoInfo\nat current ply"]:::fwd --> B["Save Turn,\nKingSq, Hash"]:::fwd
        B --> C["board[to]=p\nboard[from]=0"]:::fwd
        C --> D["XOR Zobrist\nmoved piece"]:::fwd
        D --> E{"Custodian\nCaptures?"}:::dec
        E -- "Yes (0..3)" --> F["Remove Pawns\nLog UndoInfo"]:::fwd
        E -- "No" --> G["Flip Turn\nXOR TURN_KEY"]:::fwd
        F --> G
    end

    subgraph Recursion["Recursive Tree Search"]
        G --> H["negamax(d-1,\n-b, -a, ply+1)"]:::rec
    end

    subgraph Unwind["O(1) Rollback: unmakeMove(move, undo)"]
        H --> I["Restore board\nfrom UndoInfo"]:::undo
        I --> J["Reinsert Pawns\nfrom UndoInfo"]:::undo
        J --> K["Restore KingSq\nTurn & Hash"]:::undo
    end
```

---

## 5. Ashton Capture Rules in `FastState.java`

Captures in Ashton Tablut are **active** and **custodian**: moving voluntarily between two opposing pieces is safe, while actively sandwiching an enemy piece directly adjacent to your landing square `to` captures it.

### 5.1 Hostile Anvils (Barriers)
After landing on `to`, `FastState` inspects `opp1 = to + step` and `opp2 = to + 2 * step` along all 4 steps (`+1, -1, +9, -9`):
* **Empty Throne (`e5`):** Acts as a hostile capture anvil for both White and Black.
* **Citadels (Camps):**
  * **Black captures:** Black treats **all 16** camp squares as hostile anvils (`isHostileBarrierForBlack`).
  * **White captures:** Under Ashton rules, White can only use the **12 non-entrance camp squares** (`IS_CAMP_ANVIL[opp2]`), never the 4 doorway squares `a5, i5, e1, e9`.

### 5.2 King Capture Mechanics
Because the King has special fortress rules, `FastState.checkCapturesByBlack` distinguishes three cases:
1. **King on Throne (`e5`):** Must be surrounded by Black soldiers on **all 4** orthogonal neighbors (`e4, e6, d5, f5`).
2. **King Adjacent to Throne (`e4, e6, d5, f5`):** Must be surrounded by Black soldiers on the **3 remaining** orthogonal sides (the empty Throne supplies the 4th wall).
3. **King in the Open Field:** Standard 2-sided custodian capture between two Black soldiers, or between one Black soldier and a hostile anvil (Throne or Camp).

```java
// Open-field White soldier capture check inside FastState.java
int opp1 = to + step;
int opp2 = to + 2 * step;
if (board[opp1] == WHITE && (board[opp2] == BLACK || isHostileBarrierForBlack(opp2))) {
    board[opp1] = EMPTY;
    undo.addCapture(opp1, WHITE);
    whiteCount--;
}
```

---

## 6. 64-Bit Incremental Zobrist Hashing (`ZobristHash.java`)

Transposition lookups and 2-fold repetition checks require a compact 64-bit fingerprint of the board state. Re-scanning all 81 squares at every search node would waste too many cycles.

**Plain intuition:** Assign a unique 64-bit random serial number to every `(square, piece)` pair plus one extra number for Black's turn. The board's hash is the bitwise XOR (`^`) of all pieces currently standing on the board. Because XOR cancels identical values ($K \oplus K = 0$), moving a piece updates the hash in 3 CPU instructions without scanning the board.

### 6.1 Deterministic Key Layout
At JVM startup, `ZobristHash` initializes static 64-bit keys using Java's deterministic linear congruential generator `new Random(0x5441424C55544149L)` (`"TABLUTAI"` in ASCII hex):

```java
public static final long[][] PIECE_KEYS = new long[81][4];
public static final long BLACK_TURN_KEY;
```

* `PIECE_KEYS[sq][EMPTY] = 0L`: Empty squares contribute nothing to the XOR sum.
* `PIECE_KEYS[sq][WHITE]`, `PIECE_KEYS[sq][BLACK]`, `PIECE_KEYS[sq][KING]`: Deterministic 64-bit random keys for each square `0..80`.
* `BLACK_TURN_KEY`: Single 64-bit random constant XORed when `turn == BLACK_TURN`.

### 6.2 $O(1)$ Incremental Update Equations
When piece $P$ slides from square $u$ to square $v$ and flips the turn:

$$\text{Hash}' = \text{Hash} \oplus \text{Key}(P, u) \oplus \text{Key}(P, v) \oplus \text{BlackTurnKey}$$

If the move captures enemy piece $P_{\text{cap}}$ at square $c$ (up to 3 captures logged in `UndoInfo`), each capture toggles out its key:

$$\text{Hash}'' = \text{Hash}' \oplus \text{Key}(P_{\text{cap}}, c)$$

* $\text{Hash}$: 64-bit state hash before the move.
* $\text{Key}(P, u)$: 64-bit constant from `PIECE_KEYS[u][P]`.
* $\text{BlackTurnKey}$: Turn-parity key toggled on every move.

**Concrete example:** White moves a soldier (`P = 1`) from `e4` (`31`) to `e3` (`22`) with zero captures:
1. Toggle old square off: `hash ^= PIECE_KEYS[31][1]`.
2. Toggle new square on: `hash ^= PIECE_KEYS[22][1]`.
3. Switch active turn to Black: `hash ^= BLACK_TURN_KEY`.
4. When `unmakeMove` unwinds the recursion, it restores `state.zobristHash = undo.oldZobristHash` directly in 1 cycle without touching `PIECE_KEYS`.
