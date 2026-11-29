---
name: roblox-playtest-qa
description: Playtesting and QA for Roblox games - kid-style exploratory testing, device matrix runs, first-time-user (FTUE) checks, multiplayer and purchase-flow tests, regression passes and bug reports. Use when asked to QA, playtest, smoke-test before a publish, test a new feature, or find out why players get stuck - test data hygiene (test keys, mock stores, never real saves), severity levels, Studio vs live differences, and a report format the team can act on.
---

# Playtest and QA

Test like the players you have: a young player on a small phone who skips all text, taps everything twice and
leaves the moment they are bored.

## Before you start

- **Test data:** Studio playtests use a test key or a mock store, never a real player's save. Arm the mock store as
  the first step of any test that changes data. If the test account's key is shared with others, check the team log
  for who holds it, back it up before staging state, and restore only your own backup.
- **Know the build:** which scripts / hashes are in the place you test, and whether the place matches the source of
  truth. A QA pass on a stale place is wasted.
- **Read-only unless told otherwise:** QA reports; a fixer fixes. Don't edit scripts you don't own.

## Kid-style exploratory pass

- Skip every dialog and tutorial text; does the game still tell you what to do (arrows, highlights, one-word labels)?
- Tap everything, fast, twice. Spam buy / claim / open buttons. Open two menus at once.
- Walk away mid-flow: close a menu during an animation, die during a purchase prompt, leave during a reward reveal.
- Try to get stuck: walk off the map, into walls, onto roofs; reset the character in odd states.
- Rejoin right after earning or buying something: is it still there?
- Read every text as an 8-year-old would: unclear words, jargon, tiny numbers, scary or pushy wording.

## Device matrix

Run the core flows on: small phone (iPhone SE class), notch phone, short Android (360 tall), tablet, PC small and
large window, gamepad if enabled. On each: nothing overlaps, every button is reachable and tappable, text fits.
Stop the Device Simulator's emulation at the end of each device run.

Clicking on emulated touch devices can be unreliable in automated runs: selecting the button
(`GuiService.SelectedObject = button`) and pressing Return is a dependable alternative.

## First-time user (FTUE) check

On a brand-new save (reset through the mock store / an admin reset on the test key):

1. Time from join to first meaningful action (target: seconds) and to first reward.
2. Every tutorial step completes on every device; skipping it doesn't break later goals.
3. No join popups stacking on top of the tutorial; no purchase prompts in the first minutes.
4. After the tutorial: is the next goal always visible? Where does the first long wait start?
5. Leftover state from earlier tests (an NPC, a hired worker, a flag in the save) can block a "fresh" run: clear it.

## Multiplayer, purchases, teleports

- Studio Test > Clients and Servers with 2+ players: shared spaces, ownership (plots), announcements, trading /
  gifting between players.
- Purchases: Studio test purchases are free. Test buy, cancel, buy twice quickly, a replayed receipt (no double
  grant), and leaving during a prompt.
- Teleports, live leaderboards, ads, real regional prices and cross-server messages don't work (or behave
  differently) in Studio: list them as "live-only, not tested" and test them in a live test server after publishing.

## Severity

| Level | Examples |
|---|---|
| BLOCKER | crash, softlock, lost save or purchase, can't progress, policy violation, exploit that pays out |
| MAJOR | core flow broken on one device class, wrong price / reward, unreachable or covered button |
| MINOR | clipped text, misaligned element, wrong colour or icon, confusing copy |
| POLISH | feel: easing, timing, sound, spacing |

## Bug report format

```
[MAJOR] Quest bubble covers SHOP and PETS buttons on small phones
Device: iPhone SE (Device Simulator), landscape. Save: fresh (mock store).
Steps: 1) join  2) finish tutorial  3) wait for the quest bubble
Expected: bubble sits above the button row.  Actual: bubble overlaps both buttons; taps hit the bubble.
Frequency: 5/5.  Evidence: screens/qa/quest-bubble-se.png
Suspected area: HUD layout code for the quest bubble (from reading, not confirmed).
```

One bug per entry; facts first; guesses marked as guesses.

## Regression pass

After fixes land: re-run every reported bug's steps on the same devices, then a short smoke test of the core loop to
catch new breakage. Report fixed / still broken / new.

## Automated tests

- Pure logic (economy math, odds tables, config validation, save migrations) belongs in unit tests that run in
  Studio or headless (Open Cloud Luau execution). Assert config invariants: every item has a price, an icon and a
  template; odds sum to 1; no product id is 0 on live.
- Keep a pre-publish smoke script that checks the place: scripts match source, no leftover attributes, console clean.

## Checklist

- [ ] Test key / mock store armed first; shared keys coordinated; no real saves touched
- [ ] Kid-style pass done (skip, spam, walk away, rejoin)
- [ ] Device matrix run with screenshots
- [ ] FTUE on a truly fresh save
- [ ] Multiplayer and purchase edge cases; live-only items listed
- [ ] Bugs reported with severity, steps, device, evidence; regression pass after fixes
