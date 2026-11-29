---
name: roblox-economy-balancing
description: Balancing Roblox simulator, tycoon and incremental economies. Use when setting or changing prices, income rates, upgrade costs, multipliers, rebirth / prestige, offline or idle income, drop odds, reward sizes, or when players progress too fast or stall - pacing targets, price ladders, multiplier stacking, offline income caps, big-number precision, simulating progression before shipping, and checking changes against analytics.
---

# Economy balancing

Balance is pacing: how long until the next thing a player wants. Model it, simulate it, ship it, then check it
against real data.

## Pacing targets (typical simulator / tycoon)

| Phase | Wait between goals |
|---|---|
| First minute | 5-20 s per goal (a reward almost every action) |
| First 10 minutes | 30 s - 2 min |
| First hour | 2-5 min |
| Day 1-7 | 5-15 min, plus daily / session goals |
| Endgame | longer waits, but always a visible next goal |

A wait much longer than the player's session length is a wall; a wall right after the tutorial is where new players
leave. Always show the next goal and progress towards it.

## Price ladders

- Tier prices grow geometrically (each tier about 2.5x - 5x the last), and income per tier grows a bit slower, so
  each tier takes a little longer to afford.
- Write prices and rates in one `Config` module (data, not code).
- Round displayed prices to readable numbers (50, 250, 1K, 25K, 600K, 15M) after computing the curve.
- Check the **time** to afford each tier at the income the player will have then, not the price alone.

## Multipliers

- List every source (passes, boosts, rebirths, pets, events, upgrades) and write whether each **adds** or
  **multiplies**. Additive within a category, multiplicative across categories is a common, controllable scheme.
- Multiplication compounds fast: 2x pass x 2x boost x 1.5x event x 3x rebirth = 18x. Decide caps, or use "higher of"
  for overlapping same-kind boosts.
- A paid multiplier should speed progress up, not be required to progress. Simulate with and without it.
- Rebirth / prestige: the reset should be worth it within one or two sessions (the new multiplier recovers the lost
  progress quickly), and each rebirth costs more than the last.

## Idle and offline income

- Compute offline earnings on the server from `os.time()` saved at the last save; never trust client time.
- Cap the hours (for example 4-8 h) and pay a fraction of active income (for example 50%); clamp negative or absurd
  gaps.
- Show it on return ("You earned $X while away") with a claim button; tell players the rule up front.

## Odds and drops

- Express odds as "1 in N"; roll on the server with `Random.new()`; record what dropped.
- Expected value per box / spin: sum(value x probability). Check it against price.
- Pity rules (guaranteed rare after N tries) make streaks of bad luck bounded; store the counter in the save.
- A new player's first random reward can be biased towards something exciting, if the odds you display allow it
  honestly (e.g. a first-box rule shown in the odds).

## Big numbers

- Lua numbers are doubles: exact integers to 2^53 (about 9e15), and they go up to about 1.8e308.
- Format with suffixes (K, M, B, T, Qa, Qi, Sx, Sp, Oc, No, Dc, ...) and 3 significant digits.
- `AnalyticsService` economy values are 32-bit floats: skip or clamp values past about 3.4e38 (non-finite values
  error).
- OrderedDataStore needs integers: store a scaled log for huge values.

## Simulate before shipping

A greedy simulation catches most pacing mistakes. Write it in Python (or Luau reading the same Config):

```python
# Greedy sim: each second, earn income; buy the cheapest affordable upgrade. Prints time to each milestone.
tiers = [  # (name, cost, income_per_sec_added)
    ("Desk", 0, 1), ("Shack", 50, 3), ("Trailer", 2_500, 25), ("House", 60_000, 300), ("Villa", 1_500_000, 4_000),
]
mult = 1.0          # try 2.0 for a 2x pass
cash, income, t, owned = 0.0, 0.0, 0, set()
while len(owned) < len(tiers) and t < 60 * 60 * 24:
    for name, cost, inc in tiers:
        if name not in owned and cash >= cost:
            cash -= cost; income += inc; owned.add(name)
            print(f"{t//60:>4} min {t%60:02d} s  bought {name}")
    cash += income * mult
    t += 1
```

- Run it for each variant (no pass, with pass, with boosts) and compare milestone times with the pacing table.
- For random systems, run Monte Carlo (10,000 runs) and look at the median and the unlucky 10th percentile.
- Keep the sim next to the Config and rerun it on every balance change.

## After shipping: check real data

- Funnel drop-offs (see `roblox-analytics-funnels`) show where waits are too long.
- Compare time-to-milestone from analytics with the sim; fix the sim's assumptions where they differ.
- Change values, not systems, and only what the data points at. Existing prices and numbers players already know
  change only with the owner's say-so.

## Checklist

- [ ] Prices and rates in one Config; displayed prices rounded
- [ ] Stacking rules written (add vs multiply, caps, higher-of)
- [ ] Offline income server-timed, capped, explained
- [ ] Odds as "1 in N", server-rolled, EV checked, pity stored
- [ ] Big numbers formatted; analytics and ordered-store limits handled
- [ ] Greedy sim (and Monte Carlo for randomness) run for each variant; milestones within pacing targets
- [ ] Post-launch funnel check planned
