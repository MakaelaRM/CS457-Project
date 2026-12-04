# Sprint 5 Report: Link Degradation, Stateful Reconnection and Final Submission

**Student:** Makaela Maryanski  **Course:** CS 457  **Date:** December 2026

---

# Part A: Link Degradation and Reconnection

## A.1 CML link condition

The impaired link is the **R1 to Server link (R1 Gi0/3, Server eth0)**. Settings applied in the CML link-conditioning panel:

| Setting | Value |
| --- | --- |
| Latency | 150 ms |
| Jitter | 20 ms |
| Packet loss | 8 % |

![Figure 1: CML link condition on the MM-R1 to MM-Server link](screenshots/link-condition.png)

*Figure 1: CML Link Condition panel on the R1 to Server link (latency 150 ms, jitter 20 ms, loss 8 %).* A `ping -4` from Client1 to `server.maryanski.edu` after applying it averaged about 279 ms round trip (min 270 ms, max 286 ms), matching 150 ms each way plus jitter.

## A.2 Wireshark degradation analysis

Capture file: `sprint_5_degraded_network.pcap`, captured in CML on the impaired R1 to Server link while two clients played a match (135 packets). Client1 is 192.168.10.2, Client2 is 192.168.11.2, and the server is 192.168.20.100 on port 8080.

![Figure 2: TCP retransmissions](screenshots/wireshark-retransmissions.png)

*Figure 2: Filter `tcp.analysis.retransmission`. Five of 135 packets are retransmissions.*

![Figure 3: Duplicate ACKs](screenshots/wireshark-dup-acks.png)

*Figure 3: Filter `tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`. Two duplicate ACKs.*

![Figure 4: RTT of a game message and its ACK](screenshots/wireshark-rtt.png)

*Figure 4: Filter `tcp.port == 8080`. Frame 79 (client message) and its ACK in frame 80, with the RTT from Wireshark's SEQ/ACK analysis.*

**Findings:**

- **Retransmissions:** The sender did not get an ACK for a segment because it (or its ACK) was dropped by the 8 % loss, so TCP resent it after the retransmission timeout (RTO). Count seen: **5** packets (3.7 % of 135): one SYN from Client2 (frame 17), two data segments from the server (frames 109 and 122) and two from Client1 (frames 32 and 126). Each one appears in Wireshark as a red "TCP Retransmission" row with the same sequence number as an earlier segment.
- **Duplicate ACKs / out-of-order:** When a segment is lost but later data still arrives, the receiver keeps ACKing the last in-order byte. Count seen: **2** duplicate ACKs (frames 34 and 127), and no separate out-of-order packets. A fast retransmit needs three duplicate ACKs, and a turn-based game rarely has enough segments in flight, so most losses were recovered by the timeout instead.
- **Timeouts and RTT:** The handshake iRTT was **300.387 ms**, which matches 2 x 150 ms. The RTT to ACK frame 79 was **198.227 ms**, and other message and ACK pairs ranged from about 138 ms to 205 ms. A lost segment with no later traffic behind it (the usual case in a turn-based game) can only be recovered by the RTO, which adds a delay to that turn.
- **Effect on the game:** The game stayed correct because TCP hides loss and reordering: the server's newline-delimited JSON framing and per-connection buffers reassemble messages from whatever sized chunks arrive, so partial lines are never parsed early. Turns felt slower, but no state was lost and the 120 s selection deadline was never close. I also set `TCP_NODELAY` on both ends so a small MOVE is sent immediately rather than waiting for the previous ACK (Nagle's algorithm), which matters on a link with long RTT.

## A.3 Stateful reconnection

**Behavior implemented:**

| Event | Server action |
| --- | --- |
| Client killed abruptly (Ctrl+C, closed terminal, cable pulled): `ConnectionResetError`, `BrokenPipeError` or EOF | Server does **not** crash and does **not** delete the room. Player marked `TEMPORARILY_DISCONNECTED`, board, stats, stored moves and round held for a 60 s grace period. Opponent gets `STATE_UPDATE` phase `PLAYER_DISCONNECTED`. |
| Same alias sends `CONNECT` within 60 s | New socket attached to the held seat; `STATE_RESUME` sent to both players; play continues from the same round. |
| 60 s pass with no return | Opponent wins by `FORFEIT`; server returns to `WAITING_FOR_PLAYERS`. |
| Player presses `q` (intentional) | `DISCONNECT` QUIT: immediate forfeit, no grace period. |
| Different alias tries to join a held seat | `ROOM_FULL`. A connected player's alias cannot be hijacked. |

