# Combat

### Damage

- **Fall damage** is divided by `fallDamage` multiplier (default 5.0)
- **TNT explosion damage** is divided by `TNTDamage` multiplier (default 5.0)
- **Melee damage** is unmodified (default Minecraft values)

### Kill & Assist Tracking

- Last player to hit within **10-second window** = **killer**
- Any player dealing **≥ 25% of the killer's total damage** to the victim = **assist**
- Tracking data cleared after kill resolution

### Scoring

| Event | Points |
|---|---|
| Kill | +10 |
| Assist | +5 |
| Death | 0 (no penalty to score) |

### Extra Hearts (Bed Bonus)

When a team destroys an enemy bed, **all surviving members of the destroying team immediately earn a permanent health bonus** (gated on `extraHearts` config flag):
- `+2 hearts × total beds destroyed by the team` (applied as `extra_hearts` attribute modifier)
- Old modifier is replaced by the new cumulative total on each subsequent destruction
- Applied regardless of whether enemy players are still alive

### TNT Mechanics

- Right-click a TNT block to ignite it
- Fuse: **80 ticks (4 seconds)**, configurable
- Explosion radius: **4.0 blocks**, configurable
- Destroys: sandstone, end stone, TNT, beds
- Chained TNT explosions credit the original detonator
- Bed destruction triggers `onBedDestroyed(team, destroyer)`

---

## Death & Respawn
