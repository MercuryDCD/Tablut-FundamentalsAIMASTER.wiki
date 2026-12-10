# 07 — Protocol, CLI & Execution

Competing in the official UNIBO tournament requires strict compliance with network framing, command-line arguments, deadline cutoffs, and CPU quiescence rules. One framing error, deadlocked thread, or 1-millisecond timeout overshoot causes immediate disqualification.

This page documents the TCP protocol (`TablutAgentClient.java`), board translation (`StateAdapter.java`), two-tier time manager (`SearchEngine.java`), VM constraints, `runmyplayer.sh`, and local test/match harnesses.

---

## 1. TCP Wire Protocol & Board Translation

The official referee server (`Server.jar`) listens on two fixed TCP ports:
* **White Player:** Port `5800`
* **Black Player:** Port `5801`

### 1.1 4-Byte Big-Endian Length-Prefixed Framing
Every wire packet carries a **4-byte Big-Endian integer length prefix** (`>i`, network byte order) specifying the exact byte length of the UTF-8 string immediately following it:

```text
+-----------------------------------+------------------------------------+
| Payload Length (4 Bytes)          | UTF-8 Payload String               |
| Big-Endian Integer (network order)| (Player Name or Board State JSON)  |
+-----------------------------------+------------------------------------+
```

Inherited from `TablutClient`, `TablutAgentClient` exchanges framed JSON strings via `DataOutputStream` and `DataInputStream`:

```java
// Write framed JSON string
byte[] bytes = jsonString.getBytes(StandardCharsets.UTF_8);
outputStream.writeInt(bytes.length);
outputStream.write(bytes);
outputStream.flush();

// Read framed JSON string (kernel blocks with 0.0% CPU until server sends)
int length = inputStream.readInt();
byte[] buffer = new byte[length];
inputStream.readFully(buffer);
String response = new String(buffer, StandardCharsets.UTF_8);
```

### 1.2 Match Lifecycle, `StateAdapter.java` & Server Sync
1. **Connect & Handshake:** `TablutAgentClient` opens TCP connection to `<SERVER_IP>:<PORT>` and sends player name `"DajeGeppetto"`.
2. **Board Ingestion (`StateAdapter.loadFromState`):** Reads UNIBO `StateTablut` (`State.Pawn[9][9]`), flattens into our `byte[81]` array (`sq = row * 9 + col`), sets `whiteCount`, `blackCount`, `kingSquare`, and recomputes 64-bit `zobristHash`.
3. **Capture-Triggered Repetition Reset:** Whenever `whiteCount` or `blackCount` decreases relative to the previous board, `TablutAgentClient` resets `historyCount = 0`. Because captures permanently alter material, prior boards can never repeat—matching `drawConditions.clear()` inside the official `Server.jar` so engine and referee agree 100% on 2-fold draws.
4. **Action Dispatch (`StateAdapter.toAction`):** Converts the selected 32-bit `int` move back to algebraic UNIBO `Action` JSON (`{"from":"e7","to":"f7","turn":"WHITE"}`) and waits for the next server state broadcast.

```mermaid
sequenceDiagram
    autonumber
    participant Server as Referee Server (Server.jar)
    participant Client as TablutAgentClient (DajeGeppetto)
    participant Pool as 4-vCPU Lazy SMP Pool

    rect rgba(30, 58, 95, 0.25)
        Note over Server,Client: Connection & Handshake
        Client->>Server: Connect TCP Socket (Port 5800 WHITE / 5801 BLACK)
        Client->>Server: Write Player Name ("DajeGeppetto", 4-byte Big-Endian prefix)
        Server->>Client: Broadcast Initial Board State JSON
    end

    loop Match Lifecycle
        alt Agent's Turn
            rect rgba(6, 78, 59, 0.25)
                Client->>Pool: Wake 4 Workers (IDS + PVS + LMR, 96% Budget)
                Note over Pool: 82% Soft Cutoff (dynamic b_eff)<br/>+ Verified Partial-Depth Root Adoption
                Pool-->>Client: Best Move (or < 5 ms Fast-Path Cutoff / Book Hit)
                Client->>Pool: Set stopped = true & Join All Threads
                Client->>Server: Send Action JSON {"from":"e7","to":"f7","turn":"WHITE"}
                Server->>Client: Broadcast Confirmed Updated State JSON
            end
        else Opponent's Turn
            rect rgba(59, 7, 100, 0.25)
                Note over Client,Pool: Strict Kernel Blocking Read: in.readFully()<br/>0.0% CPU Usage · All Worker Threads Parked
                Server->>Client: Broadcast Opponent Move & New State JSON
            end
        end
    end

    Note over Server,Client: Terminal State Reached (WHITEWIN / BLACKWIN / DRAW)
    Client->>Client: Close TCP Socket & Clean Executor Shutdown
```

