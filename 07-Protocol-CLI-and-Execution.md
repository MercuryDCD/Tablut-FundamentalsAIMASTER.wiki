# Protocol, CLI & Deployment Specifications

The engine is engineered to run in strictly controlled tournament execution environments (isolated Debian Linux VMs, 4 vCPUs, 8 GB RAM, no GPU, and zero internet access).

Every match is mediated by the official referee server over a TCP socket protocol.

```mermaid
sequenceDiagram
    autonumber
    participant Server as Referee Server (Port 5800/5801)
    participant Client as TablutAgentClient
    participant Search as SearchEngine (Lazy SMP)

    Note over Client,Server: Phase 1: Handshake
    Client->>Server: Connect TCP Socket
    Client->>Server: 4-byte Big-Endian Length + "EngineName"
    Server->>Client: Initial State JSON (9x9 board matrix)

    Note over Client,Server: Phase 2: Game Loop (My Turn)
    Client->>Search: launchSearch(state, timeoutBudget)
    Search->>Search: Multi-threaded Iterative Deepening
    Search-->>Client: Best Move (e.g., from: "e4", to: "e3")
    Client->>Server: 4-byte Big-Endian Length + JSON Action
    Server->>Client: Updated State Confirmation

    Note over Client,Server: Phase 3: Opponent's Turn (CRITICAL INVARIANT)
    Note over Client: Block completely on socket read (in.read())
    Note over Client: 0% CPU consumption across all threads
    Server->>Client: Broadcast Opponent Move & New State JSON
```

---

## Wire Protocol & Framing

The referee server communicates over TCP ports:
- **White Player:** Port `5800`
- **Black Player:** Port `5801`

### 4-Byte Big-Endian Framing
Every transmission starts with a 4-byte signed big-endian integer representing the length of the UTF-8 payload in bytes, immediately followed by the raw JSON string:

```
[Length (4 bytes, Big-Endian)] [Payload (UTF-8 Encoded JSON)]
```

In Java, reading and writing payloads uses standard stream helpers:
```java
// Sending action
byte[] payload = jsonString.getBytes(StandardCharsets.UTF_8);
outputStream.writeInt(payload.length);
outputStream.write(payload);
outputStream.flush();

// Receiving state
int length = inputStream.readInt();
byte[] buffer = new byte[length];
inputStream.readFully(buffer);
String stateJson = new String(buffer, StandardCharsets.UTF_8);
```

### Action JSON Format
Actions transmitted to the server specify source square, destination square, and the player role:
```json
{
  "from": "e4",
  "to": "e3",
  "turn": "WHITE"
}
```

---

## Opponent-Turn Invariant (Zero CPU Rule)

Official tournament regulations forbid background processing or "speculative pondering" while waiting for the opponent's move. Doing so risks immediate disqualification.

The client strictly enforces this constraint:
1. When our turn ends and the action is sent to the server, worker threads terminate and join the coordinator.
2. The main client thread enters a blocking socket read (`inputStream.readInt()`).
3. During this state, the OS deschedules the process. CPU utilization drops to **exactly 0.0%**.
4. Execution resumes only when the operating system receives network packets from the referee server.

---

## CLI Specifications & Launcher Script

The entry point conforms to the tournament CLI invocation standard:

```bash
runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>
```

### Arguments
1. `<ROLE>`: Case-insensitive role identifier (`WHITE` or `BLACK`, e.g., `white`, `White`, `WHITE`).
2. `<TIMEOUT_SECONDS>`: Integer specifying the maximum allowed decision time in seconds (e.g., `60`, `30`, or `15`).
3. `<SERVER_IP>`: IP address of the referee server.

### Shell Script Implementation (`runmyplayer.sh`)
The script must be formatted with **POSIX LF line endings** (Windows CRLF breaks Unix shells) and require no external environment downloads:

```bash
#!/bin/bash
ROLE=$1
TIMEOUT=$2
SERVER_IP=$3

# Launch Java client with optimized JVM flags
exec java -server \
    -XX:+UseG1GC \
    -Xms1G -Xmx4G \
    -cp "bin:lib/*:TablutCompetition-master/Tablut/build/classes" \
    tablut.engine.TablutAgentClient "$ROLE" "$TIMEOUT" "$SERVER_IP"
```

### Dynamic Time Budget Allocation
The engine dynamically parses the `<TIMEOUT_SECONDS>` parameter and assigns safe execution budgets:
$$T_{\text{max\_turn}} = \text{timeout} \times 0.90$$
For a 60-second limit, search terminates at 54 seconds. For a 15-second limit, it terminates at 13.5 seconds. This guarantees that network transmission delays and OS context switches will never exceed the server-enforced deadline.
