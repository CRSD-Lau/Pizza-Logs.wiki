<!-- Author: Neil Mitchell | Creator: Neil Mitchell | Last Modified By: Neil Mitchell -->
# Understanding Your Stats

## Damage and DPS

DPS is recorded outgoing damage divided by the relevant duration. Headline damage uses the raw reported damage-event amount. It does not subtract overkill or absorbed metadata from that amount.

Encounter damage can include adds and mechanics as well as the boss. Boss-only and target breakdowns are supplemental views. Pet damage is attributed to an owner only when supported by summon or owner-exclusive evidence.

## Healing and Absorbs

Effective healing is `max(0, gross healing - overheal)`. HPS is effective healing divided by duration.

Absorbs are implemented as a separate stored metric. APS is attributed absorbed damage divided by duration. Overlapping shields or incomplete evidence can leave absorbs unattributed.

The **Healing + absorbs** view combines effective healing with attributed absorbs. Its per-second rate is explicitly labelled. Do not treat HPS alone as the combined rate.

Encounter totals can include non-player healing or unattributed absorbs. Player rows can therefore add up to less than the headline total.

## Duration and Scope

A kill ends at the boss death timestamp. Other encounter windows end at the last boss-destination event. Unrelated post-fight events do not extend the encounter duration.

The raid report offers **All Boss Attempts** and **Successful Boss Fights**. Both exclude between-fight trash. The first includes stored kills, wipes, unknown outcomes and short pulls. The second includes stored kills only.

Player rates in these summaries divide summed output by the combined duration of the selected fights. Every player uses that duration, including fights they sat out. These measure contribution across the selected fights.

The separate **Full Session Breakdown** includes trash and downtime and uses the full session duration. Older reports may lack some full-session analytics.

## Outcomes and Short Pulls

`KILL` means supported success evidence was found. Some encounters, including Warmane Gunship, use documented encounter-specific rules. `WIPE` records an unsuccessful attempt. Missing or conflicting evidence can remain `UNKNOWN`.

Public wipe and pull counts normally exclude recorded wipes strictly shorter than one minute. Kills and unknown outcomes remain included. The include-short-pulls control restores those counts without changing stored data.

The raid summary scopes still include their selected stored attempts. Their totals can differ from the filtered encounter list because the short-pull control applies only to the list and its counts.

## Rankings and Milestones

Milestones record qualifying all-time top-three and current-week best DPS and HPS results by boss and difficulty. The award calculation compares successful boss fights. Equal values can share rank, and multiple attempts by the same player do not compete against that player's own record.

Weekly rankings show up to ten distinct players per metric using each player's highest qualifying attempt during the displayed UTC week. Kills and wipes can qualify. Each displayed rate belongs to one qualifying attempt.

Gear, assignments, raid composition and fight duration affect these comparisons. A rate alone is not a complete measure of player skill.

See the [report guide](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/guides/reading-reports.md) and [parser contract](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/parser-contract.md) for detailed definitions. Stored reports are not automatically recalculated after parser fixes.