---

## 2. Dynamic Time Management (`timeSafetyRatio = 0.96`)

The server passes `<TIMEOUT_SECONDS>` on startup (60s standard, or shorter 30s/15s/10s tests). Going 1 ms over the deadline forfeits the game.

`TablutAgentClient` sets `timeSafetyRatio = 0.96`, yielding `allocatedTimeMs = timeoutMs * 0.96` (`57.6s` on a `60s` clock—leaving a `2.4s` buffer for worker joins, JSON serialization, and TCP round-trip).

### 2.1 Two-Tier Cutoff Architecture & Partial-Depth Adoption
1. **Tier 1 (Predictive Soft Cutoff at 82%):** Before launching Depth $d+1$, `SearchEngine` / `ParallelSearchEngine` update the empirical effective branching factor $b_{\text{eff}}$ via exponential smoothing for $d \ge 3$:

$$b_{\text{eff}} \leftarrow 0.65 \, b_{\text{eff}} + 0.35 \cdot \text{clamp}\!\left(2.2, \; 3.5, \; \frac{T_d}{T_{d-1}}\right)$$

   * $T_d, T_{d-1}$: Measured durations of the two last finished depths.
   * If `elapsed >= 0.82 * allocatedTimeMs` **and** `elapsed + 0.50 * (T_d * b_eff) > allocatedTimeMs`, Depth $d+1$ does not start.
2. **Tier 2 (Emergency Hard Cutoff at 96%):** Calling `System.currentTimeMillis()` at every tree node would slow search via clock syscalls. Instead, `negamax` polls the clock every $2^{12} = 4096$ nodes using single-cycle bitwise masking (`(nodesVisited & 4095) == 0`), and `QuiescenceSearch` polls every `1024` nodes (`(qsNodes & 1023) == 0`):
   ```java
   if ((nodesVisited & 4095) == 0) {
       if (System.currentTimeMillis() >= hardDeadlineMs) {
           this.stopped = true;
           return 0; // Unwind search cleanly within ~1-2 ms
       }
   }
   ```
3. **Verified Partial-Depth Root Adoption:** If the 96% hard deadline stops Depth $d+1$ **after** `rootMoves[0]` completed and a non-hanging candidate achieved a full in-window PVS score (`alpha < bestScoreThisDepth < beta`), the engine safely adopts that deeper verified move instead of throwing away the iteration.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart LR
    classDef ok fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef warn fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef stop fill:#7f1d1d,stroke:#ef4444,color:#fee2e2,stroke-width:1.5px
    classDef adopt fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px

    Start["0% Start IDS\nalloc = 0.96*T"]:::ok --> Mid["Depth d Done\nUpdate b_eff\nin [2.2, 3.5]"]:::ok
    Mid --> Soft{"Elapsed>=82% &\nProj > alloc?"}:::warn
    Soft -- "No" --> NextD["Depth d + 1\nPoll /4096"]:::adopt
    Soft -- "Tier 1 Stop" --> ReturnPrev["Return Depth d\nBest Move"]:::ok
    NextD --> Hard{"96% Hard\nDeadline Hit?"}:::stop
    Hard -- "No" --> Mid
    Hard -- "Tier 2 Stop" --> Partial{"root[0] Done &\nSafe Gain?"}:::warn
    Partial -- "Yes" --> ReturnPartial["Adopt Partial\nDepth d+1 Move"]:::adopt
    Partial -- "No" --> ReturnPrev
