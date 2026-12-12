# Dead Ahead: Reforged (offline remaster)

APK builds are published under **Releases**. In-game auto-update reads `version.json`.

- Base: Dead Ahead Zombie Warfare 4.4.8 → 5.6.6 (versionCode 5336)
- Signing: `test.jks` (CN=DeadAheadMod), v1+v2+v3

## Mods

**Economy / progression**
- Offline, no ads, apkaward removed
- Fuel cap 60, +1 per minute, no fuel cost to start a level
- Starting courage (mana) 20
- All units fixed level `^1` (no level bonus); upgrade entry removed
- Coins economy, supply levels drop 80+ coins

**Waves**
- Per-chapter spawn pools + two-way crossover, previous-chapter units kept
- Small hordes: light zombies only (`hp ≤ 292`)
- Big hordes: exactly at 180s, 5 waves of fast + heavy + one-for-one + bandits
- Multiple different bosses per level, more of them later
- Difficulty curve: chapter 1 easiest → chapter 5 clearable
- Bandits (`b_*`) spawn globally; main story melee-only, bridge uses all
- Seasonal / event-only units removed entirely

**Endless bridge**
- 1000 segments / 4000 waves, free entry, double rewards
- Segments 991–1000 are an intentional wall

**UI**
- Team menu shows 7 slots (battle still deploys 6 — the battle layer hard-codes 6 deployment slots)
- Auto-update: download percentage, failure falls back to the release page

## Notes

- `libil2cpp.so` patch offset = VA − 0x4000
- Dex equal-length string edits require recomputing SHA-1 (0x0C:0x20) and Adler-32 (0x08:0x0C)
- `apktool.yml` `doNotCompress` must not contain `- so`
- Never change the battle-side `Take(6)` / `Count == 6` (VA 0x20DB210 / 0x20DB200) — it crashes natively
- Build: `apktool b` → `zipalign -f -p 4` → `apksigner sign`

## History

| Version | Notes |
|---|---|
| 5.6.6 | Wave rebalance, bridge 1000 segments, 7-slot team UI, fuel/mana tuning |
| 5.0.4 | Mixed-chapter waves, 6-layer big horde |
| 5.0.0 | First offline remaster |
