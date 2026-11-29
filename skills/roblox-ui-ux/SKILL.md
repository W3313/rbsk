---
name: roblox-ui-ux
description: Roblox UI and HUD design and implementation across PC, phone, tablet and console. Use when building or reviewing any ScreenGui, HUD button, menu, popup, shop card, icon or reveal - safe areas and ScreenInsets, Device Simulator checks, tap targets, overlap checks, scale vs offset and AnchorPoint traps, UIScale, DisplayOrder, kid-friendly copy, flat face-on art at rest (no 3/4 tilts), a consistent style system, and honest monetization UI with no dark patterns.
---

# Roblox UI / UX

Most Roblox players are on phones, many are young, and the screen is shared with Roblox's own top bar, chat, the
thumbstick and the jump button. Design for the smallest landscape phone first, then scale up.

## Screen real estate

- **Safe areas:** `ScreenGui.ScreenInsets = CoreUISafeInsets` (the default) keeps content clear of the Roblox top bar
  and notches. Use `DeviceSafeInsets` only for full-bleed art that may sit in the top-bar strip, and `None` only for
  non-interactive backgrounds. `GuiService.TopbarInset` gives the top bar's rect if you place things beside it.
- **Reserved zones on touch:** thumbstick (bottom-left quarter), jump button (bottom-right), chat and menu (top-left),
  Roblox's top-bar buttons (top-right). Nothing tappable goes there.
- **One window at a time.** Opening a menu closes the others. On phones, hide HUD launchers while a window is open so
  the window can be bigger.
- **Popups queue.** Never stack join popups (welcome back, daily reward, offer, like ask) on top of each other: show
  one, wait for it to close, then the next, and never during the first minute's key moments.

## Layout mechanics (and their traps)

- Position with **scale + AnchorPoint** (e.g. a right column: `AnchorPoint (1, 0.5)`, `Position (1, -24, 0.5, 0)`).
- Size with **offset at a design resolution**, then one `UIScale` per ScreenGui:
  `scale = math.clamp(math.min(w / 1600, h / 900), 0.5, 1)`. Recompute on `ViewportSize` changes.
- `UIAspectRatioConstraint` for cards and icons that must not stretch.
- **Trap: scale positions inside a huge frame.** In a 20000 px full-screen dim frame, `0.46` is hundreds of pixels
  off. Position children of oversized frames by offset from the centre.
- **Trap: `Rotation` turns around the element's centre, not its AnchorPoint.** Offset rotated pieces accordingly.
- **Trap: `TextScaled` gives every label a different size.** Prefer a fixed `TextSize` scaled by the `UIScale`, plus
  `UITextSizeConstraint` where text may grow. Check `TextFits`; test with the biggest number a player can reach.
- `ZIndexBehavior = Sibling` (with Global, a ViewportFrame at ZIndex 0 hides behind its card).
- `ResetOnSpawn = false` on HUD ScreenGuis, or every respawn rebuilds (and loses state).
- Keep a **DisplayOrder ladder** and write it down: HUD 3-6, menus 7-8, FX / tutorial 9-12, admin 20, loading 100,
  cutscenes and screen wipes far above.
- Hover-grow effects add a `UIScale`: read a button's resting size from your own attribute, not `AbsoluteSize`
  mid-animation.

## Device checks (every UI change)

Device Simulator (Test tab), landscape:

| Device class | Example | What breaks |
|---|---|---|
| Small old phone | iPhone SE / 7 (667x375) | everything is tight; text clips |
| Notch phone | recent iPhone Pro | notch / dynamic island eats the left or right edge |
| Short Android | 360 px tall | vertical stacks run into the jump button |
| Tablet | iPad | phone rules may not trigger; HUD rows can reflow |
| PC small / large | 1280x720 and 1920x1080 | hover states, keyboard hints |
| Console (if enabled) | 1920x1080 TV | gamepad selection (`GuiService.SelectedObject`), 10-foot readability |

Stop the simulation at the end of a device run (it can persist into the next Play). Detect touch layouts by the
actual room you have (safe area height) and `UserInputService.TouchEnabled`, not by guessing the model.

### Overlap check (run in Play, client)

