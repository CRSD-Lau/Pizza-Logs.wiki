<!-- Author: Neil Mitchell | Creator: Neil Mitchell | Last Modified By: Neil Mitchell -->
# Current Status

Reviewed on 2026-12-21 against [repository revision 0271a55](https://github.com/CRSD-Lau/Pizza-Logs/tree/0271a550350e5bdd8e8c963badd44282733b0470). This page describes implemented behavior. It does not verify which revision is running in production.

## Upload and Parsing

- Upload `.txt`, `.log`, or a ZIP containing exactly one combat log.
- The web and parser enforce byte limits. The default ceiling is 1 GiB for the uploaded file and 1 GiB for expanded ZIP content.
- Content, archive structure, processing complexity and time limits also apply. A file below the byte ceiling can still be rejected.
- Upload admission limits concurrent requests and starts per minute. Each process maintains its own limits. Replicas have separate admission state.
- Progress covers upload, validation, preview, parsing and saving. Saving must complete before the report is available.
- File hashes and encounter fingerprints prevent duplicate persistence.
- Marker-based and heuristic segmentation handle Warmane logs. Missing or conflicting evidence remains unknown.

## Reports and Player Data

Raid reports include dated sessions, kills, wipes, player details and target breakdowns. Boss pages, leaderboards, weekly summaries and milestones provide historical comparisons.

Headline damage uses reported damage amounts. Effective healing and absorbs are separate stored metrics. The explicitly labelled combined healing view adds attributed absorbs.

Player profiles combine recorded participation with available roster and gear data. Gear requests and administrator roster refreshes use server-side Warmane access with caching and fallback behavior. The old browser userscripts and import workflow are retired.

## Administration and Development

Private administration requires the designated administrator's password and verified MFA session. The server uses `ADMIN_SECRET` for signing and encryption. Sensitive actions also validate the session and request origin.

Changes use short-lived branches and pull requests into `main`. Repository checks and deployment verification are separate gates. The [contributor guide](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/CONTRIBUTING.md) describes the workflow.

## Remaining Limits

| Area | Current boundary |
|---|---|
| Absorb and pet ownership | Incomplete or conflicting evidence can remain unattributed |
| Reference parity | Complete representative UwU compatibility is unproven |
| Upload recovery | After an interruption, start a new upload |
| Historical corrections | Stored reports are not automatically reparsed, and identical completed uploads return the existing report |
| Abuse controls | Admission is process-local and does not authenticate combat events or impose a lifetime storage quota |
| Upstream data | Warmane availability and available cache data affect gear and roster results |

See the [Roadmap](Roadmap), [parser contract](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/parser-contract.md) and [upload security review](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/security/upload-security-review.md) for evidence and limitations.
