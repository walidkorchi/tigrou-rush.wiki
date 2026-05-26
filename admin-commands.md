# Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/setlobbyspawn` | OP | Saves the executor's exact position (world, X, Y, Z, yaw, pitch) to `config.yml` under `lobby-spawn`. Must be run in-game. Overwrites any existing value. |
| `/leaderboard <kills\|wins\|level\|winstreak>` | OP | Places an in-world hologram leaderboard at the executor's location showing the top 10 players. Updated automatically after each game via `updateAllHolograms()`. |
| `/leaderboard remove` | OP | Removes the nearest leaderboard hologram within 5 blocks. |
| `/forcestart` | OP | Forces the legacy game to start immediately with a 5-second countdown broadcast. |
| `/forcestop` | OP | Forces the legacy game to stop. |

---

## Balance Numbers
