# TigrouRush's Game Design

**Platform:** Minecraft Bukkit plugin (Paper 26.1.2), LSP > Java 21, TARGET BUILD > 25 
**Type:** BedWars / Rush hybrid — 4/8-team arena, each team on its own island. Destroy enemy beds to prevent their respawns. Last team standing wins.

# Glossary

Key domain terms used throughout this document and the codebase.

| Term | Definition |
|---|---|
| **Archived Replay** | A completed GameRoom session serialized to `plugins/TigrouRush/replays/{sessionId}.json`. Identified by the room's 8-char session ID. At most 20 are retained; the oldest is deleted when a new one would exceed that cap. |
| **Playhead** | The current replay position in milliseconds from game start. Advances each server tick by `50 × speedMultiplier` ms. Frozen when the replay is paused. Seeking backwards reverses all `BlockChangeAction`s between the target time and the current Playhead. |
| **Speed Multiplier** | The rate at which the Playhead advances. One of `{0.25, 0.5, 1.0, 2.0, 3.0, 4.0}`. Default: 1.0. Decreased via the minus-skull hotbar item; increased via the plus-skull hotbar item. |
| **Viewer** | A player watching a `ReplayPlayback` in SPECTATOR gamemode inside the Replay World. Holds the fixed replay hotbar. Receives hub inventory on exit regardless of how they leave. |
| **Following Target** | The UUID of the game participant whose Mannequin a Viewer is currently tracking. Set via the compass GUI. When set, the Viewer is teleported to the Mannequin's position each tick. `null` means the Viewer moves freely. |
| **Replay World** | A temporary void world created on demand when a `ReplayPlayback` starts. Island schematics are re-pasted fresh. All Viewers of the same session share this world. Deleted when the last Viewer leaves. |
| **GameRoom** | A self-contained game instance (one void world, one `Game` object, one host). See [World & Map](World--Map). |
| **WaitingRoom** | The pre-game lobby schematic pasted into a GameRoom world during CREATING. See [World & Map](World--Map). |