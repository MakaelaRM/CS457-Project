# CS 457 Project- Knight 1v1 Duel

**Student Name:** Makaela Maryanski

**Date:** 2026-09-16

**Course:** CS 457 - Computer Networks

**Target Server Domain:** `server.maryanski.edu`

---


### 1.1 Game Overview
- **Chosen Game:** Knight Duel (1v1 Tactical Combat)
- **Player Capacity:** 2 Players (Simulated via 2 CML Client nodes)
- **Game Summary:** A turn-based tactical combat game using classic Pokémon-style battle mechanics for a head-to-head Knight fight. Two players command a Knight with base stats (HP, Stamina, Speed) and 4 core actions: Sword Attack (higerh energy/stamina cost but higher damage), Bow Attack (lower speed/stamina cost but lower damage), Block (reduces incoming damage with chance to stun), and Prepare (recovers HP and boosts Speed for future turns).

### 1.2 Core Game Rules & Win/Draw Conditions
- **Turn Mechanics:** Both players submit their move choice during a selection phase. The server collects both actions and resolves execution order based on current Knight Speed stats (faster Knight acts first). The server calculates damage, checks for Block, applies stat modifications or healing, and broadcasts the combat log and updated HP meters to both clients via `STATE_UPDATE`.
- **Victory Condition:** A player wins when the opposing Knight's Health Points (HP) drops to 0.
- **Draw/Tie Condition:** If both Knights drop to 0 HP on the same turn or if 30 battle rounds elapse without a knockout, the game ends in a draw.

---

## Running the Game

**Requirements:** Python 3.8+ (standard library only, no packages to install).

**Server** (default port 8080; `--grace` is how many seconds a dropped player's seat is held, default 60, 0 = immediate forfeit):

```
python3 server.py -p 8080 [--grace 60]
```

**Clients** (run two, one per player):

```
python3 client.py -i server.maryanski.edu -p 8080
```

Use `-i localhost` for local testing. Enter a Knight name, then choose an action each round (Sword, Bow, Block, Prepare). `q` quits and forfeits immediately.

**Reconnecting:** If a client is killed (Ctrl+C or a dropped link), the server keeps the match for 60 seconds. Run `client.py` again with the **same Knight name** and the match resumes from the saved state.

**Tests:**

```
python3 -m unittest discover -s tests -v
python3 tests/demo_reconnect.py      # real server + clients, writes the reconnect log
```

## Project Layout

| Path | Contents |
| --- | --- |
| `server.py`, `client.py` | Game server (selectors event loop) and client |
| `tests/` | Automated tests, reconnect demo, optional burst traffic generator |
| `docs/sprint_0_sow.md` | Statement of work |
| `docs/sprint_1_protocol.md`, `docs/sprint_1_fsm.md` | Protocol blueprint and server FSM |
| `docs/sprint_2_concurrency.md` | Concurrency design |
| `docs/sprint_4_topology.yaml` | CML topology export |
| `Sprint 3/`, `Sprint 4/`, `Sprint 5/` | Sprint deliverables, logs, captures, report |

## Game Balance

| Setting | Value |
| --- | --- |
| HP / stamina | 100 / 50 |
| Sword | 15 stamina, 25 damage, speed 1 |
| Bow | 5 stamina, 12 damage, speed 2 |
| Block | 5 stamina, speed 3, blocked hits do 25% damage, 35% stun chance |
| Prepare | +15 HP, +15 stamina, x1.5 speed next round |
| Round limit | 30 rounds (draw) |