**Console logs** from the CML run (clients run with `python3 client.py -i server.maryanski.edu -p 8080` over the impaired link):

![Figure 5a: Server console during the disconnect and reconnect](screenshots/server-disconnect.png)

*Figure 5a: Server console. The abrupt drop is logged, the player is held as TEMPORARILY_DISCONNECTED, and STATE_RESUME is sent when the same alias returns.*

![Figure 5b: Client 1 console after Ctrl+C and rejoin](screenshots/client-1-disconnect.png)

*Figure 5b: Client 1 is killed with Ctrl+C, started again with the same name, and receives STATE_RESUME.*

![Figure 5c: Client 2 console while its opponent is away](screenshots/client-2-disconnect.png)

*Figure 5c: Client 2 is told its opponent disconnected, waits during the grace period, and sees the match continue with the same state.*

**Automated verification:** `python3 -m unittest discover -s tests -v` runs 32 tests (11 in `tests/test_sprint5.py` cover reconnect, grace expiry, hijack attempts and QUIT).

---

# Part B: Design Rationale and Retrospective

## B.1 Threads vs selectors

I used a **single-threaded `selectors` event loop** (non-blocking sockets, `DefaultSelector`).

| | Threads (one per client) | Selectors (chosen) |
| --- | --- | --- |
| Shared state | Needs locks around match state; races and deadlocks are possible | One thread, so each handler runs to completion; no locks needed |
| Scalability | One stack per client; fine for 2 players but costly at scale | One thread serves any number of sockets |
| Code complexity | Simple blocking code per client | Must manage per-connection buffers and partial reads/writes by hand |
| Timers | `Timer` threads or timeouts per socket | One `select()` timeout covers selection deadline, write stalls and grace expiry |
| Debugging | Nondeterministic interleavings | Deterministic order of events |
| Weakness | Lock mistakes corrupt the match | One slow handler blocks everyone (so handlers never block) |

For a turn-based two-player game where correctness of shared match state matters more than raw throughput, the event loop removed a whole class of bugs. It also made the grace period easy: a held seat is just more state plus one more deadline in the `select()` timeout. The client uses a small thread plus a `queue.Queue` only so keyboard input does not block incoming server messages.

## B.2 Python libraries used

| Library | Where | Why |
| --- | --- | --- |
| `socket` | server, client | TCP connections; required by the assignment |
| `selectors` | server | Event-driven I/O multiplexing without threads |
| `json` | both | Encode/decode the newline-delimited protocol messages |
| `argparse` | both | `-p`, `-i`, `--grace` command-line options and usage errors |
| `threading`, `queue` | client | Read keyboard input while receiving server messages |
| `struct` | client | Pack `SO_LINGER` option so Ctrl+C sends a TCP reset (abrupt-drop demo) |
| `time` | both | Timestamps, deadlines, grace timers |
| `enum` | server | Named FSM states and message types |
| `random` | server | 35 % stun chance on a successful block |
| `sys`, `signal`, `subprocess` | client, tests | Exit codes, Ctrl+C handling, launching processes in tests |
| `unittest` | tests | 32 automated protocol/FSM tests |

Only the standard library is used, so nothing needs installing on the Alpine CML nodes.

## B.3 Retrospective

**What went right**

- Writing the protocol and FSM (Sprints 1 and 2) before any code meant the implementation followed a spec, and the Sprint 5 reconnect feature was a small, well-contained change to those documents rather than a rewrite.
- The selector loop and one teardown function for every departure prevented double forfeits and crashes.
- Automated tests (32) caught regressions immediately, including when abrupt-drop behavior changed from forfeit to grace period.
- Building the CML network step by step in Sprint 4 made the Sprint 5 impairment test a one-setting change.

**What could be improved**

- The first design treated any dropped connection as a forfeit; real networks reset connections often, so the grace period should have been in the original protocol.
- Reconnection is identified by alias only. A real game should issue a session token in `GAME_START` so the alias cannot be guessed.
- The server holds one match; a lobby with several rooms and a thread or process pool for CPU-heavy work would scale better.
- Balance: Prepare-only versus Sword can stall into a draw by round limit; the numbers could be tuned.

---

# Final package checklist

| File | Location |
| --- | --- |
| client.py, server.py | repo root |
| README.md | repo root |
| sprint_0_sow.md, sprint_1_protocol.md, sprint_1_fsm.md, sprint_2_concurrency.md, sprint_4_topology.yaml | `docs/` |
| sprint_5_report.md | `Sprint 5/` |
| sprint_5_degraded_network.pcap | `Sprint 5/` |
| sprint_5_video_walkthrough.mp4 | |