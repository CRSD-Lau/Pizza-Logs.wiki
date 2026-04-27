# Roadmap

Items are roughly priority-ordered. Nothing here is a firm commitment or timeline.

---

## In Progress

### Difficulty Detection Fix
The parser is not correctly distinguishing Hardcore from Normal difficulty in some cases. This is a regression being actively investigated.

---

## Planned

### Stats & Analytics Page
A new `/stats` page surfacing aggregated analytics across all uploaded logs:

- **Class performance** — average DPS/HPS by class across all parses
- **Raid comparisons** — instance vs instance, week over week trends
- **All-time records** — top parses over time, progression charts
- **Guild trends** — how the raid is improving as a whole

Will use the same Recharts library already in use for fight charts.

### Power Word: Shield Absorbs
Disc priests' PW:S contribution will be added to HPS.

- Detection via `SPELL_AURA_APPLIED` events for PW:S spell IDs
- Consumption tracked from the `absorbed` field on incoming damage events
- Displayed as a combined **Healing + Absorbs** column (not separate)

This closes the ~25% HPS gap Disc priests currently show vs Skada.

### Skada Number Verification
A full manual comparison of Pizza Logs vs in-game Skada numbers for the same fight, to confirm DPS and HPS are matching correctly after the Skada-WoTLK audit.

---

## Considering

- **Per-boss spell breakdowns on leaderboard pages** — see what spells the top parses are using
- **Raid composition graphs** — what specs were in the raid, how that correlates to performance
- **Weekly digest** — auto-generated summary of the week's raids

---

## Won't Do

| Feature | Reason |
|---|---|
| Heroic difficulty detection | Warmane uses same NPC IDs for 25N/25H — no reliable signal in the log |
| Real-time during-raid tracking | Requires a live log stream; out of scope |
| Cross-guild comparisons | Data is scoped to PizzaWarriors only |
