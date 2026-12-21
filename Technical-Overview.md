<!-- Author: Neil Mitchell | Creator: Neil Mitchell | Last Modified By: Neil Mitchell -->
# Technical Overview

This describes the repository implementation reviewed on 2026-12-21. Production deployment needs separate verification.

## Architecture

The browser streams upload bytes through the Next.js web boundary to a private FastAPI parser. Progress reports cover validation, preview, parsing and saving. The web service validates parser results and persists reports transactionally in PostgreSQL.

The parser uses temporary storage and deletes temporary upload bytes after worker ownership ends. Public routes expose parsed reports. Raw upload bytes remain private. Progress is process-local. After an interruption, start a new upload.

| Layer | Repository stack |
|---|---|
| Web runtime | Node 24 |
| Frontend | Next.js 16 and React 19 |
| Language and styling | TypeScript and Tailwind CSS 4 |
| Database access | PostgreSQL and Prisma 7 |
| Parser runtime image | Python 3.15 on Alpine |
| Parser service | FastAPI |
| Charts | Recharts |

The repository has separate web and parser deployment definitions for Railway. Exact versions live in the manifests, locks and Dockerfiles.

## Upload Boundary

Both web and parser count bytes. The default file limit is 1 GiB and ZIP expansion is limited to 1 GiB. Archive structure, content, complexity and deadlines have additional controls.

The web admission default permits four active uploads and twelve starts per minute per process. These bounds apply to each web process. Shared quotas remain a future decision. The upload acknowledgement does not authenticate the sender or the recorded events.

The [upload protocol](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/archive-upload-protocol.md) describes the streaming request and progress contract.

## Parser and Deduplication

The [parser contract](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/parser-contract.md) defines event coverage, field indexes, encounter windows and evidence rules.

- Headline damage uses raw reported damage amounts.
- Effective healing excludes overhealing.
- Absorbs are stored separately and credited only with supported evidence.
- Heuristic segmentation remains necessary when Warmane markers are absent or inconsistent.
- File SHA-256 identifies an exact uploaded file.
- Encounter fingerprints include normalized pull identity and participants to distinguish repeated pulls.

Existing completed duplicates return their stored reports. Parser changes do not automatically rewrite historical data.

## Administration and Warmane Data

Administration uses one designated account with password and MFA authentication. Protected pages, APIs and actions check the authenticated session. Browser mutations also require the configured origin. The server uses `ADMIN_SECRET` for signing and encryption.

Gear lookups and authenticated roster refreshes request Warmane server-side. Caches and fallback paths handle available data. Browser import scripts are retired. See the [retirement guide](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/userscript-retirement.md).

## Contributor Validation

Start with the [development setup](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/development/setup.md) and [testing guide](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/development/testing.md).

The main repository gate is `npm run check:pr`. It runs lint, both TypeScript checks, tests, documentation checks, Python lock consistency and a production build.

Parser changes also require the hash-locked Python dependencies and the full parser test suite. CI adds database integration, production-container tests, vulnerability scans and browser acceptance. Static checks do not prove deployed behavior or complete parser compatibility.
