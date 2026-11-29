---
name: roblox-analytics-funnels
description: Roblox analytics with AnalyticsService and Creator Hub - onboarding, progression, shop and time-based funnels, economy events, custom events, and reading retention, playtime, conversion and drop-off data. Use when adding analytics to a game, designing funnels for milestones, investigating why players leave or don't buy, or turning Creator Hub numbers into ranked fixes - step rules that keep funnels valid, event limits, 32-bit float limits, and small-sample traps.
---

# Analytics and funnels

Decide the question first, then log the minimum that answers it. Funnels are permanent: get the steps right before
shipping.

## The API (server-side, `AnalyticsService`)

| Method | Use |
|---|---|
| `LogOnboardingFunnelStepEvent(player, step, stepName)` | the first-session funnel (new players only) |
| `LogFunnelStepEvent(player, funnelName, funnelSessionId, step, stepName)` | any other funnel; the session id groups one attempt (e.g. one shop visit, or `userId .. "-progression"` for a lifetime funnel) |
| `LogProgressionEvent` / `...StartEvent` / `...CompleteEvent` / `...FailEvent` | levels, stages, worlds |
| `LogEconomyEvent(player, flowType, currency, amount, endingBalance, transactionType, itemSku)` | every source and sink of each currency |
| `LogCustomEvent(player, eventName, value, customFields)` | anything else (offers shown, settings toggled, session end) |

Roblox caps how many funnels and custom event names you can use, and how many distinct custom-field values it keeps:
use a small, fixed vocabulary.

## Funnel rules

1. **Each step logs once per player** (per funnel session). Record logged steps in the save (`data.an.onboarding = 5`).
2. **Steps log in order.** If a later milestone happens first, hold it until the earlier steps are logged (Roblox
   treats skipped steps as completed, which corrupts the drop-off picture).
3. **Never renumber or rename steps** after launch. New milestones go at the end.
4. One funnel per question. Ten clean funnels beat one giant one.
5. Older saves can back-fill lifetime funnels on join (log steps they already passed, in order).

## Funnels most games need

| Funnel | Steps (example) | Question it answers |
|---|---|---|
| Onboarding (first session) | Joined -> first action -> first reward -> opened main menu -> first upgrade -> first big unlock -> first daily claim | where new players quit in the first minutes |
| First hour (time) | Joined, 5 min, 10 min, ... 60 min (from saved playtime) | when sessions end |
| Progression (lifetime) | each major tier / world / rebirth | where long-term players stall |
| Tutorial | each tutorial step, plus a skip event | whether the tutorial helps or blocks |
| Shop (per visit) | Opened shop -> prompt shown -> purchased | whether offers convert |

## Events worth adding

- `OfferShown` (which surface), `OfferPrompt` (bought / closed), `FirstPurchase`.
- `SessionEnd` (minutes played, where the player was: menu / walking / idle).
- `LoadTime` (seconds, device class), `JoinRefused` (why).
- Settings toggles (low performance mode, music off).
- Social asks: like / favourite prompt shown and result (never reward the action itself).

## Limits and traps

- Economy amounts are **32-bit floats**: values past about 3.4e38 are not finite and error. Skip or clamp huge
  values (idle games reach them).
- Calls made in Studio aren't reported: add a debug switch (unset on live) that prints each call so you can test the
  logic.
- Reporting lags; the most recent day is often incomplete. Compare full days.
- Tiny samples lie: a "93rd percentile D7" computed from a handful of testers is noise. Check the user count behind
  every percentage.
- Test players, admins and the owner inflate numbers: exclude them where possible.

## Reading Creator Hub

| Metric | What it tells you |
|---|---|
| D1 / D7 retention | whether the first session creates a reason to come back |
| Average playtime, minute-5 survival | whether the first minutes hook |
| First-play bounce (under a minute) | loading time, first impression, confusing start |
| Home recommendation impressions / play-through | thumbnail + first minute quality; recommendation exposure follows early retention |
| Payer conversion, revenue per payer | offer fit and placement |
| Crash rate, out-of-memory exits by device | performance (see `roblox-performance`) |
| Like ratio and vote count | sentiment; ask honestly at a high point, never reward votes |

## From numbers to fixes

1. Find the biggest drop in the funnel that matters most (usually onboarding or the first hour).
2. Watch that moment in a playtest as a new player on a phone. Form one hypothesis.
3. Fix the smallest thing that tests it; ship it with an event that measures it.
4. Compare the same funnel over the same weekdays before and after.
5. Rank findings by players affected x size of drop x effort, and write them up with the numbers and the source page.

## Checklist

- [ ] Each funnel answers one written question
- [ ] Steps logged once, in order, stored in the save; names / numbers frozen
- [ ] Economy events for every source and sink; float guard for huge values
- [ ] Small fixed vocabulary for custom events and fields
- [ ] Debug print switch for Studio (unset on live)
- [ ] Before / after comparison planned for every fix
