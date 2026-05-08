# Technical Overview

For contributors and anyone curious about how the site works.

## Architecture

```text
Browser
  POST /api/upload with multipart file and SSE progress
  |
Next.js app on Railway Web Service, Node 22
  |
  HTTP request to parser service
  |
Python FastAPI parser on Railway parser-py, Python 3.12
  - Streams the text log line by line
  - Uses encounter markers when reliable
  - Falls back to heuristic boss detection for Warmane logs
  - Applies Skada-WoTLK damage and healing rules
  - Returns structured JSON and warnings
  |
PostgreSQL on Railway
```

## Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS 3.4 |
| Database | PostgreSQL 16 and Prisma 5 |
| Parser | Python 3.12 and FastAPI |
| Charts | Recharts |
| Hosting | Railway with separate web and parser services |

## Parser Source Of Truth

The parser is built against Skada-WoTLK behavior:

- `Damage.lua`: damage event coverage
- `Healing.lua`: effective healing formula
- `Tables.lua`: spell exclusion lists
- `Functions.lua`: combat-log suffixes and field indexes

Important rules:

- Damage events include direct, swing, ranged, periodic, shield, split, and building damage.
- Effective healing is `max(0, gross - overheal)`.
- `SPELL_HEAL_ABSORBED` is not healing done.
- `SWING_DAMAGE` uses shifted indexes because it has no spell fields.
- KILL duration uses the boss death timestamp, not the last post-kill event.
- Gunship has Warmane-specific outcome handling.

Full details live in `docs/parser-contract.md` in the repository.

## Deduplication

Two layers prevent duplicate data:

| Level | Method |
|---|---|
| File | SHA-256 of the full file content |
| Encounter | SHA-256 fingerprint from boss, difficulty, time block, and sorted participant names |

## Data Model

```text
Realm
Guild
Upload
  Encounter
    Participant
      SpellBreakdown
Milestone
GuildRosterMember
ArmoryGearCache
WowItem
```

## Warmane Data

Warmane live fetches may fail from Railway or local scripts because of blocking. The supported path is browser-assisted import from the admin area:

- Warmane Gear Sync userscript for character equipment and icon backfill.
- Warmane Guild Roster userscript for roster rank, class, race, professions, and member rows.

## Running Locally

See the repository README for full setup, local launchers, parser setup, database commands, and validation checks:

https://github.com/CRSD-Lau/Pizza-Logs#local-development

## Tests

Common checks:

```bash
npm run lint
npm run type-check
npm run build
```

Parser suite:

```bash
cd parser
pytest tests/ -v
```
