# States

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

# Restrictions

| Action | Status |
|---|---|
| Crafting | Always blocked |
| Dropping armor | Always blocked |
| Sleeping in beds | Always blocked |
| Placing non-sandstone/end stone/TNT blocks | Blocked |
| Placing blocks within 3 blocks of a bed | Blocked |
| Placing blocks in the forbidden zone | Blocked (pre-overtime, 2-team games only) |
| Ender chest access | Allowed (persists through death) |
| Ender chest cleared | On game end |
| **Hub:** taking any damage | Blocked for all players (fire, fall, explosions, entities). Not applied when legacy single-world game is active. |
| **Hub:** block interactions | Blocked for non-OP players — containers (barrels, hoppers, chests), doors, trapdoors, and farmland trampling |
| **Hub:** inventory manipulation | Blocked for non-OP players — move, drop, swap-hand, shift-click all cancelled |

# World & Map

## GameRoom

A self-contained game instance: one void world, one `Game` object, one host. Identified by a short UUID (8 chars). Destroyed (world unloaded and deleted) after the game ends. Each `GameRoom` is identified in the world filesystem as `rush_game_{n}_{host}` with auto-save disabled.

## WaitingRoom

A schematic (`waiting_room.schem`) pasted at `(0, 0, 0)` of each GameRoom's void world during the CREATING phase. Serves as the pre-game lobby where players congregate and select teams. The WorldEdit copy origin is the player spawn point — players are teleported to `(0, 0, 0)` of the game world on join or when room creation completes.

## 4-Island Schema

- **4 islands** loaded from a map-type schematic (WorldEdit), each rotated and placed at ±40 blocks from center (0, 0)
  - Island 0: (0, −offset) rotation −90° — North
  - Island 1: (+offset, 0) rotation 180° — East
  - Island 2: (0, +offset) rotation 90° — South
  - Island 3: (−offset, 0) rotation 0° — West
- The only buildable zone is a **ring path** connecting all 4 islands; the center and outer corners are always blocked
- Supports 2–4 teams

## 8-Island Schema

- **8 islands** at all 8 compass points (N, NE, E, SE, S, SW, W, NW) at ±40 blocks from center
- The only buildable zones are **4 corner quarter-circles** (one per diagonal), connecting adjacent diagonal island pairs; the central square and edge bands are always blocked
- Supports 2–8 teams
- Status: not yet fully implemented (`EIGHT_ISLANDS` enum exists, creation is blocked with a message)

## Common

- Islands are pasted at `worldMaxHeight − 12`
- **Void world generator** — no terrain between islands
- **Multi-room support:** each `GameRoom` gets a dedicated void world

## MapType

An enum of 8 visual themes for the island schematic: `NORMAL`, `OLD_SCHOOL`, `NETHER`, `END`, `AQUAMARINE`, `SUMMER`, `CHERRY`, `WINTER`. Purely cosmetic — only the island schematic filename changes (`rush_island-{type}.schem`). World environment, gameplay rules, and placeable blocks are identical across all map types. Chosen by the host at room creation.

# Forbidden Zone

Only active when exactly **2 teams** are in the game. Absent with 3 or more teams.

Before overtime, block placement is blocked along the short-path corridor between the two neighboring team islands. The wedge precisely covers the ring segment (4-island) or corner pocket (8-island) that forms the direct path between the two teams' islands, without bleeding into adjacent zones.

**Formula:**
```
midline_angle  = atan2(midZ, midX)          // midpoint between the two teams' spawns
block_angle    = atan2(block.Z, block.X)
diff           = block_angle − midline_angle
half_angle     = π / (2 × islandCount)       // ±22.5° for 4-island, ±11.25° for 8-island
if |diff| < half_angle → placement BLOCKED
```

The blocked zone is **dynamic** — computed from whichever two teams are actually playing, not hardcoded to a fixed quadrant. Lifted when overtime begins at 30 minutes.