```

---

## 3. Strict Adversary-Turn Rule (0.0% CPU)

> [!IMPORTANT]
> Official tournament rules strictly prohibit running background search threads or speculative pondering while awaiting the opponent's move.

`TablutAgentClient` and `ParallelSearchEngine` guarantee compliance:
1. Once `chooseBestWorker` returns a move, `stopped = true` stops and joins all helper threads so the pool parks in `WAITING`.
2. After writing the JSON move to the referee socket, the main thread blocks inside `DataInputStream.readFully()`, holding CPU utilization at **0.0%** throughout the adversary's turn.

---

## 4. VM Constraints & CLI Execution (`runmyplayer.sh`)

Competition matches run inside an isolated Debian Linux VirtualBox appliance (**4 vCPUs**, **8 GB RAM**, **30 GB disk**, **no GPU**, **no internet access**). Console output prints only concise one-line summaries per turn so disk space never saturates.

### 4.1 Positional CLI & JVM Syntax
* **Official VM Wrapper:**
  ```bash
  /home/tablut/tablut/runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>
  ```
  1. `<ROLE>`: `WHITE` or `BLACK` (**strictly case-insensitive**, e.g. `white`, `White`, `wHitE`, `bLaCk`).
  2. `<TIMEOUT_SECONDS>`: Integer move deadline in seconds.
  3. `<SERVER_IP>`: IP address of the referee server (never hardcoded).
* **Direct Java Entry Point:** Uses `-Xmx4g -Xms512m -XX:+UseG1GC` so G1GC and the 134 MB Transposition Table fit comfortably well below the 8 GB VM limit:
  ```bash
  java -Xmx4g -Xms512m -XX:+UseG1GC -cp "$CLASSPATH" tablut.engine.TablutAgentClient <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>
  ```

### 4.2 Wrapper Script (`runmyplayer.sh`)
Saved strictly with POSIX `LF` line endings and executable permissions (`chmod +x`):

```bash
#!/bin/bash
# Official execution script for DajeGeppetto AI Agent (UNIBO Tablut Challenge 2026/2027)
# Usage: ./runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>

ROLE="$1"
TIMEOUT="$2"
SERVER_IP="$3"

if [ -z "$ROLE" ] || [ -z "$TIMEOUT" ] || [ -z "$SERVER_IP" ]; then
    echo "Usage: ./runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>"
    exit 1
fi

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
BIN_DIR="$SCRIPT_DIR/bin"
CLASSPATH="$BIN_DIR:$SCRIPT_DIR/TablutCompetition-master/Tablut/Executables/Server.jar:$SCRIPT_DIR/TablutCompetition-master/Tablut/lib/*"

if [ ! -f "$BIN_DIR/tablut/engine/TablutAgentClient.class" ]; then
    mkdir -p "$BIN_DIR"
    javac -encoding UTF-8 -cp "$CLASSPATH" -d "$BIN_DIR" "$SCRIPT_DIR"/src/tablut/engine/*.java
fi

exec java -Xmx4g -Xms512m -XX:+UseG1GC -cp "$CLASSPATH" tablut.engine.TablutAgentClient "$ROLE" "$TIMEOUT" "$SERVER_IP"
```

---

## 5. Verification, Match & Tournament Harnesses

For the complete catalog of project scripts, see [`SCRIPTS.md`](../../SCRIPTS.md). Key local and VM orchestration scripts:

* **Pre-Submission Certification (`scripts/verify_local.ps1` / `scripts/verify_vm.sh`):** Clean UTF-8 build, LF verification, starter-file immutability check, **8 core Java certification suites**, and an end-to-end `Server.jar` smoke match invoked with `wHitE`:
  ```powershell
  powershell -ExecutionPolicy Bypass -File scripts/verify_local.ps1
  ```
  ```bash
  ./scripts/verify_vm.sh
  ```
* **Single Official Referee Match (`scripts/match_official.ps1` & `scripts/test_match.ps1`):** Plays one official `Server.jar` match against `RANDOM`, `LUCA`, or self-play (`-EnableGui` optional):
  ```powershell
  .\scripts\match_official.ps1 -Role WHITE -Opponent RANDOM -Timeout 60
  ```
* **Inter-Version Regression (`scripts/tournament_versions.ps1` & `scripts/match_versions.ps1`):** Pits current local code (`LOCAL`) against historical Git commits inside isolated worktrees on `Server.jar`:
  ```powershell
  # Multi-version round-robin across commits + LOCAL:
  powershell -ExecutionPolicy Bypass -File scripts/tournament_versions.ps1 -Commits @("f19e060", "90fe1c0", "LOCAL") -GamesPerPair 2 -Timeout 15

  # Quick head-to-head check against HEAD~1:
  powershell -ExecutionPolicy Bypass -File scripts/match_versions.ps1 -Commit HEAD~1 -Games 2 -Timeout 15
  ```
* **Multi-Competitor & External Benchmarks (`scripts/tournament_vs_opponents.ps1` & `scripts/tournament_vs_luca.ps1`):** Evaluates DajeGeppetto on `Server.jar` against external UNIBO champions (`brainmates`, `thor`) and neural engines (`trained_v6.nnue` / `cnn_v4`).
