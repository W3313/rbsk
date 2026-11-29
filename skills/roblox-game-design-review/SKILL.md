---
name: roblox-game-design-review
description: Reviewing a Roblox feature, update or new game idea before building it. Use when planning a new system, world, event, shop item or update, when asked "is this a good idea", "plan this feature" or "review this design", or before starting a big build - a cohesion check against the existing game plan (add on, don't change what exists), core-loop fit, first-minute and retention impact, kid clarity, monetization fairness, performance and device cost, analytics and live-ops plans, and a one-page design template.
---

# Game design review (before building)

Most expensive mistakes are decided before the first line of code: a feature that fights the core loop, quietly
changes something players already rely on, or can't run on a phone. Review first, then build.

## Rule zero: add on, don't change what exists

- Existing names, prices, numbers, layouts and systems stay as they are. New content goes on top of them.
- Any change to something that already exists needs the owner's explicit words. Quote them in the plan.
- No refactors of working live code as a side effect of a feature. New code sits next to the old.
- If the new feature seems to need a change to an existing system, list it as an **open decision** for the owner
  instead of doing it.

## Cohesion check

Read the game's plan documents (design doc, progression, economy, rules for contributors, earlier decisions) and
answer:

- Does this fit the game's fantasy and core loop? Which loop step does it strengthen?
- Does it contradict any earlier decision, standing rule or number? List each contradiction.
- Does it duplicate an existing system (a second currency, a second daily reward)?
- What existing content does it touch, and who owns those files right now?
- What does the owner need to decide before work starts?

Bring contradictions and open decisions to the owner **before** starting the build.

## Player value

- **Clarity:** can a young player understand what it is and what to do in 5 seconds, without reading?
- **First minute:** does it help or hurt the first 60 seconds (which drive recommendations and day-1 retention)?
  Never add a popup or a prompt to the first minutes without a strong reason.
- **Goals:** does it give a visible next goal at the point where players currently stall (check funnels)?
- **Reasons to return:** daily / weekly cadence, social pull (friends, gifting, competition), collection.
- **Fairness:** free players can reach it; paid options speed up, they don't wall off. No gambling framing, honest
  odds and timers.

## Cost and risk

| Area | Questions |
|---|---|
| Performance | triangles, parts, particles, scripts per frame; does it scale with player count? Phone memory? |
| Devices | phone layout, tablet, PC, gamepad: where does its UI go without overlapping? |
| Data | new save fields, migrations, compatibility with old servers, cross-place sharing |
| Purchases | new passes / products (can't be deleted), receipt handling, off-sale until live |
| Moderation | any uploads (art, video) and what they show; text players can enter |
| Live ops | off switch, schedule, rewards paid once, what happens at the end |
| Analytics | which funnel step or event proves it worked |
| Scope | smallest version that tests the idea; what is explicitly out of scope |

## One-page design template

```
# <Feature name>
Owner's request (verbatim): "..."
Problem / goal: <what player behaviour or number should change>
Player experience: <3-6 steps, as the player sees it, on a phone>
Fits the loop at: <step>   Touches existing: <systems, files, owners>
Not changing: <existing names / prices / layouts that stay>
Open decisions for the owner: <list>
Numbers: <prices, rates, odds, durations; sim results>
Devices: <phone / tablet / PC layout notes>   Performance budget: <tris, parts, fx>
Data: <new fields, migration, old-server compatibility>
Monetization: <items, prices, off-sale plan>   Policy: <odds, text filtering, uploads>
Analytics: <funnel step / events>   Kill switch: <how to turn it off>
Out of scope: <list>
Done means: <testable outcome, devices, evidence>
```

## Review outcome

End every review with one of: **GO** (build as written), **GO WITH CHANGES** (list them), **NEEDS OWNER DECISION**
(list the questions), or **NO** (why, and what would make it a yes). Then hand the plan, not a summary, to whoever
builds it.

## Checklist

- [ ] Plan documents read; contradictions and open decisions listed
- [ ] Nothing existing changes without the owner's quoted words
- [ ] Clear in 5 seconds; first minute protected; next goal visible
- [ ] Fair for free players; honest odds, timers and prices
- [ ] Performance, devices, data, purchases, moderation, live ops and analytics covered
- [ ] Smallest testable scope and a kill switch
- [ ] Outcome stated (GO / GO WITH CHANGES / NEEDS DECISION / NO)
