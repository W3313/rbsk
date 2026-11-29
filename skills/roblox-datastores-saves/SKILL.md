---
name: roblox-datastores-saves
description: Player saves and persistent data on Roblox. Use when writing or reviewing save / load code, DataStores, session locks, autosave, schema migrations, leaderboards (OrderedDataStore), MemoryStore, cross-place shared data, Studio testing of saves (test keys, mock stores), restoring a player's data, or anything that could wipe or duplicate progress - UpdateAsync, retries and request budgets, never writing real saves from Studio, never saving defaults over real data.
---

# DataStores and saves

A lost save is the worst bug a Roblox game can ship. Every rule here exists because someone lost real progress.

## Non-negotiables

1. **Write player saves with `UpdateAsync`, never `SetAsync`.** UpdateAsync reads the current value and lets you
   refuse or merge; SetAsync blindly overwrites.
2. **Session lock.** Only one server may write a player's save at a time. Without it, a fast rejoin or a teleport
   lets the old server's last save overwrite the new server's progress.
3. **Never save defaults over real data.** If loading failed, do not save for that player in this session (kick with
   a friendly message, or play read-only). Keep a `loaded` flag per player and refuse to save without it.
4. **Never write real saves from Studio.** Studio playtests use a separate test key or a mock store. A playtest that
   writes a real player's key (including the owner's own live save) can destroy it.
5. **Retry with backoff, inside the request budget.** Check `DataStoreService:GetRequestBudgetForRequestType` before
   bulk work. `UpdateAsync` spends both a read and a write.
6. **Keep a version field and migrate forward.** Never drop unknown fields; add new fields with defaults on load.

## Save shape

```lua
type Save = {
	v: number,                 -- schema version
	lock: { job: string, at: number }?,
	data: { cash: number, items: { [string]: number }, receipts: { [string]: number } },
}
```

- One key per player: `"u" .. userId` (live) and `"t" .. userId` or a separate store name (Studio tests).
- Values are JSON: no NaN / inf (validate numbers), no Instances, no mixed tables, string keys for dictionaries.
- Max 4 MB per value, 50 characters per key name. Long histories belong in their own keys, trimmed.
- Big numbers: doubles are exact up to 2^53; past that store a log or mantissa / exponent pair.

## Load with a session lock

```lua
-- CURRENT_VERSION, defaultData() and migrate() are defined by your save module (migrate: see Migrations below)
local DataStoreService = game:GetService("DataStoreService")
local RunService = game:GetService("RunService")
local store = DataStoreService:GetDataStore("PlayerSave_v1")
local STALE = 5 * 60 -- a lock older than this is treated as abandoned (server crashed)
local JOB = (game.JobId ~= "" and game.JobId) or "studio"
local function keyFor(userId: number): string
	return (RunService:IsStudio() and "t" or "u") .. userId
end

local function load(userId: number): Save?
	for attempt = 1, 6 do
		local ok, result = pcall(function()
			return store:UpdateAsync(keyFor(userId), function(old: Save?)
				old = old or { v = CURRENT_VERSION, data = defaultData() }
				local lock = old.lock
				if lock and lock.job ~= JOB and os.time() - lock.at < STALE then
					return nil -- another server still holds it: cancel this write
				end
				old.lock = { job = JOB, at = os.time() }
				return old
			end)
		end)
		if ok and result and result.lock and result.lock.job == JOB then
			return migrate(result) -- forward-only migrations, fills new defaults
		end
		task.wait(math.min(2 ^ attempt, 15)) -- locked elsewhere or a DataStore error: wait and retry
	end
	return nil -- could not load: do NOT play this session with saveable defaults
end
```

Show the player something honest while waiting ("FINISHING YOUR LAST SAVE...") instead of a frozen screen.

## Save and release

