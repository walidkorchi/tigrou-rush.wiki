# Replays

When a GameRoom game ends, it is automatically **archived** as a replay file. Replays allow any player to rewatch a completed game from a dedicated replay world.

### Recording (`ReplayRecorder`)

- Created at `Game.start()` for GameRoom mode only; destroyed at `Game.endGame()`
- Registers itself as a Bukkit `Listener` and cancels/unregisters at `stop()`
- **Movement sampling:** all team players sampled every **2 ticks** (100 ms); positions stored as `MoveAction`
- **Block changes:** `BlockPlaceEvent` / `BlockBreakEvent` at `MONITOR` priority (ignoreCancelled=true), filtered by world name; stored as `BlockChangeAction` with both `newMaterial` and `oldMaterial`
- **Direct hooks from `Game`:** `recordDeath`, `recordRespawn` (called from `addProtection`), `recordBedDestroy`, `recordPhaseChange` ("OVERTIME")
- Global events (phase changes, bed destructions) are stored under a sentinel UUID `(0L, 0L)` in the action map

### Storage (`ReplayStorage`)

- Saves to `plugins/TigrouRush/replays/{sessionId}.json` (one file per GameRoom session)
- **Cap:** 20 files maximum; oldest by last-modified time is deleted before a new save
- `save()` is called asynchronously at game end; the 100-tick `removeGameRoom` delay gives sufficient time
- `listReplays()` reads only `ReplayHeader` from each file (no actions loaded)
- `load(sessionId)` returns the full `ReplayFile` including all actions

### Data Model

| Type | Description |
|---|---|
| `ReplayFile` | Root record: `ReplayHeader` + `Map<UUID, List<ReplayAction>> actions` |
| `ReplayHeader` | `sessionId`, `hostName`, `startTimestamp`, `durationMs`, `winnerTeamColorName`, `participantNames`, `mapTypeName`, `teamColorsByPlayerUuid` |
| `ReplayAction` | Sealed interface; subtypes: `MoveAction`, `BlockChangeAction`, `DeathAction`, `RespawnAction`, `PhaseAction`, `BedDestroyAction` |
| `BlockRestore` | `(x, y, z, worldName, material)` — output of `ReplaySeek.computeRestores` for backwards seeking |

Serialized with Gson using a `type` discriminator field. UUID serialized as a string. Inner `Gson` instance in the adapter avoids recursive `StackOverflowError`.

### Seek Utility (`ReplaySeek`)

`computeRestores(frames, fromMs, toMs)` — pure static method. For backwards seeks (toMs < fromMs), returns all `BlockChangeAction`s in the window, mapped to `BlockRestore` with `oldMaterial`, in reverse-chronological order. Returns empty list for forward seeks.

### Archived Replay Listing

- Displayed as **yellow wool** in the room listing GUI
- Clicking a replay item starts world creation via `ReplayManager.joinReplay()`; concurrent join attempts are queued via `pendingViewers` and all receive `addViewer()` when the world is ready

### Replay World

- Named `rush_replay_{sessionId}` — void world created via `GameManager.createReplayWorld()`
- Island schematics pasted using `mapTypeName` from the header (falls back to `NORMAL` if absent)
- Destroyed via `GameManager.destroyReplayWorld(world)` when the last viewer leaves
- `ReplayManager` (instance on `Main`) maintains `activePlaybacks`, `pendingViewers`, and `viewerToSession` maps

### Playback (`ReplayPlayback`)

One `ReplayPlayback` instance per active session. All viewers of the same session share one playhead.

- **Mannequins** spawned at each participant's first recorded position, wearing team-colored leather armor (helmet, leggings, boots)
- **Tick loop** runs every server tick; advances `playheadMs += 50 × speedMultiplier`, dispatches actions in window, then teleports follow-camera viewers
- **Dead mannequins** are hidden by teleporting underground (`world.getMinHeight()`); `deadPlayers` set prevents `MoveAction` from moving them while dead

### Dispatchable Actions

| Action | Effect |
|---|---|
| `MoveAction` | Teleports the corresponding mannequin (skipped if dead) |
| `BlockChangeAction` | Sets block to `newMaterial` in the replay world |
| `DeathAction` | Marks player dead; teleports mannequin underground |
| `RespawnAction` | Marks player alive; teleports mannequin to recorded position |
| `PhaseAction("OVERTIME")` | Shows OVERTIME title to all viewers |
| `BedDestroyAction` | Sends bed-destroyed chat message to all viewers |

### Seek

`seek(targetMs)` — forward seek dispatches all actions in the window via `dispatchAction`; backward seek restores blocks via `ReplaySeek.computeRestores`, then calls `repositionMannequins(targetMs)` which rescans all action lists to rebuild mannequin positions and the `deadPlayers` set, and resets all `frameIndices`.

### Viewer Hotbar

| Slot | Item | Function |
|---|---|---|
| 0 | Compass | If following: clears follow target. Otherwise: opens `ReplayFollowGUI` — a chest GUI with one player-head per participant; clicking a head sets/clears the per-viewer follow target |
| 1 | Skull (−) | Steps speed down through `{0.25, 0.5, 1.0, 2.0, 3.0, 4.0}`; display name updates to reflect current speed |
| 2 | Skull (<<) | `seek(playhead − 5 000 ms)` |
| 3 | Gray/Lime Dye | Pause / Resume |
| 4 | Skull (>>) | `seek(playhead + 5 000 ms)` |
| 5 | Skull (+) | Steps speed up through `{0.25, 0.5, 1.0, 2.0, 3.0, 4.0}`; display name updates to reflect current speed |
| 6 | Nether Star | Opens `ReplayViewerMenuGUI` (§8Replay Viewer, 3 rows): slot 11 = OAK_DOOR to leave; slot 15 = gray/lime dye to toggle Night Vision |

Speed multiplier steps: `{0.25, 0.5, 1.0, 2.0, 3.0, 4.0}`. Night vision is cleared unconditionally on replay exit regardless of how the player leaves.

---

## Glossary
