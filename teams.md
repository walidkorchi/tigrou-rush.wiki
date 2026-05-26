# Teams

- **2–4 players** per team, up to **4 teams** on 4-island schema (Red, Blue, Green, Yellow), up to **8 teams** on 8-island schema
- Each team has:
  - Spawn point on its island
  - Bed location (placed on game start)
  - 2–4 ender chests (scales with team size)
- **Starting equipment** (given on spawn and each respawn):
  - Leather helmet, leggings, boots — colored by team, Protection I
  - Wooden pickaxe — Efficiency I
- Assignment order when auto-assigning: islands 0, 2, 1, 3

### TeamSize

Fixed enum: `VS1` (1 player/team), `VS2` (2 players/team), `VS3` (3 players/team), `VS4` (4 players/team). Chosen by the host at room creation. Cannot be changed after the room is created.

### IslandType

`FOUR_ISLANDS` (4 slots, max 4 teams) or `EIGHT_ISLANDS` (8 slots, max 8 teams). Determines the cap on `maxTeams`.

### MaxTeams

Number of team objects created for the room. Chosen by the host (min 2, capped by `IslandType`). Exactly this many teams exist — unused island slots receive no schematic paste and no merchants.

---

## Host & Room Config
