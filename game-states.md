# Game States

`CREATING → WAITING → RUNNING → STOPPED`

| State | Description |
|---|---|
| CREATING | World and schematics are being set up asynchronously; room is not joinable; host remains in main lobby until this phase completes |
| WAITING | Lobby phase; team selection open; players may join if the room is not full |
| RUNNING | Active game; combat enabled, resources spawning |
| STOPPED | Game ended; stats saved, world queued for cleanup |

**CREATING cancellation:** if the host disconnects before CREATING completes, the callback chain halts, the world is unloaded and deleted, and the `GameRoom` entry is never promoted to WAITING.

- Lobby countdown: **60 seconds**
- Auto-start check: every **5 seconds** (100 ticks)
- **Countdown start condition:** the countdown begins — and is cancelled and reset if the condition is no longer met — when **at least `minTeams` (2) teams each have `playersPerTeam` players all marked ready**. A team with fewer than `playersPerTeam` ready players does not count toward the threshold. A VS1 room requires 2 ready players (2 teams × 1), a VS2 room requires 4, a VS3 room requires 6, a VS4 room requires 8.
- **Overtime** triggered after `overtime-duration` minutes (default 30): all surviving beds are destroyed and all block placement restrictions lifted. The host option `overtimeStart` fires this trigger at tick 0 — the entire game is played in deathmatch mode with no respawns from the very start. The duration is also overridable per room by the host (5–120 min, step 5).

---

## Teams