```lua
-- Lists visible, interactive GUI elements whose rectangles overlap. Run per device size.
local pg = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
local items = {}
for _, g in pg:GetDescendants() do
	if g:IsA("GuiButton") and g.Visible and g.AbsoluteSize.X > 0 then
		local sg = g:FindFirstAncestorOfClass("ScreenGui")
		local shown, a = sg and sg.Enabled, g
		while shown and a and a ~= sg do
			if a:IsA("GuiObject") and not a.Visible then shown = false end
			a = a.Parent
		end
		if shown then table.insert(items, g) end
	end
end
local function hit(a, b)
	local p1, s1, p2, s2 = a.AbsolutePosition, a.AbsoluteSize, b.AbsolutePosition, b.AbsoluteSize
	return p1.X < p2.X + s2.X and p2.X < p1.X + s1.X and p1.Y < p2.Y + s2.Y and p2.Y < p1.Y + s1.Y
end
for i = 1, #items do
	for j = i + 1, #items do
		local a, b = items[i], items[j]
		if hit(a, b) and not a:IsDescendantOf(b) and not b:IsDescendantOf(a) then
			print("OVERLAP", a:GetFullName(), "<->", b:GetFullName())
		end
	end
end
```

## Tap targets and readability

- Tap targets at least about 44 x 44 points on the device (measure `AbsoluteSize` at phone scale), 8+ px apart.
- Body text at least about 14 px on the smallest phone; key numbers bigger.
- Contrast: text against its background at least 4.5:1; add a stroke or shadow over busy 3D scenes.
- Never use colour alone for state (locked / ready / owned): add an icon or a word.
- Respect player settings where available: `GuiService.PreferredTextSize`, and keep motion modest (the Reduced Motion
  setting exists; don't make looping shakes essential).

## Copy for kids

- Short, concrete, upper-case button verbs: BUY, CLAIM, OPEN, UPGRADE, GO.
- Numbers formatted: 1,250 / 12.5K / 3.4M / 1.2B; never raw floats like 1250000.0000001.
- Say what happens: "+$1.2K every 10 s" beats "Income Boost Tier II".
- No gambling words (bet, wager, gamble, jackpot, casino). Odds as "1 in 250".
- No pressure: no "only" or "just" before a price, no "hurry", no guilt ("Are you sure you want to miss out?").
- One idea per popup. If it needs a paragraph, it needs a picture instead.

## Flat, face-on art at rest

- Icons, coins, badges, cards, reveal art and 3D objects in ViewportFrames rest **flat and face-on** to the player.
- No 3/4 hero angle, no lingering perspective, no idle sway or tilt, unless the owner asks for it.
- Motion is fine (a coin may tumble, a card may bounce) but every animation **ends** flat and face-on.
- New icon renders use a straight front (or straight side, for vehicles) camera. ViewportFrame camera: put it on the
  model's front axis, FOV 20-35, fit by bounding box.

## A consistent style system

Keep one UI kit module and one tokens table, and build everything from it:

```lua
local Tokens = {
	color = { bg = Color3.fromHex("F4F7FB"), ink = Color3.fromHex("1B2330"), accent = Color3.fromHex("FFC83D"),
		good = Color3.fromHex("3CC86E"), bad = Color3.fromHex("E5484D"), robux = Color3.fromHex("2E9E5B") },
	radius = { card = UDim.new(0, 14), button = UDim.new(0, 12), pill = UDim.new(1, 0) },
	stroke = { width = 3, color = Color3.fromHex("1B2330") },
	font = { title = Enum.Font.FredokaOne, body = Enum.Font.GothamBold },
	text = { title = 34, button = 24, body = 18, small = 14 },
	motion = { fast = 0.12, normal = 0.22, slow = 0.4 },
}
```

- Button states: rest, hover (PC), pressed, disabled, all from the kit.
- One icon style (same line weight, same lighting, same camera), one corner radius family, one stroke weight.
- Motion: `TweenService` with `Quad` / `Back` easing, 0.12-0.4 s; no linear pops.

## Honest monetization UI (no dark patterns)

- The close / NO THANKS control is visible, reachable and not shrunk or greyed out next to BUY.
- Purchases start only from a deliberate tap; never prompt on join or on a timer.
- Show exactly what the player gets and the real price (read it with `MarketplaceService:GetProductInfoAsync`, since
  regional pricing changes it).
- A crossed-out price only when the item really sold at that price; the % off rounded down.
- Countdowns are real: same end time on every visit, and the deal is really gone when it ends.
- Paid random items show their odds and are hidden where `PolicyService` restricts them.
- Details in `roblox-monetization`.

## Checklist

- [ ] Smallest phone, notch phone, short Android, tablet and PC screenshots, nothing clipped or overlapping
- [ ] Overlap check prints nothing (with every join popup and HUD chip that can appear)
- [ ] Nothing tappable in thumbstick / jump / top-bar zones; tap targets about 44 pt
- [ ] ScreenInsets, ResetOnSpawn, ZIndexBehavior, DisplayOrder set deliberately
- [ ] Copy short, kid-readable, no pressure words; numbers formatted
- [ ] Resting art flat and face-on; animations end flat
- [ ] Built from the kit and tokens; states and motion consistent
- [ ] Monetization UI honest: real prices, real timers, equal-weight close
