# Understanding Your Stats

## DPS (Damage Per Second)

Damage dealt divided by the fight duration. Duration is measured from the first hit on the boss to the boss death timestamp — the same window Skada uses in-game.

**What counts:**
- All direct damage, periodic damage (DoTs), reflected damage (Ret Aura/Thorns), and building damage (Gunship cannons)
- Pet damage is attributed to the owner when the pet can be resolved

**What doesn't count:**
- Overkill damage (damage dealt beyond the boss's remaining HP) is **included** in the total — same as Skada

---

## HPS (Healing Per Second)

Effective healing divided by fight duration. **Effective** means overheal is subtracted — only the portion that actually landed on a target below full HP counts.

**Formula:** `effective = max(0, gross_heal - overheal)`

This matches Skada's Healing.lua exactly.

**Known gap for Disc Priests:** Power Word: Shield absorbs are not yet included in HPS. A Disc priest's shown HPS will be ~21-28% lower than their Skada value until this is implemented. Every other healer spec is accurate.

---

## Fight Duration

Kill duration uses the **boss death timestamp** — not the last combat event. This prevents inflated DPS numbers from post-death tailing events.

Wipe duration uses the last recorded combat event for that encounter.

---

## Sessions

Your combat log is split into sessions when there's a gap of more than 60 minutes between encounters. This separates a main raid night from a late VoA pug, for example.

---

## Milestones

When your parse ranks in the top 100 for a boss, you earn a milestone:

| Rank | Milestone |
|------|-----------|
| #1 | All-time best |
| #3 | Top 3 |
| #5 | Top 5 |
| #10 | Top 10 |
| #25 | Top 25 |
| #50 | Top 50 |
| #100 | Top 100 |

Milestones are tracked separately for DPS and HPS, per boss, per difficulty.

---

## KILL vs WIPE

**KILL** — the boss died.  
**WIPE** — the raid died before the boss did.

Wipe encounters are included in the breakdown so you can track progression attempts.
