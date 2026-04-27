# Technical Overview

For contributors and anyone curious about how the site works.

---

## Architecture

```
Browser
  │
  │  POST /api/upload  (multipart, SSE progress stream)
  ▼
Next.js App  (Railway Web Service — Node 22)
  │
  │  HTTP → parser service
  ▼
Python FastAPI Parser  (Railway parser-py — Python 3.12)
  - Streams .txt log line-by-line
  - Heuristic boss detection (no ENCOUNTER_START/END on Warmane)
  - Replicates Skada-WoTLK damage/healing logic exactly
  - Returns structured JSON
  │
  ▼
PostgreSQL  (Railway Postgres)
```

---

## Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS 3.4 |
| Database | PostgreSQL 16 + Prisma 5 |
| Parser | Python 3.12 + FastAPI |
| Charts | Recharts |
| Hosting | Railway (two services) |

---

## Parser: Skada as Source of Truth

The parser replicates [Skada-WoTLK](https://github.com/bkader/Skada-WoTLK) exactly.

Every decision is grounded in Skada's Lua source:
- `Damage.lua` — which events count as damage
- `Healing.lua` — heal formula (`effective = max(0, gross - overheal)`)
- `Tables.lua` — spell exclusion lists (currently none for healing done)
- `Functions.lua` — combat log field index definitions

---

## Boss Detection

Warmane does not emit `ENCOUNTER_START` / `ENCOUNTER_END` events. Boss encounters are detected heuristically:
- Named NPC GUIDs matching boss definitions in `parser/bosses.py`
- Fight boundaries inferred from combat activity gaps
- Kill detection via boss `UNIT_DIED` events (special handling for Valithria, Gunship)

---

## Deduplication

Two layers prevent duplicate data:

| Level | Method |
|---|---|
| File | SHA-256 of full file content |
| Encounter | SHA-256 of `bossName + difficulty + weekBlock + sorted(top25 players)` |

The encounter fingerprint means two officers uploading logs from the same raid night won't create duplicate encounters.

---

## Data Model (simplified)

```
Guild → Realm
Upload → Guild
  └── Encounter (one per boss attempt)
        └── Participant (one per player per encounter)
              └── SpellBreakdown

Milestone (top-N records per boss per difficulty per metric)
```

---

## Running Locally

See the [README](https://github.com/CRSD-Lau/pizza-logs#local-development) for full local setup instructions.

---

## Tests

```bash
cd parser
pytest tests/ -v
```

71 tests covering parser core logic, boss detection, damage/heal event handling, and deduplication.
