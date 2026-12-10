# 08 — VM Deployment & Verification Guide

This runbook documents the complete procedure to import, configure, compile, certify, clean, and export **DajeGeppetto** inside the official UNIBO Debian Virtual Machine (VM) before submission.

Following every verification step prevents automatic tournament disqualification from timeout forfeits, background opponent-turn CPU usage, offline failures, `CRLF` script crashes, or disk saturation.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart LR
    classDef step fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef check fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef clean fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef ship fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px

    S1["1. Deploy to\n/home/tablut"]:::step --> S2["2. UTF-8 Build\n& LF Sanitize"]:::step
    S2 --> S3["3. verify_vm\nCore + Smoke"]:::check
    S3 --> S4["4. 10-Rule\nAudit (8/12)"]:::check
    S4 --> S5["5. clean_vm.sh\n& Power Off"]:::clean
    S5 --> S6["6. Export .ova\n& SHA-256"]:::ship
```

---

## 1. Official VM Environment & Engine Safeguards

| Specification | Official Competition Constraint | Engine Safeguard & Safety Margin |
| :--- | :--- | :--- |
| **Operating System** | Debian Linux 64-bit | Pure Java 9+ (`VarHandle`, tested on Java 17/21), POSIX `LF` execution wrapper |
| **Compute / vCPUs** | **4 vCPUs** | 4-thread Lazy SMP coordinator (`ParallelSearchEngine`) |
| **Memory** | **8 GB RAM** | Zero-allocation search loops; `134 MB` TT; `-Xmx4g -Xms512m -XX:+UseG1GC` |
| **Disk Space** | **30 GB max** | Concise single-line turn stdout; zero log files written during matches |
| **GPU Access** | **None (Pure CPU)** | 100% CPU integer and bitwise array operations |
| **Network Access** | **Isolated (Zero Internet)** | Self-contained bytecode and in-memory $D_4$ Opening Book |
| **Move Timeout** | Configured by server (`15s–60s`) | `timeSafetyRatio = 0.96`, `82%` dynamic soft cutoff, verified partial-depth adoption |
| **Opponent Turn** | **0.0% CPU allowed** | Helper pool joined & parked; main thread blocks inside `DataInputStream.readFully()` |
| **Submission** | Virtuale + institutional OneDrive `.ova` | Packaged via `clean_vm.sh` + `scripts/generate_submission_manifest.ps1` |

---

## 2. Installing & Deploying into the Virtual Machine

### Step 2.1: Import the Official VM Appliance
1. Download the course VM appliance referenced in `docs/references/PresentazioneTablutChallenge2627.pdf` (original SHA-256: `f6b3910448f87c09ff2063b663d789f7ab9cdeb0700ceb524cc6acd4e828a737`).
2. In **Oracle VM VirtualBox**, choose **File $\to$ Import Appliance...** and select the `.ova` image.
3. Verify VirtualBox settings before booting: **4 Processors**, **8192 MB RAM**, **3D Acceleration disabled**, **Network Adapter 1** (NAT with SSH forwarding or Bridged).
4. Start the VM.

### Step 2.2: Preserve Default Credentials & SSH Configuration
> [!CAUTION]
> **DO NOT MODIFY CREDENTIALS OR SSH CONFIG:**
> The automated tournament runner connects using fixed credentials:
> * **Username:** `tablut`
> * **Password:** `tablut`
> Changing usernames, passwords, sudoers permissions, or SSH settings causes connection failure and immediate forfeit.

### Step 2.3: Copy the Repository to `/home/tablut/tablut`
The tournament harness always launches `/home/tablut/tablut/runmyplayer.sh`.

1. Log in as user `tablut` and create the directory:
   ```bash
   mkdir -p /home/tablut/tablut
   ```
2. Copy files either over `scp` from the host or via `git clone` inside the VM prior to unplugging networking:
   ```powershell
   # Option A: Host SCP (with port forwarding 2222 -> 22):
   scp -P 2222 -r * tablut@127.0.0.1:/home/tablut/tablut/
   ```
   ```bash
   # Option B: Git clone inside VM:
   cd /home/tablut
   rm -rf tablut
   git clone https://github.com/MercuryDCD/Tablut-FundamentalsAIMASTER.git tablut
   cd /home/tablut/tablut
   ```
3. Fix file ownership:
   ```bash
   sudo chown -R tablut:tablut /home/tablut/tablut
   ```

---

## 3. Compiling the Java Bytecode

1. Verify Java 9+ (Java 17 or 21 recommended; required by `VarHandle` in `TranspositionTable.java`):
   ```bash
   java -version
   javac -version
   ```
2. Compile all source files explicitly in UTF-8 linking `Server.jar` and course libraries read-only:
   ```bash
   cd /home/tablut/tablut
   mkdir -p bin
   javac -encoding UTF-8 -cp "TablutCompetition-master/Tablut/Executables/Server.jar:TablutCompetition-master/Tablut/lib/*" -d bin src/tablut/engine/*.java
   ```
3. Confirm `TablutAgentClient.class` built cleanly:
   ```bash
   ls -la bin/tablut/engine/TablutAgentClient.class
   ```

---

## 4. Verifying `runmyplayer.sh`

Scripts touched on Windows often pick up `CRLF` (`\r\n`) endings, causing Linux `bash` to fail with `\r: command not found`.

1. Check and enforce Unix `LF` line endings and executable bit:
   ```bash
   cd /home/tablut/tablut
   file runmyplayer.sh
   sed -i -e 's/\r$//' runmyplayer.sh
   chmod +x runmyplayer.sh
   ```
2. Verify that `runmyplayer.sh` matches the exact tournament script (positional args `<ROLE>`, `<TIMEOUT_SECONDS>`, `<SERVER_IP>`, UTF-8 fallback compilation, `-Xmx4g -Xms512m -XX:+UseG1GC`):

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

## 5. Pre-Submission Verification (Automated Script + All 10 Invariants)

> [!TIP]
> **One-Command Automated Certification:**
> Run `./scripts/verify_vm.sh` inside the VM (or `scripts/verify_local.ps1` on Windows). It runs a clean UTF-8 build, converts `.sh` scripts to `LF`, verifies starter-file immutability, passes all **8 core certification suites** (`RuleVerificationTest`, `PerftTest`, `TranspositionTableTest`, `SearchEngineTest`, `ParallelSearchEngineTest`, `OpeningBookTest`, `Phase15FinalOptimizationsTest`, `Phase16RecalibrationTest`), and plays a live `Server.jar` smoke match from `/tmp` with mixed-case `wHitE`:
> ```bash
> cd /home/tablut/tablut && ./scripts/verify_vm.sh
> ```
> ```powershell
> powershell -ExecutionPolicy Bypass -File scripts/verify_local.ps1
> ```

After the automated script passes, manually verify every one of the 10 competition invariants inside the VM:

### Invariant 1: Offline Autonomy (Zero Internet)
1. In VirtualBox **Settings $\to$ Network**, uncheck **Cable Connected** (or switch to Not Attached).
2. Confirm no external routes exist:
   ```bash
   ping -c 1 8.8.8.8
   # Expected: Network is unreachable
   ```
3. Compile from scratch completely offline to verify zero external dependency resolution:
   ```bash
   cd /home/tablut/tablut
   javac -encoding UTF-8 -cp "TablutCompetition-master/Tablut/Executables/Server.jar:TablutCompetition-master/Tablut/lib/*" -d bin src/tablut/engine/*.java
   ```

### Invariant 2: End-to-End Match vs. `RandomPlayer.jar`
Test TCP socket handshake and gameplay across three terminals:
```bash
# Terminal 1 (Referee Server):
cd /home/tablut/tablut/TablutCompetition-master/Tablut
java -jar Executables/Server.jar -g

# Terminal 2 (DajeGeppetto as White):
cd /home/tablut/tablut
./runmyplayer.sh WHITE 60 127.0.0.1

# Terminal 3 (Baseline Random Black):
cd /home/tablut/tablut/TablutCompetition-master/Tablut
java -jar Executables/RandomPlayer.jar BLACK 60 127.0.0.1
```
* **Expected Result:** Immediate connection on port `5800`/`5801`, handshake `"DajeGeppetto"` with 4-byte framing, and a clean White victory with zero illegal moves.

### Invariant 3: Adversary-Turn CPU Check (0.0% CPU)
While awaiting the opponent's move, inspect live process usage:
```bash
top -u tablut
```
* **Expected Result:** CPU usage for `TablutAgentClient` stays strictly at **0.0%** during opponent turns (`ParallelSearchEngine` helpers parked; main thread blocked on `readFully()`).

### Invariant 4: Dynamic Timeout Compliance
Launch with tighter move budgets and confirm cuts fire cleanly before the deadline:
```bash
./runmyplayer.sh WHITE 15 127.0.0.1
./runmyplayer.sh WHITE 10 127.0.0.1
```
* **Expected Result:** Soft cutoffs trigger at `82%` with dynamic $b_{\text{eff}}$; hard polling triggers at `96%` (`timeSafetyRatio = 0.96`); zero timeouts occur.

### Invariant 5: Case-Insensitive Role Parsing
Verify mixed-case arguments parse identically without exceptions:
```bash
./runmyplayer.sh wHitE 30 127.0.0.1
./runmyplayer.sh bLaCk 30 127.0.0.1
```

### Invariant 6: Disk Space Conservation
Monitor disk space before and after a full match:
```bash
df -h /home
# Play full 50-ply match, then check again:
df -h /home
```
* **Expected Result:** Available storage changes by at most a few kilobytes; zero log files pollute disk.

### Invariant 7: Memory & GC Allocation Audit
Verify JVM heap flags during a live run:
```bash
jcmd $(pgrep -f TablutAgentClient) VM.flags
```
* **Expected Result:** Heap remains far below the 8 GB VM limit (`-Xmx4g`, `134 MB TT`) with zero GC pauses inside search.

### Invariant 8: Opening Book Throne Invariant
Confirm all canonical lines keep the King on `e5`:
```bash
java -cp "bin:TablutCompetition-master/Tablut/Executables/Server.jar:TablutCompetition-master/Tablut/lib/*" tablut.engine.OpeningBookTest
```
* **Expected Result:** All **29 canonical systems** (**41 `addLine` sequences**, **117 canonical states**, **936 $D_4$ positions**) pass.

### Invariant 9: Full 12-Suite Regression Pass
Execute all 12 pipeline test suites (beyond the 8 core suites run by `verify_vm.sh`; 17 test classes exist in total):
```bash
cd /home/tablut/tablut
CP="bin:TablutCompetition-master/Tablut/Executables/Server.jar:TablutCompetition-master/Tablut/lib/*"
for tc in RuleVerificationTest PerftTest TranspositionTableTest SearchEngineTest ParallelSearchEngineTest OpeningBookTest HeuristicEvaluationTest Phase12OptimizationsTest Phase13RefinementsTest Phase14TacticalHardeningTest Phase15FinalOptimizationsTest Phase16RecalibrationTest; do
    java -cp "$CP" "tablut.engine.$tc"
done
```
* **Expected Result:** All 12 suites print `PASSED` with zero failures.

### Invariant 10: Immutability of Starter Files
```bash
git status TablutCompetition-master/
```
* **Expected Result:** Zero modified or untracked files inside `TablutCompetition-master/`.

---

## 6. Cleaning, Exporting & Generating `submission_manifest.txt`

### Step 6.1: Sanitize VM Filesystem Before Shutdown
Inside `/home/tablut/tablut`, run `scripts/clean_vm.sh` (rebuilds `bin/` cleanly, enforces Unix `LF`, removes `logs/*`, `scratch/*`, `bin_prev`, `temp_prev*`, `garbage`, `feature_matrix.csv`, `*.ova`, and `__pycache__`), purge `apt` caches, clear bash history, and power off:

```bash
cd /home/tablut/tablut
./scripts/clean_vm.sh
sudo apt-get clean 2>/dev/null || true
cat /dev/null > ~/.bash_history && history -c
sudo shutdown -h now
```

### Step 6.2: Export `.ova` & Generate Verified Manifest
1. With the VM **Powered Off** in VirtualBox, click **File $\to$ Export Appliance...**, select **Open Virtualization Format 1.0 (`.ova`)**, and export as `DajeGeppetto_Tablut_Submission.ova`.
2. On the host machine, generate the SHA-256 checksum and file size manifest (`submission_manifest.txt`) using `scripts/generate_submission_manifest.ps1`:

```powershell
.\scripts\generate_submission_manifest.ps1 -OvaPath DajeGeppetto_Tablut_Submission.ova
```

3. Upload `DajeGeppetto_Tablut_Submission.ova` to institutional UNIBO OneDrive ([`https://liveunibo-my.sharepoint.com/`](https://liveunibo-my.sharepoint.com/)), enable link viewing for UNIBO / link holders, paste the link into `submission_manifest.txt`, and upload on Virtuale:

```text
================================================================================
TABLUT CHALLENGE 2026/2027 — SUBMISSION MANIFEST
================================================================================

Team / Player Name : DajeGeppetto
Repository URL     : https://github.com/MercuryDCD/Tablut-FundamentalsAIMASTER
Default Branch     : main
Submission Target  : Virtual Machine Appliance (OVA)

1. INSTITUTIONAL ONEDRIVE DOWNLOAD LINK
--------------------------------------------------------------------------------
https://liveunibo-my.sharepoint.com/...

2. APPLIANCE INTEGRITY (SHA-256 CHECKSUM)
--------------------------------------------------------------------------------
File Name   : DajeGeppetto_Tablut_Submission.ova
SHA-256     : [Generated by scripts/generate_submission_manifest.ps1]

3. COMMAND-LINE EXECUTION IN VM
--------------------------------------------------------------------------------
/home/tablut/tablut/runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>
================================================================================
```
