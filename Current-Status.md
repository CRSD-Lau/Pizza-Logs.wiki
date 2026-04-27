# Current Status

*Last updated: 2026-04-26*

## What Works Today

### Upload & Parsing
- Upload any Warmane WotLK combat log (`.txt`) — files up to 1 GB
- Real-time progress stream while parsing
- Duplicate detection — re-uploading the same log or the same fight from a different log is handled gracefully
- Supports Naxxramas, Eye of Eternity, Obsidian Sanctum, Vault of Archavon, Ulduar, Trial of the Crusader, Icecrown Citadel, and Ruby Sanctum

### Damage Meters
- DPS per player, per boss fight
- Spell-by-spell breakdown (expand any player row)
- Parser matches Skada-WoTLK exactly — same events, same formula

### Healing Meters
- HPS per player, per boss fight
- Effective heal only (gross minus overheal) — matches Skada's Healing.lua formula
- **Known gap**: Power Word: Shield absorbs (~21-28% of a Disc priest's contribution) are not yet counted — this is a known limitation, not a bug

### Leaderboards & Records
- All-time rankings per boss per difficulty (DPS and HPS)
- Milestone ranks: #1, #3, #5, #10, #25, #50, #100
- Per-boss leaderboard pages with kill history

### Player Profiles
- All-time records per player
- Per-session stats via session drill-down

### Raids Page
- Full upload history with session breakdown
- Boss-by-boss kill results (KILL / WIPE)

---

## Known Limitations

| Limitation | Status |
|---|---|
| Heroic difficulty undetectable | Warmane uses same NPC IDs for 25N and 25H — no reliable signal |
| Hardcore vs Normal detection | Regression — currently broken, fix in progress |
| PW:S absorbs not counted in HPS | Planned — will be combined into the HPS column when implemented |
| DPS gap <1% vs Skada | Orphaned pets (no SPELL_SUMMON before log start) — accepted |

---

## Parser Accuracy

The parser has been audited against the Skada-WoTLK Lua source. As of 2026-04-26:

- **DPS**: within <1% of Skada (orphaned pet edge case only)
- **HPS**: ~21-28% below Skada for Disc priests (PW:S absorbs not yet implemented); accurate for all other healers

---

## Test Coverage

71 automated tests covering parser logic, boss detection, damage/heal event handling, and deduplication.
