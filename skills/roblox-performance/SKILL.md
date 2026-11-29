---
name: roblox-performance
description: Roblox client and server performance - FPS, memory, load time, crashes and lag, especially on phones. Use when a game stutters, loads slowly, crashes on mobile (out-of-memory), when adding heavy content (many models, particles, lights, vehicles), or when building a low-performance / low-graphics mode - measuring with the MicroProfiler, Developer Console and Creator Hub, budgets for triangles, draw calls, particles and lights, StreamingEnabled, and per-frame script cost.
---

# Performance

Measure first, change one thing, measure again. Phones decide: most players are on mid or low-end phones, and their
crashes are mostly out-of-memory exits.

## Measure

| Tool | Use it for |
|---|---|
| Developer Console (F9, also in live games) | client and server memory by category, network, script errors, server stats |
| MicroProfiler (Ctrl+F6 / Cmd+F6 in Studio or the desktop client) | where a frame's time goes; spikes; render vs script vs physics |
| MicroProfiler on a phone (in-game Settings > MicroProfiler On, then open the shown IP:port in a browser on the same network) | the real bottleneck on the devices that matter most |
| Script Profiler (Developer Console) | which scripts burn CPU |
| Studio Stats overlays (View > Stats / render stats) | draw calls, triangles, FPS in Studio |
| Creator Hub > Monitoring / Performance | live FPS, memory, crash rate and load time by device |
| Device Simulator | layout only: it does **not** simulate a phone's CPU, GPU or memory |

Test on a real low-end phone when you can. Record numbers before and after in the change log
("street view: 410k -> 230k triangles, 1,900 -> 1,370 draw calls").

## Budgets (starting points, tune per game)

| Resource | Phone target |
|---|---|
| FPS | 30+ stable on a mid phone (60 on PC) |
| Client memory | stay well clear of the phone's limit; watch growth over a 30-minute session |
| Triangles in view | low hundreds of thousands |
| Draw calls | a few hundred to low thousands; every part / material / mesh is one |
| Unique textures | few and small (512-1024) |
| Particles | a handful of emitters near the camera; low Rate, short Lifetime |
| Shadowed lights | very few; small lights with `Shadows = false` |

Content that scales with player count (each player's plot, car, pet, house) is the usual culprit: multiply its cost
by max players.

## Rendering

- Reuse meshes and textures (same MeshId / TextureID share memory).
- Merge small decorative parts into meshes; anchor static parts; `CastShadow = false` on small ones.
- Transparent and glass parts overdraw: keep them few.
- `UIGradient` / rotating UI effects cost per frame; many animated gradients add up.
- Far content: hide or unload what the player can't see. A mesh that was rendered once can stay in memory, so for
  phones, avoid downloading far heavy models at all (StreamingEnabled, or hold them back until near).

## StreamingEnabled

- Streams parts in and out around each player: lower memory and faster joins on big maps.
- Client code must expect parts to be missing: `WaitForChild` with a timeout, `CollectionService` added / removed
  signals instead of one-time scans, no assumptions that the whole map exists.
- `Model.ModelStreamingMode`: `Atomic` (all or nothing), `Persistent` (always present: HUD-critical models), default
  (non-atomic).
- `Player:RequestStreamAroundAsync(position)` before teleporting a player or moving a scripted camera somewhere new.

## Scripts

- No per-frame loops over many instances. Use events, `CollectionService` tags, and throttled updates (UI text
  updates a few times a second, not every frame).
- Count your `Heartbeat` / `RenderStepped` connections; each one runs every frame.
- Moving many anchored parts each frame from the server replicates every change: animate on the client instead.
- Use `UnreliableRemoteEvent` for frequent cosmetic updates; send small payloads.
- Server: `while true do` loops always have a `task.wait`; DataStore calls stay inside budgets.

## Load time

- The loading screen preloads only what is on screen first (a few images), with a cap (a few seconds), not hundreds
  of assets.
- Defer non-critical work (shops, far plots, leaderboards) until after the player can move.
- Parallelise join lookups (pass ownership, policy, group rank) instead of awaiting them one by one.

## Low performance mode

A player-facing switch (and an automatic default on weak devices) that changes **only** the client's visuals, never
gameplay, prices or what others see.

1. Measure on a full late-game server: what costs the most triangles, draw calls, memory?
2. Pick the few changes with the biggest measured win and the least visible loss, for example: hide other players'
   heavy models beyond N studs, drop their shadows and sparkles, freeze decorative UI animations, preload less.
3. Save the setting with the player's settings; apply it immediately, no rejoin.
4. Offer it once after a slow load, at a calm moment (not in the first minutes of a new player's tutorial).
5. Touch devices can get the far-object rule by default if crash data shows out-of-memory exits.
6. Track it (offer shown / accepted / switched) to see if it helps.

## Checklist

- [ ] Before / after numbers recorded (MicroProfiler, console memory, render stats)
- [ ] Content that scales with players budgeted x max players
- [ ] Particles, lights, transparency within budget near the camera
- [ ] StreamingEnabled-safe client code (or streaming deliberately off)
- [ ] No per-frame work that could be an event; UI updates throttled
- [ ] Loading screen preloads little, capped; join lookups parallel
- [ ] Low performance mode changes visuals only; offered once at a calm moment
