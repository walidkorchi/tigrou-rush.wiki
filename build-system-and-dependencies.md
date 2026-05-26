# Build System & Dependencies

**Build tool:** Gradle (build.gradle.kts), Java 21  
**Output:** `TigrouRush.jar` → copied to `../server/plugins/` on build

### Runtime Dependencies

| Library | Version | Purpose |
|---|---|---|
| Paper API | 26.1.2 | Minecraft server API (compileOnly) |
| FastAsyncWorldEdit Bukkit | 2.13.0 | Schematic loading & pasting (compileOnly) |
| PostgreSQL JDBC | 42.7.1 | Database driver |
| Hibernate ORM | 6.4.1 | ORM for stats & levels |
| FastBoard | 2.1.5 | Scoreboard rendering |
| HologramLib | 1.8.3.2 | Hologram display (leaderboards) |
| Gson | 2.13.2 | Replay JSON serialization |
| Lombok | 1.18.36 | Annotation processing |

### Required Server Plugins (load before TigrouRush)

- FastAsyncWorldEdit
- PacketEvents
- HologramLib
- CraftEngine (0.0.67)

---

## Session History

### 2026-05-25 — Rank system v2 migration

**Goal:** Replace the linear 1–150 level system with a 36-rank prestige system (Bronze/Silver/Gold, 3 gems × 3 levels per prestige). Uses CraftEngine `BitmapImage` spritesheet for rank rendering. Per-prestige nerf coefficients keep Gold accessible.

**Key design changes:**
- `player_levels` table: `level` → `rank_index` (smallint, -1), `current_xp` dropped, `total_xp` → bigint
- XP awards are per-action with game-mode coefficients (1.0–1.45), not derived from stats
- Scoreboard shows `{rankMiniMessageTag} §8[{progress}/{threshold}§8]` with progress bar
- Chat prefix uses MiniMessage image tag for ranked players, `§8Non classé` for unranked
- Prestige crossover (Bronze→Silver, Silver→Gold) fires distinct celebration

**Document changes:**
| File | What |
|---|---|
| `CLAUDE.md` | Updated Progression > Leveling, added Rank System v2 section, updated Balance Numbers, Scoreboard, Chat Format |

**Planned code changes:**
| File | What |
|---|---|
| `PlayerLevel.java` | Rewritten entity — `rankIndex`/`totalXP` fields, threshold math, spritesheet loading |
| `PlayerLevelManager.java` | Removed legacy multipliers, `addXP()`/`resetXP()`/`getTop10ByXP()` |
| `GameRoomConfig.java` | Added `getCoefficient()` |
| `GameRoom.java` | Inject coefficient: `game.setCoefficient(config.getCoefficient())` |
| `Game.java` | XP awards with coefficient, bed-destroyed stat tracking |
| `ScoreboardManager.java` | Rank display with MiniMessage tag + progress bar |
| `PlayerActivity.java` | Chat prefix with rank tag |
| `LeaderboardCommand.java` | `LEVEL` queries `totalXP` desc, rank MiniMessage tag |
| `LevelDebugCommand.java` | `addxp`, `resetxp`, `setrank`, `info` only |
| `config.yml` | Removed `maxLevel`/`xpMultipliers`, added `rank.*` section |
| `Main.java` | `PlayerLevel.loadRankImages()` on enable |

### 2025-05-20 — Speed merchant GUI (CraftEngine PagedGui)

**Goal:** Replace vanilla inventory-based ShopGUI with CraftEngine's `PagedGui`/`GuiLayout` system, driven by configurable title from CraftEngine's `config.yml` at `gui.browser.speed_merchant.title`.

**Changes:**

| File | What |
|---|---|
| `build.gradle.kts` | Added Momirealms Maven repo + `craft-engine-core:0.0.67`, `craft-engine-bukkit:0.0.67`, `craft-engine-adventure:0.0.67` (compileOnly) |
| `paper-plugin.yml` | Added `CraftEngine` server dependency (`required: false`, `join-classpath: true`) |
| `ShopGUI.java` | Full rewrite: 6-row `PagedGui` (5 content + nav), lazy-loads title from CraftEngine config with `PlayerOptionalContext.tagResolvers()` for `<image:...>` tag resolution, SHIFT/DOUBLE_CLICK blocked, trade handling with currency check |

**Key design decisions:**
- Reads `CraftEngine/config.yml` directly via `YamlConfiguration.loadConfiguration()` rather than depending on CraftEngine's internal `Config` class
- Title at `gui.browser.speed_merchant.title` on server: `"<white><shift:-11><image:tland:speed_merchant_browser>"`
- Fallback title: `"<dark_gray>Boutique"` if config key is missing
- Category sub-titles remain hardcoded (`<dark_gray>Armes`, etc.)
- Lazy `Constants` inner class loads once on first `openMainMenu()` call
