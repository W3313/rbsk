---
name: roblox-agent-team-workflow
description: Coordinating several AI agent sessions (or people) working on one Roblox game at the same time. Use when splitting work across sessions, writing a brief for a worker or specialist, handing work over, sharing Studio windows or test accounts, or managing a lead / manager session - one writer per file, an append-only coordination log, briefs that quote the owner verbatim, specialist roles fitted to the task, standing rules carried into every brief, hand-over notes, and leaving publishing and money decisions to the owner.
---

# Running a multi-agent Roblox team

Parallel sessions multiply output and multiply collisions. These rules keep many agents (and the humans around them)
from overwriting each other's work, drifting from the owner's decisions, or doing things only the owner should do.

## Roles

- **Owner:** decides scope, approves anything public or paid (publishing, sales, prices, uploads, messages to
  players, server restarts), holds all credentials.
- **Lead / manager session:** turns the owner's requests into briefs, starts and reviews workers, keeps the log and
  the rules, saves places, publishes only on the owner's go.
- **Workers:** one task each, briefed as a specialist for that task, report back with evidence.

## Specialists, not generalists

Start a fresh session for each new piece of work, briefed as the professional that task needs. Quality is
noticeably better than handing everything to one long-running generalist.

| Task | Brief as |
|---|---|
| a model (vehicle, building, prop) | a 3D environment / prop artist |
| an animated reveal, coin flip, camera move | a game animator |
| HUD, shop cards, popups | a mobile game UI designer |
| prices, passes, offers | an F2P monetization designer (honest, kid-safe) |
| load time, memory, fps | a performance engineer |
| balance, reward curves | an economy designer |
| QA sweeps | a QA lead (kid-style testing) |
| sounds, music | a game sound designer |
| trailers | a trailer editor (with the upload-safety rules) |

## A good brief

1. **Role and bar:** "You are a professional mobile game UI designer. The bar: clear hierarchy, 44 pt tap targets,
   nothing overlapping on a small phone."
2. **The owner's words, verbatim** (and screenshots described in words). Don't paraphrase a decision.
3. **Where it lives:** files, paths, current hashes, what it must plug into.
4. **Hard limits:** add on, don't change what exists; test key / mock store only; no publish, no restarts, no
   purchases, no uploads without the owner; never insert_asset for scripts; key hygiene; kid audience and fairness;
   performance budget.
5. **Ownership:** which files it may edit; which files other sessions hold right now.
6. **Deliverables:** a preview first (stills on PC and a phone, a clip for motion), then integration after review.
   Report hashes, ids, numbers and what was not verified.
7. **Efficiency:** one strong version, not many variants, unless the owner asked for options.

## One writer per file

- Exactly one session edits a given script / model folder / doc at a time.
- Claim it in the log before editing; free it with the new hash when done.
- Base every change on the latest hash. If the hash isn't what you expected, stop and find out who changed it.
- Large shared files (logs) are append-only (see below). Never read a whole shared file and write it back.

## The coordination log (append-only)

One shared text file records holders, frees, publishes and test-account use:

```
2026-05-01 14:02 HOLDER   ui-shop     ShopClient, ShopConfig (base hashes ...)
2026-05-01 14:05 HOLDER   qa-kid      test account save (mock store armed), lobby window Play
2026-05-01 14:40 FREE     ui-shop     ShopClient now <len/hash>, ShopConfig now <len/hash> (read back in all windows)
2026-05-01 15:10 PUBLISHED lead       world2, lobby (all scripts = src)
```

- Append with `>>` or an append API only; read with `tail`. A read-modify-write by one session while another appends
  loses lines (a shared log has been cut to a fraction of its length that way).
- Holder changes are new lines; old lines are never edited.

## Shared resources

- **Studio windows:** one agent drives a window's Play session at a time; say so in the log.
- **Test accounts:** all Studio tests by one account share one test save. Log who holds it; back up before staging
  state; restore only your own backup; arm the mock store first.
- **Credentials:** never read, print or paste secret files; never ask the owner to paste a secret into chat. Agents
  never type passwords or 2FA codes; sign-ins are the owner's.

## Standing rules travel with every brief

Keep the owner's standing rules in one file and copy the relevant ones into every brief, for example:
- add on, don't change what exists (changes need the owner's words);
- Studio shows what live shows (test switches default to live);
- flat, face-on UI art at rest;
- check every upload for codes, links and logos;
- original music only; no off-platform mentions or rewards;
- publishing, sales, public pages and money are the owner's call.

When the owner corrects something, add it to the rules file the same day.

## Hand-over notes

When a session finishes or stops, it leaves a short note where the team can find it:
- what was built and where (files, hashes, ids), and whether it is saved / published;
- what was verified and what was not;
- what is waiting on the owner (decisions, approvals);
- traps found (tool quirks, test-data gotchas) for the next session;
- which files it held and that they are now free.

## The lead's review before anything ships

- Check the actual result (diff, hashes, screenshots), not only the worker's summary.
- Confirm files are freed and places match the source of truth.
- Bundle the owner's decisions into one clear question each.
- Publish only on the owner's go, then log it.

## Checklist

- [ ] Fresh specialist session per new task, with role, verbatim request, location, limits, ownership, deliverables
- [ ] Files claimed and freed in the append-only log; changes based on the latest hash
- [ ] Shared windows and test accounts coordinated through the log
- [ ] Standing rules copied into briefs; corrections added to the rules file
- [ ] Hand-over note left; lead verified results before reporting or publishing
