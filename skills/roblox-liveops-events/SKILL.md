---
name: roblox-liveops-events
description: Live operations for Roblox games - redeem codes, timed and scheduled events, weekly / seasonal resets and leaderboard rewards, daily rewards, admin-triggered server events, and limited-time content. Use when adding or reviewing codes, a weekly reset, event schedules, reward payouts, countdown banners or admin event tools - codes with an off switch, a week id computed from the clock, rewards paid exactly once with claim locks, server-agreed schedules without messaging, and clear player-facing UI.
---

# Live ops and events

Live ops keep players coming back. They also create the most "I didn't get my reward" bugs. Make every reward
exactly-once and every schedule deterministic.

## Codes

- The code list lives **server-side only** (`ServerStorage` / a server module), so unreleased codes never reach a
  client.
- Match ignoring case and spaces; redeem once per account (store the redeem time in the save, shared across places).
- Each code: reward, optional expiry (UTC), `enabled` flag. A **global off switch** (config value or attribute)
  disables all codes instantly if one leaks or breaks.
- Rate-limit attempts (for example one per 2 s; 10 wrong in a row = 60 s lock).
- Rewards go through the same grant functions as everything else; scale them to progress (minutes of income) rather
  than flat amounts that are meaningless late game.

```lua
-- ServerScriptService: codes (server only). Profiles / RateLimit / Rewards stand for your own modules:
-- Profiles.updateNow(player, fn) runs fn inside the player's session-locked UpdateAsync and returns ok + fn's extra value.
local CODES = {
	LAUNCH = { boostSeconds = 15 * 60 },
	SUMMER = { incomeMinutes = 30, ends = DateTime.fromUniversalTime(2026, 9, 1).UnixTimestamp },
}
local CODES_ON = true -- global off switch

local function normalise(s: string): string
	return (s:upper():gsub("%s", ""))
end

local function redeem(player: Player, raw: unknown): (boolean, string)
	if not CODES_ON then return false, "Codes are paused" end
	if typeof(raw) ~= "string" or #raw > 30 then return false, "Invalid code" end
	if not RateLimit.ok(player, "code", 2) then return false, "Slow down" end
	local key = normalise(raw)
	local code = CODES[key]
	if not code then return false, "Invalid code" end
	if code.ends and os.time() > code.ends then return false, "Expired" end
	local ok, already = Profiles.updateNow(player, function(data)
		if data.codes[key] then return data, true end
		data.codes[key] = os.time()
		Rewards.apply(data, code)
		return data, false
	end)
	if not ok then return false, "Try again in a moment" end
	return not already, if already then "Already redeemed" else "Redeemed!"
end
```

## Time and schedules

- Use server time (`os.time()`, `DateTime.now()`), in **UTC**. Daylight saving makes local-time math break twice a
  year; convert to local time only for display.
- **Week id** from the clock (weeks starting Monday 00:00 UTC; the Unix epoch was a Thursday):
  ```lua
  local WEEK = 7 * 24 * 3600
  local MONDAY_OFFSET = 4 * 24 * 3600 -- 1970-01-01 was a Thursday; shift so weeks start on Monday
  local function weekId(t: number): number
  	return (t - MONDAY_OFFSET) // WEEK
  end
  local function weekEndsAt(t: number): number
  	return (weekId(t) + 1) * WEEK + MONDAY_OFFSET
  end
  ```
  For a reset at a local time (e.g. Monday 00:00 in a US time zone), add that zone's offset and decide what happens
  across daylight-saving changes.
- **Deterministic random events**: seed a roll by the time slot so every server in every place agrees without
  messaging:
  ```lua
  local SLOT = 15 * 60
  local function surgeActive(t: number): boolean
  	local slot = t // SLOT
  	return Random.new(slot * 7919 + 104729):NextNumber() < 0.10 -- 10% of slots
  end
  ```
- **Admin-triggered events** across servers: MessagingService is fire-and-forget and servers started later miss it.
  Also store the event (kind, end time) in a DataStore or MemoryStore that new servers read on start.

## Rewards paid exactly once

- Every reward has a claim record in the receiving player's save (`claimed[weekId] = true`, `codes[KEY] = time`),
  written in the **same** UpdateAsync as the reward.
- Leaderboard payouts: each player's **own** server pays them on join (or when the period ends while they are
  online), reading the final standings of the previous period. Never have one server write other players'
  session-locked saves.
- Snapshot final standings at the reset (read the top N once, store them under the period id) so late readers see
  the same result.
- Decide edge rules before launch: ties, players who reached a rank and then reset, the very first reset (pay
  all-time leaders or not), what happens if an item reward is already owned (give an equal fallback).

## Timed content and daily rewards

- Start / end times in config, in UTC; the client shows a countdown computed from server time sent to it.
- Daily rewards: day index from the server clock; a streak breaks after a missed day (or allow one grace day);
  claiming twice in one day is impossible by the claim record.
- Test with a clock override that only exists in Studio and is unset (live clock) by default.

## Player-facing UI

- A banner that says what is happening, what you get and when it ends: "CASH SURGE 1.5X MONEY - 9:59".
- Countdowns in a readable form ("2D 4H", "9:59") from the real end time.
- Results that explain themselves: "You finished #3 this week: here is your reward" (not just items appearing).
- No fake urgency: timers are real and identical on every visit.

## Admin tools

- Admin check on the server (user id list or group rank), never on the client.
- A confirmation step for anything that affects all servers or money; log who did what and when.
- Scope choice: this server vs all servers.

## Checklist

- [ ] Codes server-only, case / space-insensitive, once per account, expiry, global off switch, rate limit
- [ ] All schedules in UTC from server time; week id from the clock
- [ ] Random events seeded by time slot (servers agree); admin events persisted for new servers
- [ ] Every reward has a claim record in the same save transaction; own server pays its own player
- [ ] Edge rules decided (ties, first reset, already-owned rewards)
- [ ] Clear banners and countdowns; Studio clock override defaults to live
