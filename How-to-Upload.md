# How To Upload

## Finding Your Combat Log

WoW writes combat logs to:

```text
World of Warcraft/Logs/WoWCombatLog.txt
```

On Warmane, the path is usually:

```text
C:\World of Warcraft 3.3.5\Logs\WoWCombatLog.txt
```

Before the first pull, enable combat logging in game:

```text
/combatlog
```

You should see "Combat Logging" in chat. Run the same command again after the raid to turn it off.

## Uploading

1. Go to https://pizza-logs-production.up.railway.app.
2. Drag `WoWCombatLog.txt` onto the upload zone, or click to browse.
3. Select the realm and guild.
4. Wait for parsing to complete.
5. Open the linked raid session when the upload is done.

## File Size

Large log files can take longer. The parser streams the file instead of loading the full file into memory at once. A hard server-side byte limit is still planned.

## Duplicates

If the same fight already exists in the database, the duplicate encounter is skipped. This lets multiple officers upload overlapping logs without creating duplicate boss records.

## Tips

- Log the whole raid night. The parser splits sessions when there is a long gap between encounters.
- Upload after every raid so records and milestones stay current.
- Keep the raw `WoWCombatLog.txt` until the upload completes.
