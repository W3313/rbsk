---
name: roblox-monetization
description: Roblox monetization design and code - game passes, developer products, subscriptions, gifting, sales and timed deals, boosts and multipliers. Use when adding or reviewing anything sold for Robux, a shop or offer popup, ProcessReceipt or pass-ownership code, prices, discounts, starter packs, or "why didn't my purchase arrive" bugs. Covers idempotent ProcessReceipt, places that sell nothing, honest crossed-out prices, separate products for timed deals, how boosts stack (add vs multiply), regional prices, and keeping items off sale until the code ships.
---

# Monetization on Roblox

Sell things players are glad they bought, deliver every purchase exactly once, and never trick a child.

## Passes vs products vs subscriptions

| | Game pass | Developer product | Subscription |
|---|---|---|---|
| Bought | once, owned forever | any number of times | monthly |
| Check | `UserOwnsGamePassAsync` (cache per session) + `PromptGamePassPurchaseFinished` | `ProcessReceipt` callback | subscription APIs |
| Good for | permanent perks (2x income, VIP, bigger inventory) | currency, boosts, revives, consumables, gifts | ongoing perks with stated price and duration |
| Gotchas | cannot be bought for someone else | must be idempotent | honour benefits for the full term |

**Gifting:** a pass cannot be bought for another player, so each giftable item gets its own (unlisted) developer
product. The buyer's server records the gift in a separate store keyed by the recipient; the recipient's own server
claims it (never write another player's session-locked save from the buyer's server). Same price as the item, or
alts become a discount channel.

## ProcessReceipt: exactly once, never lost

Rules:
- **One** `MarketplaceService.ProcessReceipt` assignment per place. Search all scripts for it.
- Idempotent on `receipt.PurchaseId`: store granted ids in the player's save, in the **same** `UpdateAsync` as the
  grant.
- Return `PurchaseGranted` only after that save succeeded. On any failure return `NotProcessedYet`.
- Roblox retries a `NotProcessedYet` receipt only when the player joins a server again or makes another purchase.
  Receipts often fire on join before the save has loaded: wait for the profile inside the callback (it has no
  timeout) instead of deferring at once.
- **A place that sells nothing still needs a handler.** Without one, Roblox auto-acknowledges pending receipts of
  anyone who joins it, and they are lost for good (classic case: a pending receipt is acknowledged by a minigame or
  lobby place the player teleports into).

```lua
-- Profiles = your save module: isLoaded(player), and updateNow(player, fn) which runs fn inside the player's
-- session-locked UpdateAsync, saves immediately and returns true only when the save succeeded.
local MarketplaceService = game:GetService("MarketplaceService")
local Players = game:GetService("Players")

local GRANTS = { -- productId -> function(data, player) that changes the save data
	[0] = function(data) data.cash += 10000 end, -- replace 0 with the real product id
}

MarketplaceService.ProcessReceipt = function(receipt)
	local player = Players:GetPlayerByUserId(receipt.PlayerId)
	local t0 = os.clock()
	while player and player.Parent and not Profiles.isLoaded(player) and os.clock() - t0 < 120 do
		task.wait(0.25) -- receipts fire on join, usually before the save loads
	end
	if not (player and player.Parent and Profiles.isLoaded(player)) then
		return Enum.ProductPurchaseDecision.NotProcessedYet
	end
	local grant = GRANTS[receipt.ProductId]
	if not grant then
		warn("Unknown product", receipt.ProductId)
		return Enum.ProductPurchaseDecision.NotProcessedYet
	end
	-- Grant + record the PurchaseId in ONE save transaction
	local ok = Profiles.updateNow(player, function(data)
		if data.receipts[receipt.PurchaseId] then return data end -- already granted: do nothing
		grant(data, player)
		data.receipts[receipt.PurchaseId] = os.time()
		return data
	end)
	return if ok then Enum.ProductPurchaseDecision.PurchaseGranted else Enum.ProductPurchaseDecision.NotProcessedYet
end
```

- Trim old receipt ids by age, but keep at least the last few weeks.
- Apply the in-memory effect from the same data that was saved, so a crash cannot leave "saved but not shown" or the
  reverse.
