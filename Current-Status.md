# Current Status

Last updated: 2026-05-08

## What Works Today

### Upload And Parsing

- Upload Warmane WotLK combat logs through the web app.
- Parse progress streams back to the browser while the file is processed.
- File-level and encounter-level duplicate detection prevent repeated uploads from creating duplicate fights.
- The parser supports marker-based and heuristic encounter segmentation.
- Warmane edge cases, including Gunship and heroic evidence, are handled with narrow parser rules.

### Raid Pages And Rankings

- Raid history grouped by upload and session.
- Session detail pages with boss results, participant rows, and player drill-downs.
- Boss pages, all-time leaderboards, weekly summaries, and milestone records.
- DPS and HPS records are tracked per boss, difficulty, metric, and player.

### Players, Gear, And Roster

- Player profiles combine combat-log participation, roster-only members, cached Warmane gear, and local item metadata.
- The public guild roster is paginated at 20 members per page.
- Player avatars use class icons, with initials as the fallback.
- Warmane gear and roster imports are browser-assisted from the admin area because server-side Warmane fetches are unreliable.

### Admin And Operations

- Admin diagnostics, upload history, cleanup actions, and import helpers are protected by `ADMIN_SECRET`.
- Railway production uses separate web and parser services.
- Local Windows launchers start and stop the web app, parser, and PostgreSQL service on Neil's laptop.

## Known Limitations

| Limitation | Status |
|---|---|
| Absorbs | Not implemented as a separate healing or absorb metric yet |
| Upload size enforcement | The UI advertises 1 GB, but the server still needs a hard byte limit |
| Upload rate limiting | Still open security work |
| Warmane live fetches | Browser-assisted imports remain the supported path |
| Heroic and Gunship evidence | Some Warmane logs cannot prove every difficulty detail without supporting session evidence |

## Parser Accuracy

Parser work is grounded in Skada-WoTLK source behavior. Damage and healing event coverage, effective healing, shifted `SWING_DAMAGE` indexes, kill duration, Gunship handling, and malformed-line warnings are documented in the repository parser contract.

Absorbs remain future work and should not be read as healing done until that metric is added.

## Current Workflow

Codex works on `codex-dev`, opens pull requests into `main`, and does not push or merge `main` directly. Railway deploys production only after Neil merges `main`.
