---
name: roblox-publishing-release
description: Saving, publishing and releasing Roblox places safely. Use before and after any publish, when shipping an update across several places in one experience, when rolling back, or when deciding whether to restart servers - Save vs Publish, version history and rollback, old servers running old code, publish order across places, a pre-publish audit (scripts match source, no leftover test attributes, products on sale only when ready), and confirming the publish in Creator Hub Activity History.
---

# Publishing and release

A publish changes what every new server runs. Treat it like a deploy: audit, publish in order, confirm, watch.

## Save vs Publish

| Action | What it does | Players see it? |
|---|---|---|
| File > Save to Roblox (Team Create autosave, MCP `save_place`) | stores a new place version in the cloud | No |
| File > Publish to Roblox | makes the current version live for **new** servers | Yes, in new servers |
| Running servers | keep the code they started with | until they close, restart or migrate |

- Publishing is usually the owner's call. Saving is routine: save after every significant push.
- Check you are in the right place before publishing: window title, `game.PlaceId`, the experience name.

## Pre-publish audit

Run it in every place that will be published, in Edit mode:

- [ ] **Scripts = source of truth.** Every script's length and hash match the files on disk (see
      `roblox-studio-mcp-automation`). No unknown scripts, no stray copies, no unexpected `PackageLink`s.
- [ ] **No leftovers:** test attributes on `workspace`, `ServerStorage`, `Lighting` (only Roblox's own `RBX_` keys
      are expected), temporary scripts, debug prints, kick-test code, scratch DataStore keys.
- [ ] **Studio-only switches default to live** when unset.
- [ ] **Console clean** in a Play test (server and client), on a fresh save and an advanced save.
- [ ] **Phone check** done for UI changes (Device Simulator).
- [ ] **Products / passes:** new ones still off sale; the plan says which go on sale right after the publish.
- [ ] **Data compatibility:** new save fields load in old code (old servers keep running); cross-server keys or
      message formats that changed got a new name / version.
- [ ] **Place settings:** max players, streaming, API services, allowed devices as intended.
- [ ] **Save first**, so the published version equals a saved version you can return to.

## Multi-place experiences: publish order

Publish places that players arrive **into** before the places they leave **from**, and the start place last:

1. Sub-places (worlds, minigames, lobbies) that must understand any new data or teleport arguments.
2. The start place last, so no player reaches a new feature before the places it can send them to are ready.

Publish all places of one update together, in one sitting. A half-published experience mixes versions across
teleports.

## Old servers and restarts

- After a publish, old servers keep the old code. Options:
  - **Leave them**: they drain naturally. Fine for content-only updates.
  - **Migrate to latest update** (soft): players are moved to new servers gradually.
  - **Restart / shut down servers**: everyone is kicked to new servers. Disruptive; only when the owner asks or the
    old code is harmful (exploit, data corruption).
- Many teams have a standing "no restarts" rule; ask before restarting.
- Until old servers are gone, old and new versions run side by side: cross-server systems (matchmaking queues,
  global events, trading) must tolerate both, or use new versioned keys so they don't mix.

## Confirm the publish

- Studio's "Published" toast is easy to miss and Studio's panels can be stale.
- **Confirm in Creator Hub**: the experience's Activity History shows a publish entry per place with time and author.
  Check every place you published.
- Then join a **new live server** (not one you were already in) and test the key paths of the update.
- Watch Creator Hub error reports and the first purchases for the next hour.
- The first publish of a new place can open an audience / access dialog: set it as intended (often private until
  launch).

## Version history and rollback

- Before publishing, note the current live version of each place (Creator Hub > the place > Version History).
- **Rollback:** restore the previous version from Version History (or open it in Studio and publish it), in the same
  place order, then decide on restarts.
- Data written by the new version must stay readable by the old one, or a rollback breaks saves. This is why
  migrations are forward-compatible and additive.
- After a rollback, fix forward on disk; the next publish comes from the source of truth, not from the rolled-back
  place.

## After the publish

- Products planned to go on sale: flip them now, then read them back (API GET or Creator Hub).
- Log the publish where the team can see it (time, places, script hashes).
- Players: an in-game update log only for real new features or big changes. Report to the owner without internal
  version numbers unless asked.

## Checklist

- [ ] Pre-publish audit passed in every place; places saved
- [ ] Publish order: arrival places first, start place last, all in one sitting
- [ ] Each publish confirmed in Activity History
- [ ] Tested in a fresh live server; error reports watched
- [ ] Restart decision made with the owner; versioned keys for cross-server changes
- [ ] Previous versions noted for rollback; publish logged