- One receipt at a time per player (a queue), so two grants never race on one save.
- A purchase tied to a short window (a revive, a timed offer) must still be honoured if the window closed while the
  prompt was open: grant the item or an equal-value fallback, never nothing.

In places that sell nothing:

```lua
game:GetService("MarketplaceService").ProcessReceipt = function()
	return Enum.ProductPurchaseDecision.NotProcessedYet -- keep pending receipts for the place that grants them
end
```

## Passes in code

- Check ownership on join (`UserOwnsGamePassAsync` in `pcall`) and cache it; also grant on
  `PromptGamePassPurchaseFinished(player, id, wasPurchased)` for in-game buys.
- A pass bought on the website mid-session is seen on the next join (or re-check when the player opens the shop).
- Gifted passes live in your own save (Roblox doesn't report them as owned): merge them into the owned set on join.

## Prices: real, live, honest

- Display the price Roblox will charge: `MarketplaceService:GetProductInfoAsync(id, Enum.InfoType.Product)` (or
  `GamePass`). Regional pricing means a hard-coded "99" can be wrong for many players.
- **Crossed-out prices only if the item really sold at that price**, recently and for real. A made-up "was 999" is a
  fake reference price. Round the "% off" down.
- **Timed deals use a separate product** at the deal price (e.g. a hidden "Starter Deal" product), not a live edit of
  the main product's price. The deal window is stored per player (start time in the save) so it doesn't restart on
  rejoin, and it really ends.
- Countdowns show the real end time; no timers that reset to create urgency.

## Boosts and multipliers: decide add vs multiply

Write a stacking table before shipping any multiplier:

| Source | Example | Rule |
|---|---|---|
| Permanent pass | 2x income | multiplies base |
| Timed boost (product, reward) | 2x for 30 min | multiplies, or adds time while another boost of the same kind runs |
| Server-wide event | 2x for 10 min | higher-of with personal timed boosts, and the personal clock pauses meanwhile |
| Random global event | 1.5x for 10 min | multiplies personal boosts |

- Pure multiplication explodes fast (2 x 2 x 2 x 1.5 = 12x). Cap it or use higher-of for same-kind sources.
- When two timed boosts of one kind overlap, add the time, not the multiplier, and don't let one silently burn the
  other's minutes.
- Show the player the effective multiplier and what happens next ("5X NOW, THEN 2X").

## Launch hygiene

- **Create passes and products off sale** until the code that grants them is live. A product on sale before its
  handler ships takes Robux and gives nothing.
- Passes and products **cannot be deleted**: name them carefully, don't create throwaway test items in the live
  experience, and keep a table of every id with its purpose and state.
- Studio test purchases cost nothing; test the full flow there, including a replayed `PurchaseId`.
- The owner account may see regional prices and already own passes: test as a plain account too.

## Paid random items, kids and policy

- Paid random items (boxes, spins bought with Robux) show their odds before purchase, and are hidden or disabled
  where `PolicyService:GetPolicyInfoForPlayerAsync(player).ArePaidRandomItemsRestricted` is true.
- No gambling words (bet, wager, jackpot, casino). Odds as "1 in N".
- No "only" or "just" before a price, no "hurry", no begging, no prompts on join or on a timer, NO THANKS as easy as
  BUY.
- Never reward likes or favourites, and never give in-game rewards for joining off-platform communities.

## Analytics

- `AnalyticsService:LogEconomyEvent` for Robux-bought currency (source) and spending (sink).
- A shop funnel per shop open: Opened -> Prompt shown -> Purchased. See `roblox-analytics-funnels`.

## Checklist

- [ ] One ProcessReceipt per place, idempotent on PurchaseId, granted only after the save
- [ ] Waits for the profile on join; NotProcessedYet on every failure path
- [ ] Places that sell nothing return NotProcessedYet
- [ ] Prices read live; crossed-out prices real; % rounded down
- [ ] Timed deals are separate products with a per-player stored window
- [ ] Stacking table written; effective multiplier shown
- [ ] New items off sale until their code is published; id table updated
- [ ] Odds shown and PolicyService respected for paid random items; kid-safe copy
