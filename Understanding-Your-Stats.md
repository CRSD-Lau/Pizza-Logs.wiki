# Understanding Your Stats

## DPS

DPS is damage divided by fight duration.

For encounter leaderboards, Pizza Logs uses the app's stored effective damage value. That value subtracts overkill and absorbed damage from the raw amount so the ranking reflects useful boss damage. Some session-level reporting also stores broader session damage for audit and comparison paths.

Pet damage is attributed to the owner when the pet can be resolved from the log.

## HPS

HPS is effective healing divided by fight duration.

Formula:

```text
effective = max(0, gross_heal - overheal)
```

This follows Skada-WoTLK healing behavior for healing events. Absorbs are not included as healing done yet, so Discipline priest output should be read with that limitation in mind.

## Fight Duration

Kill duration uses the boss death timestamp. It does not use the last post-kill combat event, which prevents inflated DPS and HPS numbers from trailing events after the boss dies.

Wipe duration uses the last recorded combat event for that encounter.

## Sessions

The app groups encounters into raid sessions so a long raid night and a later pug are easier to review separately.

## Milestones

When a parse ranks in the top 100 for a boss, it can earn a milestone:

| Rank | Milestone |
|---|---|
| #1 | All-time best |
| #3 | Top 3 |
| #5 | Top 5 |
| #10 | Top 10 |
| #25 | Top 25 |
| #50 | Top 50 |
| #100 | Top 100 |

Milestones are tracked separately for DPS and HPS, per boss, per difficulty.

## KILL And WIPE

`KILL` means the boss died.

`WIPE` means the attempt ended before the boss died.

Wipe encounters are included so progression attempts can still be reviewed.
