---
name: roblox-studio-crash-recovery
description: Recovering work after Roblox Studio crashes, freezes or closes with unsaved changes, and preventing data loss in Studio. Use when Studio crashed, a window vanished, the "Auto Recovery File Found" dialog appears, a place lost recent edits, or before long editing sessions - AutoSaves location, backing up recovery files first, Review vs Ignore, relinking a recovered local file to its place with Save to Roblox As > Overwrite (a save, not a publish), auditing against source, and habits that make crashes cheap.
---

# Studio crash recovery

Studio crashes. The work survives if you back up the recovery files before touching anything, and if your scripts
also live on disk.

## Prevention (do this every session)

- **Save to Roblox regularly**, and always after a big push (File > Save to Roblox, or the MCP `save_place` tool).
  Saving creates a cloud version; it does not publish.
- **Keep scripts on disk** as the source of truth (see `roblox-studio-mcp-automation`). Then a lost Studio session
  costs a re-push, not a rewrite.
- **Fewer Studio windows.** Each open place uses memory; four or more windows plus a playtest or a video capture is
  where crashes cluster. Close what you don't need.
- Stop playtests you're not using. Don't record video while doing heavy work in other windows.
- Don't start Studio a second time to "open" something already open: it creates an extra instance.

## Where the recovery files are (Windows)

```
%LOCALAPPDATA%\Roblox\RobloxStudio\AutoSaves\
    <placeId>_AutoRecovery_0.rbxl    (one per place that was open)
```

(Older Studio versions and macOS may use another folder, often a `Roblox/AutoSaves` folder under Documents; if
unsure, search the disk for `*_AutoRecovery_*.rbxl`.)

## Recovery procedure

1. **Back up first.** Before reopening Studio, copy the whole AutoSaves folder somewhere safe with a timestamp.
   Reopening and picking the wrong button can delete or overwrite these files.
   ```powershell
   $src = "$env:LOCALAPPDATA\Roblox\RobloxStudio\AutoSaves"
   $dst = "$env:USERPROFILE\StudioRecovery\$(Get-Date -Format yyyyMMdd-HHmmss)"
   New-Item -ItemType Directory -Force $dst | Out-Null
   Copy-Item "$src\*" $dst
   Get-ChildItem $dst | Select-Object Name, Length, LastWriteTime
   ```
2. **Reopen the place** (from Creator Hub, the Studio start page, or the command line). Studio shows an
   **"Auto Recovery File Found"** dialog. It is a separate window: bring it to the front without maximising or
   resizing (some window tricks dismiss it, which counts as Ignore).
3. Click **Review**. Studio opens the recovered file as a **local file**: `game.PlaceId` is 0 and it is not linked to
   the cloud place. (Ignore discards the recovery.) Alternatively, open the backed-up `.rbxl` directly.
4. **Relink without publishing:** File > **Save to Roblox As** > pick the owner (user or group) > the experience >
   the place > **Overwrite**. This saves a new cloud version of that place and links the window to it. It does
   **not** publish.
5. **Audit against source:** compare every script's length and hash with the files on disk; re-push anything newer
   on disk. Check models and settings edited since the last save.
6. **Save again** once the audit passes. Publish later through the normal release flow.

## Team Create caveat

In Team Create, the cloud copy may already hold teammates' newer work. Before overwriting the place with a local
recovery, open the cloud version and compare; overwrite only what was really lost, or copy the missing pieces over
by hand. Tell the team before you overwrite.

## When there is no recovery file

- Open the place from the cloud: it holds everything up to the last save / Team Create autosave.
- Version History (Creator Hub > the place) has older saved versions.
- Scripts: re-push from disk. Models: rebuild from generators or re-import.

## After recovery

- Note what was lost and why (which window, what was running), and adjust: fewer windows, more frequent saves.
- Re-check anything that depended on window ids or process ids (they change after every restart).
- Remove recovery backups once the place is verified and saved (keep the latest one for a few days).

## Checklist

- [ ] AutoSaves folder backed up before reopening Studio
- [ ] Review (not Ignore) on the recovery dialog, or opened the backup `.rbxl`
- [ ] Save to Roblox As > owner > experience > place > Overwrite (save, not publish)
- [ ] Scripts audited against disk; missing pushes re-applied
- [ ] Team Create: compared with the cloud copy before overwriting
- [ ] Saved; publish left to the release flow
