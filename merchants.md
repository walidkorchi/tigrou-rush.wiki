# Merchants

5 types of merchants on each island. All are invulnerable, silent, non-collidable villagers. An item frame 2 blocks in front shows their wares.

| Type | Profession | Sells | Currency |
|---|---|---|---|
| **Weaponsmith** | WEAPONSMITH | Iron Sword (Sharp I/II/III), Diamond Sword (Sharp II), TNT, Flint & Steel | Iron / Gold / Diamond |
| **Builder** | CARTOGRAPHER | Sandstone, End Stone, Iron Pickaxe (Efficiency I/II/III) | Copper / Iron / Gold |
| **Alchemist** | CLERIC | Golden Apple, Splash Healing Potion II | Iron (1) / Gold (1) |
| **Armorsmith** | ARMORER | Leather Chestplate (Protection I/II/III), Compass (nearest-enemy tracker) | Iron (2–5) / Gold (1–5) / Diamond (16) |
| **Speed** | LIBRARIAN (baby) | *(hub — opens full shop menu, no trades of its own)* | — |

### Merchant Interactions

- **Right-clicking a Speed merchant** opens the full 4-category shop hub (`ShopGUI.openMainMenu`) — Weapons, Armor, Potions, Blocks. The 4 categories are labelled by item type in the UI, though they conceptually map to the 4 real merchant types.
- **Right-clicking a regular merchant** opens that merchant's own trade list directly (`ShopGUI.openCategory`), skipping the hub.

### Positioning per island

- 2 Speed merchants at `speedOffset` (default 13) from island center — **1 block from ender chests** (`enderChestOffset = speedOffset − 1`)
- 4 regular merchants at `regularOffset` (default 12), spread ±1 block perpendicular

### Compass (Nearest-Enemy Tracker)

Purchased from the Armorsmith for **16 Diamonds**. When held, updates every **1 second (20 ticks)** to point toward the nearest non-teammate player in the same `GameRoom`, using Euclidean distance. Implemented via `CompassMeta` lodestone targeting.

> Distinct from the **Lobby Compass** (slot 0 on join → opens game list) and the **Spectator Compass** (slot 0 on bed destruction → returns player to lobby).

---

## Combat