```lua
local function save(userId: number, data, release: boolean): boolean
	local ok = pcall(function()
		store:UpdateAsync(keyFor(userId), function(old: Save?)
			if not old or not old.lock or old.lock.job ~= JOB then
				return nil -- we lost the lock: never overwrite another server's data
			end
			old.data = data
			old.v = CURRENT_VERSION
			old.lock = if release then nil else { job = JOB, at = os.time() }
			return old
		end)
	end)
	return ok
end
```

- Autosave every 60-120 s (refreshes the lock), on leave (`release = true`) and in `game:BindToClose` (save every
  player in parallel with `task.spawn`, then wait; BindToClose has about 30 seconds).
- Don't save on every change; mark dirty and let the autosave pick it up. Save at once after a purchase (see
  `roblox-monetization`).
- Sanity guard before writing: refuse a save that looks like a reset (cash went from a huge value to the starting
  value, items emptied) unless a reset was requested. Log it.

## Testing saves in Studio

- Turn on "Enable Studio Access to API Services" only to test real DataStore behaviour, and point Studio at the test
  key (`t<userId>`) or a test store name.
- **Mock store:** an in-memory object with the same `GetAsync / UpdateAsync / SetAsync / RemoveAsync` interface.
  Arm it as the very first step of any test that changes data. Note that the join itself may already have taken the
  session lock on the test key before the mock was armed; report "no data fields written, join lock only" rather
  than "nothing written".
- **Shared test keys clobber each other.** If several people or agents test with the same account, they share one
  test key. Agree who holds it (a log line), back it up before staging state, and restore your own backup only.
- Reset a test save through an admin command that works on the test key only.

## Migrations

```lua
local MIGRATIONS = {
	[1] = function(s) s.data.items = s.data.items or {} end,          -- v1 -> v2
	[2] = function(s) s.data.receipts = s.data.receipts or {} end,    -- v2 -> v3
}
function migrate(s: Save): Save
	while (s.v or 1) < CURRENT_VERSION do
		MIGRATIONS[s.v or 1](s)
		s.v = (s.v or 1) + 1
	end
	return reconcile(s, defaultData()) -- add missing fields, never remove unknown ones
end
```

- Never rename a store or key prefix to "start fresh": that is a wipe.
- Old servers keep running old code after a publish. Saves written by new code must still load in old code (or
  migrate servers after publishing; see `roblox-publishing-release`).

## Leaderboards (OrderedDataStore)

- Values are integers. For huge numbers store a scaled log (`math.floor(math.log10(x) * 1e6)`) and convert back
  for display.
- Write only when the value changed, at most every minute or two per player. Read the top page
  (`GetSortedAsync(false, 100)`) once a minute per server and cache it; never per player per frame.
- Weekly / seasonal boards: a new store or key per period id (`"Weekly_" .. weekId`), so a reset is just a new key.
  See `roblox-liveops-events`.

## MemoryStore

For short-lived cross-server state (matchmaking queues, live events, server lists, short locks). Every entry has an
expiration; it is not a save. Plan for it to be empty after an outage.

## Shared data across places

All places in one experience can read the same DataStores. Decide which fields are shared (cash, codes redeemed,
settings) and which are per place, and make every place write only its own fields through UpdateAsync merges.

## Restores and support

- DataStores keep versions (`ListVersionsAsync`, `GetVersionAsync`) for a limited time: the restore path for a bad
  save. Open Cloud DataStores APIs can read them from outside the game.
- Before any manual edit or restore: back up the current value, change one key, read it back, record what you did.
- Honour data deletion (right to erasure) requests by removing that user's keys.

## Checklist

- [ ] UpdateAsync only; session lock with stale timeout; lock checked on every save
- [ ] Failed load = no saving that session; reset-looking saves refused
- [ ] Autosave + leave + BindToClose; purchases saved immediately
- [ ] Studio writes only test keys or a mock store; shared test keys coordinated
- [ ] Version field and forward migrations; unknown fields kept
- [ ] Numbers validated (no NaN / inf), values far under 4 MB
- [ ] Leaderboards cached, written on change, period keys for resets
- [ ] Budgets respected; retries with backoff
