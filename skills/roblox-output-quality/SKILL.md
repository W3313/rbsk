---
name: roblox-output-quality
description: The definition of done for any Roblox change (script, UI, model, balance, config, asset). Use before reporting a Roblox task as finished, when writing a test plan or QA pass, or when asked to "check", "verify", "make sure it works" or "polish". Covers the PC / phone / tablet test matrix, no-placeholder rules, read-back verification, screenshot evidence and honest reporting with no "it should work".
---

# Roblox output quality: the definition of done

A Roblox change is done when a player on PC, phone and tablet would see it working in the live game, and you have
proof. Not when the code compiles, not when it worked once in Edit mode.

## The bar

1. **It runs in Play, not only in Edit.** Start a playtest (server + client). The feature works end to end and the
   Output window shows no errors or warnings from your scripts, in both the Server and the Client data models.
2. **It works on every device class the game ships to.** At minimum:
   - PC: a normal window (about 1920x1080) and a small one (about 1280x720).
   - Phone, landscape: a small old phone (iPhone SE / 7 class, 667x375), a modern notch phone, and a short Android
     (360 px tall).
   - Tablet: an iPad.
   - Gamepad if console is enabled.
   Use the Device Simulator (Test tab). Touch input, safe areas, the jump button and the thumbstick change what fits.
3. **No placeholders.** None of: `TODO`, "Lorem", "Item1", "Button", default grey parts, `rbxassetid://0`, missing or
   white icons, debug prints, temporary test values, stray test attributes, default fonts where the style uses another.
4. **Read-back verification.** After every write, read it back from where it lives:
   - script pushed -> read its Source back and compare length + hash with the source file;
   - pass / product created or repriced -> GET it back and check name, price, on-sale state;
   - asset uploaded -> check its moderation state before using the id;
   - place saved / published -> confirm in Creator Hub (Activity History), not only in Studio's toast.
5. **Evidence.** Screenshots of the result on each device class (before / after for visual changes), a short clip for
   anything animated, and the numbers that matter (hashes, triangle counts, fps, prices, odds).
6. **No residue.** Remove temporary scripts, test attributes, debug switches, scratch DataStore keys and mock flags.
   Any Studio-only switch must default to the live behaviour when unset.
7. **Scope held.** Only what was asked changed. Existing names, prices, numbers, layouts and systems stay unless the
   owner said, in their own words, to change them.

## Banned in reports

- "It should work", "this probably fixes it", "I believe this is correct" (about anything you could have tested).
- "Tested" when you only read the code. Say "read the code, not run".
- Claiming a device you did not open. Say "phone layout not checked".
- Silent partial work. If a step was skipped, failed or is blocked, it goes in the report.

When you cannot test something (live-only features such as teleports, real purchases, ads, live leaderboards, other
players), say exactly what was not tested and why, and what the owner should check after publishing.

## Report template

```
Done: <one line, what now works>
Changed: <files / scripts / assets, with new hash or id>
Verified:
  - Play test, server + client console clean
  - PC 1920x1080 + 1280x720, iPhone SE, notch phone, iPad: screenshots <paths>
  - read-back: <script hashes match source / pass price read back 199>
Not verified: <live-only things, devices not opened, and why>
Risks / follow-ups: <anything the owner must decide or watch>
```

## Severity scale for findings

| Level | Meaning | Ship? |
|---|---|---|
| BLOCKER | Crash, data loss, lost purchase, softlock, a player cannot progress, policy violation | Never |
| MAJOR | A core flow is broken on one device class, wrong numbers, overlapping or unreachable buttons | Fix first |
| MINOR | Cosmetic but visible: clipped text, misaligned element, wrong colour | Fix soon |
| POLISH | Feel and finish: easing, spacing, sound timing | When time allows |

## Common traps (and the fix)

| Trap | Fix |
|---|---|
| Works for the owner account, broken for players | Owners often have admin powers, owned passes and regional prices. Test as a plain new player too. |
| Works on a late-game save only (or only on a fresh one) | Test both: a brand-new save (first-time flow) and an advanced save. |
| Edited a ModuleScript, command bar still runs the old one | The command bar caches `require`. Use `require(module:Clone())` or restart the playtest. |
| Fine in Studio, missing live | Studio differs: no teleports, no ads, DataStores need API access, MessagingService is local, some content created by script in Edit does not survive publishing. Verify live-only paths in a live test server. |
| Text fits at 1080p, cut off on phones | Check `TextFits` and look at the smallest phone. Numbers grow: test with the biggest value a player can reach. |
| A popup covers a button only sometimes | Trigger every popup that can appear at once (join rewards, tutorials, offers) and look again. |
| Device Simulator leaves emulation on | Stop the simulation at the end of a device run; it can carry into the next Play. |
| "Done" while another session still holds the file | Check ownership and base your change on the latest version (see `roblox-agent-team-workflow`). |

## Final checklist

- [ ] Play test passed, server and client consoles clean of your errors
- [ ] PC (two sizes), small phone, notch phone, short Android, tablet checked with screenshots
- [ ] No placeholders, debug prints or test values left
- [ ] Every write read back (source hash, API GET, moderation state, Activity History)
- [ ] Temporary scripts, attributes, keys and switches removed; Studio switches default to live
- [ ] Report lists what was verified, what was not, and why
