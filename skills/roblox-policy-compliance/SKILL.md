---
name: roblox-policy-compliance
description: Keeping a Roblox game within Roblox's rules and safe for a young audience - text filtering, PolicyService checks (paid random items, ads, trading, user content sharing), no off-platform links or rewards, honest like / favourite asks, paid random item odds, gambling framing, real brands and music rights, maturity questionnaire, and player privacy. Use when adding player-entered text, random paid rewards, social or community features, ads, trading, external references, branded content, or when preparing a game for public launch or review.
---

# Policy and compliance

Roblox enforces its rules on the account and the game, not on the code. Build features so they can't break the
rules on any player's screen, in any region, at any age.

## Player text

- Text a player types that others can see (names for pets / plots / clans, signs, messages, gift notes) is filtered
  on the server before anyone else sees it:
  ```lua
  local TextService = game:GetService("TextService")
  local function filterForEveryone(text: string, fromUserId: number): string?
  	local ok, result = pcall(function()
  		return TextService:FilterStringAsync(text, fromUserId):GetNonChatStringForBroadcastAsync()
  	end)
  	return if ok then result else nil -- on failure show nothing, never the raw text
  end
  ```
  For text shown to one specific player, use `GetNonChatStringForUserAsync(toUserId)`.
- Re-filter stored text when showing it later in a new context (filters change).
- Limit length; don't let players put text on images or decals you then upload.

## PolicyService

`PolicyService:GetPolicyInfoForPlayerAsync(player)` (server or local player, in `pcall`, cached per session):

| Field | Needed when | Do |
|---|---|---|
| `ArePaidRandomItemsRestricted` | the game sells random rewards for Robux (or Robux-bought currency) | hide / disable paid boxes, spins, crates for that player |
| `IsPaidItemTradingAllowed` | players trade items bought with Robux or premium currency | disable trading of paid items |
| `AreAdsAllowed` | immersive ads | don't show them when false |
| `IsContentSharingAllowed` | players share screenshots, videos, images, posts | disable sharing features |
| `IsEligibleToPurchaseSubscription` | subscriptions | hide subscription offers |
| `IsSubjectToChinaPolicies` | the game is available in China | apply the required changes |

`AllowedExternalLinkReferences` is a legacy field that always returns an empty list: no external references.

## Off-platform: never direct players away from Roblox

- No links, handles, QR codes, community names or logos (Discord, YouTube, TikTok, socials) in game text, signs,
  images, thumbnails, videos or item descriptions.
- No in-game rewards for joining, following or posting anywhere off Roblox.
- Roblox groups and in-experience features are on-platform and fine.
- The same applies to uploads: see `roblox-upload-safety` (a scannable barcode in a trailer was enough for an
  off-platform warning).

## Likes, favourites and reviews

- Asking players to like or favourite is fine when it's honest, occasional and at a good moment.
- **Never reward** a like, favourite or vote, and never imply one (no "like for a free pet"). Rewarding votes
  manipulates the review system. Community goals that reward everyone (not the voter) are a grey area: keep them
  honest and don't tie them to the individual's vote.
- No fake counters or invented social proof.

## Paid random items and gambling

- Show odds before purchase for every paid random item; respect `ArePaidRandomItemsRestricted`.
- No gambling words or framing (bet, wager, jackpot, casino, double-or-nothing on paid value), especially for a
  young audience. Odds as "1 in N".
- No real-money value implied for items or currency.

## Monetization fairness

- Purchases are always player-initiated, the price is real, the item is exactly what is shown, timers are real, and
  closing is as easy as buying. Details: `roblox-monetization`.
- Don't remove or nerf what players paid for without notice.
- Subscriptions: state price and duration, honour benefits for the full term, same benefits on every platform.

## Intellectual property

- No real brands' logos, badges, wordmarks or trade dress; parody names and original designs (see
  `roblox-3d-modeling`).
- Music: original music you own, or Roblox's licensed audio catalog. No copyrighted tracks, no lyrics in marketing
  videos.
- Licensed models and textures: only licences that allow commercial use; keep credits.
- No other games' names, characters or art.

## Privacy and safety

- Don't ask players for personal information (real names, ages, addresses, schools, contact details, other
  accounts).
- Don't show real usernames in marketing material.
- Admin tools: actions on players (kicks, bans, data resets) are logged and limited to staff.
- Honour data deletion requests by removing that player's saved data.

## Launch requirements

- Complete the Maturity & Compliance questionnaire honestly; content labels follow from it. Update it when content
  changes (new violence, social features, paid random items).
- Description and thumbnails describe the real game (no misleading claims).
- Age-specific features (rewarded video ads, some social features) follow Roblox's current eligibility rules: check
  the docs for the feature before launch.

## Checklist

- [ ] All player-visible player text filtered server-side; failure shows nothing
- [ ] PolicyService checked for paid random items, trading, ads, sharing, subscriptions
- [ ] No off-platform links, names, logos or rewards anywhere (game, uploads, descriptions)
- [ ] Like / favourite asks honest and unrewarded
- [ ] Odds shown; no gambling framing; purchases fair and player-initiated
- [ ] No real brands, unlicensed music or other games' IP
- [ ] No personal data collected; questionnaire up to date
