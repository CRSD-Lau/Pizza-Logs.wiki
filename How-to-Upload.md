# How to Upload

## Finding Your Combat Log

WoW writes combat logs to:

```
World of Warcraft/Logs/WoWCombatLog.txt
```

On Warmane the path is typically:

```
C:\World of Warcraft 3.3.5\Logs\WoWCombatLog.txt
```

Make sure **combat logging is enabled** during the raid. Type this in-game before the first pull:

```
/combatlog
```

You'll see "Combat Logging" appear in your chat. Type it again to toggle it off after the raid.

---

## Uploading

1. Go to **https://pizza-logs-production.up.railway.app**
2. Drag your `WoWCombatLog.txt` onto the upload zone, or click to browse
3. Select your **Realm** and **Guild** from the dropdowns
4. Wait for parsing to complete (progress bar shows status)
5. You're redirected to your upload's session breakdown when done

### File Size

Large log files (500 MB+) take longer but are fully supported. The parser streams the file rather than loading it all at once.

### Duplicates

If the same fight already exists in the database (uploaded from a different officer's log), the duplicate encounter is skipped automatically. You won't see double entries.

---

## Tips

- **Log the whole night** — the parser splits your log into sessions automatically (>60 min gap = new session)
- **Upload after every raid** — the sooner you upload, the sooner records and milestones are updated
- **Multiple officers can upload** — deduplication handles overlapping encounters
