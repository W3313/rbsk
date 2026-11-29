---
name: roblox-luau-scripting
description: Writing and reviewing Roblox Luau game code. Use when creating or changing Scripts, LocalScripts or ModuleScripts, RemoteEvents / RemoteFunctions, game systems or admin tools - server authority, remote validation and rate limits, never trusting the client, ModuleScript structure, big-script limits (200k Source cap, 200 locals), typed Luau, pcall and retries around every Async call, cleanup of connections, text filtering, and Studio-only switches that default to live behaviour.
---

# Luau scripting for Roblox games

The server owns the truth. The client draws, animates and asks. Every request from a client is a suggestion from a
possibly hostile program.

## Where code lives

| Location | What goes there |
|---|---|
| `ServerScriptService` | server Scripts (entry points) |
| `ServerStorage` | server-only ModuleScripts, templates, secrets-adjacent config (unreleased codes, admin lists) |
| `ReplicatedStorage` | shared ModuleScripts (config the client may see), remotes, client-cloned templates |
| `StarterPlayerScripts` | client LocalScripts (HUD, input, camera) |
| `ReplicatedFirst` | loading screen only (runs before the rest replicates) |

Anything in `ReplicatedStorage`, `Workspace` or client scripts can be read by exploiters. Keep unreleased codes,
admin lists, drop tables you don't want leaked and server logic in `ServerScriptService` / `ServerStorage`.

## Server authority

- The client sends **intent**: `Buy:FireServer("ItemId")`. The server looks up the price, checks the balance and
  distance, applies the change and replicates the result. Never accept amounts, prices, rewards, positions of
  pickups or "I won" from a client.
- Validate every argument: type, range, known id, ownership, cooldown, distance (for proximity actions), state
  (is the player in the right mode?).
- Rate-limit every remote per player. Drop excess silently; log repeat offenders.
- Never call `RemoteFunction:InvokeClient` from the server (a client can hang it forever). Client -> server
  RemoteFunctions are fine; wrap the client call in `pcall`.
- `UnreliableRemoteEvent` for cosmetic, high-frequency updates that may drop.

```lua
--!strict
-- ServerScriptService/Remotes.server.lua: one validated, rate-limited entry point per remote
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shop = require(game:GetService("ServerStorage"):WaitForChild("Shop"))

local BuyRemote = Instance.new("RemoteEvent")
BuyRemote.Name = "Buy"
BuyRemote.Parent = ReplicatedStorage:WaitForChild("Remotes")

local lastCall: { [Player]: number } = {}
local MIN_GAP = 0.25 -- seconds between calls per player

BuyRemote.OnServerEvent:Connect(function(player: Player, itemId: unknown)
	local now = os.clock()
	if now - (lastCall[player] or 0) < MIN_GAP then return end
	lastCall[player] = now
	if typeof(itemId) ~= "string" or #itemId > 40 then return end
	local item = Shop.items[itemId]
	if not item then return end
	Shop.tryBuy(player, item) -- checks balance, ownership, distance; server decides
end)

Players.PlayerRemoving:Connect(function(player) lastCall[player] = nil end)
```

Exploiters also control their own character physics (network ownership): validate speed / teleports for anything
that pays out, and keep pickups and hit checks on the server.

## Module structure

- One responsibility per ModuleScript; it returns a table. A `Config` module holds tunables (prices, odds, timings) so
  balance changes are data, not code.
- No yielding at require time in shared modules (no `WaitForChild` without a timeout at the top of a module that
  many scripts require).
- Avoid circular requires: pass dependencies in (`Gifts.init(context)`) instead of requiring each other.
- Handle players who joined before your `PlayerAdded` connection:
  ```lua
  for _, p in Players:GetPlayers() do task.spawn(onPlayer, p) end
  Players.PlayerAdded:Connect(onPlayer)
  ```

## Size limits (plan for them early)

- Setting `Script.Source` from Lua (plugins, command bar, MCP tools) is capped at **200,000 characters**.
  `ScriptEditorService:UpdateSourceAsync` can still write larger scripts, but tooling gets fragile. Keep scripts well
  under 100K characters; when one grows past that, put new code in new modules instead of growing it.
- A Luau function can hold about **200 local variables** ("Out of local registers" past that). Huge scripts that
  declare everything at the top hit this. Group related values in tables.
- Very long `if / elseif` chains of item ids belong in data tables.

## Types and style

- `--!strict` in new modules; `export type` for shared shapes (`PlayerData`, `ItemDef`).
- `task.wait`, `task.spawn`, `task.defer`, `task.delay` only (not `wait`, `spawn`, `delay`).
- Attributes (`SetAttribute`) for simple replicated flags; Value objects only when you need `.Changed` on old code.
- Name things for what they are; comment the why (and the owner's request, when a rule came from them).

## Errors and retries

Wrap every call that touches the network in `pcall`: DataStores, MarketplaceService, BadgeService, TeleportService,
MessagingService, HttpService, `GetProductInfoAsync`, `UserOwnsGamePassAsync`, friends / group lookups.

```lua
local function retry<T>(tries: number, fn: () -> T): (boolean, T | string)
	local lastErr
	for i = 1, tries do
		local ok, res = pcall(fn)
		if ok then return true, res end
		lastErr = res
		task.wait(math.min(2 ^ i, 16) + math.random()) -- backoff with jitter
	end
	return false, tostring(lastErr)
end
```

Failure must leave the game in a safe state: no grant without a save, no save of defaults over real data, a visible
message to the player when something they paid for is delayed.

## Cleanup and leaks

- Disconnect connections you no longer need; `Destroy()` instances you made; clear per-player tables on
  `PlayerRemoving`.
- Don't connect inside loops or on every open of a menu without disconnecting.
- Threads started by a temporary script die with it: don't destroy a helper script while its work is still running.

## Text and safety

- Any text one player types that other players can see (pet names, signs, messages) must be filtered:
  `TextService:FilterStringAsync(text, fromUserId)` then `GetNonChatStringForBroadcastAsync()` (or
  `GetNonChatStringForUserAsync(toUserId)`), inside `pcall`. Show nothing if filtering fails.
- No references to off-platform sites or communities in game text. (`PolicyService`'s `AllowedExternalLinkReferences`
  is a legacy field that always returns an empty list: treat external references as not allowed. See
  `roblox-policy-compliance`.)

## Studio vs live switches

- Test switches (workspace attributes, `RunService:IsStudio()` branches) must **default to the live behaviour when
  unset**. Studio should show what live shows; a switch may force something on or off for a test only.
- Platform limits are fine (no teleports, ads or live leaderboards in Studio), but say so in reports.
- Remove temporary test hooks before publishing, or make them inert on live servers.

## Review checklist

- [ ] No client-supplied amounts, prices, rewards or results trusted
- [ ] Every remote: type / range / ownership / distance checks and a per-player rate limit
- [ ] Every Async call in `pcall`, with retries where a retry is safe
- [ ] Players already present handled; per-player state cleared on leave
- [ ] Scripts far from the 200K Source cap; no function near 200 locals
- [ ] `--!strict` and types in new modules; `task.*` only
- [ ] Player text filtered before others see it
- [ ] Test switches default to live; no debug prints or test hooks left
