# Progression

Stats are persisted to PostgreSQL across sessions.

### Per-Game Statistics (`player_statistics` table)

- Kills, Deaths, Assists
- Score
- Beds Destroyed
- Wins / Losses
- Win Streak (reset to 0 on loss)
- K/D Ratio

### Leveling (`player_levels` table)

Replaced by the **36-rank prestige system** (see [Rank System v2](Rank-System-v2) below). Old columns `level` (int), `current_xp` (int) → `rank_index` (smallint, default -1), `total_xp` (bigint, default 0). Linear formula replaced by per-prestige geometric thresholds.

---

## HUD & UI
