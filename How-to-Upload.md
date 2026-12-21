<!-- Author: Neil Mitchell | Creator: Neil Mitchell | Last Modified By: Neil Mitchell -->
# How to Upload

## Record a Complete Log

Before the first pull, enter `/combatlog` in the game yourself. Run the same command after the raid to stop logging. Keep the full recording, including summons and buffs before combat, because that evidence can affect pet and shield attribution.

The log is normally in the client's `Logs/WoWCombatLog.txt` file. The installation folder depends on your setup.

## Uploading

1. Open [Pizza Logs](https://pizza-logs-production.up.railway.app).
2. Enter your character name, choose the realm and optionally enter the guild or raid-group label.
3. Read the upload rules and acknowledge permission to share the log and publish the resulting report.
4. Select a `.txt` or `.log` file, or a `.zip` containing exactly one combat log.
5. Keep the tab open through validation, preview, parsing and saving.
6. Choose **View raid report** when saving completes.

Completion notifications are optional. Uploading does not require browser notification permission.

## File Requirements

The default upload ceiling is **1 GiB**. A ZIP may also expand to at most **1 GiB**. ZIP files can reduce transfer time. They must contain one `.txt` or `.log` combat log and no unrelated files. Safe empty folders are allowed within the 32-entry limit.

Encrypted archives, nested archives, unsupported compression and unsafe paths are rejected. Content validation checks the entire log. Binary content, malformed records and excessive processing complexity can cause rejection even below the size limit.

When upload capacity is busy, wait before trying again. Starting more tabs does not bypass admission limits. An interrupted upload must be uploaded again.

## Duplicates and Historical Reports

An identical completed file links to its existing report. Encounter fingerprints separately prevent the same pull from being stored twice while preserving distinct repeated pulls.

A parser fix does not automatically change stored reports. Uploading identical bytes again does not force a reparse. Correcting a historical report needs the original log and a separately reviewed repair or reprocessing operation.

## Privacy and Help

Keep the original log until the report is saved and reviewed. Character names and raid performance in the report become public. Raw uploaded files are not offered for public download.

Use **Report a bug** for incorrect results. Include a public report link and a short description of what differs. Do not post private raw logs or credentials in an issue.

See the [detailed upload guide](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/guides/uploading.md) and [privacy notice](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/PRIVACY.md).
