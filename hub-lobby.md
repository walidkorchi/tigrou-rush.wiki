# Hub Lobby

The hub is the main persistent world (configured as `lobbyWorld` in `config.yml`). It is distinct from GameRoom worlds (named `rush_game_{n}_{host}`).

### Spawn

Exact spawn location (world, X, Y, Z, yaw, pitch) stored under `lobby-spawn` in `config.yml`. Set in-game with `/setlobbyspawn`. Players are teleported there on join and whenever they are ejected from a GameRoom (game end, admin force-delete, etc.). Falls back to `world[0].getSpawnLocation()` if the key is absent.

### Hub Inventory

Players in the hub always hold:

| Slot | Item | Function |
|---|---|---|
| 0 | Compass | Right-click → opens Room Listing GUI |
| 7 | Beacon | Right-click → opens Host Config GUI |
| 8 | Repeater | Right-click → opens Player Settings GUI |

Hub inventory is restored automatically whenever a player is teleported out of a GameRoom world (via `restoreHubInventory` in `GameManager`). OP players keep full inventory control in the hub.

### Hub Rules

- All damage cancelled (fire, fall, explosions, entity attacks) — exempt when legacy single-world game is active
- Block interactions blocked for non-OP: interactable blocks (`Material.isInteractable()`) and physical farmland trampling
- Inventory locked for non-OP: click, drop, swap-hand, and shift-click all cancelled
- Hunger loss cancelled for all hub players
- Block breaking rules still apply (only SANDSTONE / END_STONE breakable, mirrors game-world restriction)

---

## Admin Commands
