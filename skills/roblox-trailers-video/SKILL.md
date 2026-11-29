---
name: roblox-trailers-video
description: Making Roblox game trailers, game-page videos and gameplay ads from in-engine footage. Use when planning, capturing, editing or encoding a trailer or store video - Roblox's video rules (authentic gameplay, no enhanced graphics, no voice or lyrics, sparse overlay text, no ad claims), clean-HUD capture, eased camera splines, a 15-30 s hook structure, live content only, ffmpeg encoding to 1080p H.264 and to a size cap with two-pass, and the mandatory upload-safety check.
---

# Trailers and game-page videos

A trailer is real gameplay, shot well. Roblox reviews every uploaded video, rejected uploads count against a small
monthly quota, and a moderation hit locks the owner's account (see `roblox-upload-safety`).

## Roblox's rules for game-page videos (summary)

Allowed:
- Real gameplay with varied camera angles (scripted cameras, free camera).
- Minor post-processing (brightness, contrast), your game's logo overlay.
- Curated highlight sequences, as long as they show real mechanics.
- The game's own UI text.
- Music from Roblox's audio catalog (licensing). Original, lyric-free music made for the game is a judgement call:
  ask the owner, and keep a silent or catalog-music copy ready.

Not allowed (rejected, still counts against the quota):
- Mechanics, UI or features not in the game; misrepresented genre or theme.
- Graphics enhanced beyond what players see ("enhanced graphics" presets, heavy grades, fake lighting).
- Real-life footage of people or places.
- Voice-over, narration, voice chat, music with lyrics.
- Advertising text or claims ("50% OFF", "FREE UGC", "PLAY NOW", "BEST GAME"); overlay text only sparingly to
  describe gameplay ("Collect coins to boost jumps").

Team rules on top:
- **Live content only**: the build players can play today, no unreleased features.
- **Real game lighting**: the place's normal Lighting settings.
- No prices, Robux, codes, giveaways, odds, revives or paid prompts on screen.
- No gambling framing for a young audience (leave out bet-style pick screens, countdown-to-win cards, odds lines).
- Hide real usernames (name tags, owner signs, leaderboards), admin / owner-only buttons, and chat.

## Structure: 15-30 seconds

| Time | Beat |
|---|---|
| 0-3 s | Hook: the most exciting real moment (a big reveal, a transformation, a crowd of players) |
| 3-20 s | The core loop in 2-4 quick shots, then progression (small -> big) and variety (worlds, items) |
| 20-27 s | The best payoff: rarest item, biggest upgrade, spectacle |
| last 2-3 s | Logo over a clean final shot (no call to action) |

- 1-3 s per shot; cut on action. The first frame must already be interesting (autoplay starts muted).
- Make it readable on a phone: big subjects, few on-screen elements, captions large and short if used at all.
- Captions flat and upright, no tilt; motion ends at rest.

## Capture

- Capture in a Play session of the current build, at 1920x1080, 30 or 60 fps (Windows Graphics Capture / OBS).
- Clean frame: hide the HUD or keep only meaningful real UI, chat off, name tags and owner-only buttons hidden.
  Roblox's top-bar buttons can't always be hidden: plan a crop below them (and capture larger than 1080p if you crop).
- Hide in-world leaderboards and boards that show player names locally during capture (`LocalTransparencyModifier`).
- Dismiss join popups before rolling. Use test switches that are Studio-only and default to live.
- Recording slows Studio: capture clips in their own runs and take stills separately.

### Eased camera splines

```lua
-- LocalScript (capture only): fly the camera through key CFrames with ease-in-out.
local RunService = game:GetService("RunService")
local cam = workspace.CurrentCamera
local keys = { -- CFrame.lookAt(position, target)
	CFrame.lookAt(Vector3.new(0, 30, 80), Vector3.new(0, 5, 0)),
	CFrame.lookAt(Vector3.new(40, 15, 40), Vector3.new(0, 5, 0)),
	CFrame.lookAt(Vector3.new(60, 8, -10), Vector3.new(0, 5, 0)),
}
local DURATION = 6
local function ease(t: number) return t * t * (3 - 2 * t) end -- smoothstep

cam.CameraType = Enum.CameraType.Scriptable
local t0 = os.clock()
RunService:BindToRenderStep("TrailerCam", Enum.RenderPriority.Camera.Value + 1, function()
	local t = math.clamp((os.clock() - t0) / DURATION, 0, 1)
	local seg = t * (#keys - 1)
	local i = math.min(math.floor(seg) + 1, #keys - 1)
	cam.CFrame = keys[i]:Lerp(keys[i + 1], ease(seg - (i - 1)))
	if t >= 1 then RunService:UnbindFromRenderStep("TrailerCam") end
end)
```

- Bind after the camera's render priority, or the default camera fights you (setting `CurrentCamera.CFrame` once gets
  reset).
- Ease every move in and out; keep speed and FOV changes gentle; no shake, no whip pans.
- `Player:RequestStreamAroundAsync` before flying somewhere far in a streaming place.

## Edit and encode

Masters: H.264 High, `yuv420p`, 1920x1080, 30 fps, AAC 192 kbps, loudness around -14 LUFS.

```bash
ffmpeg -i master.mov -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k -movflags +faststart final.mp4
```

### Hitting a size cap (two-pass)

Some upload paths (browser automation tools, chat tools) cap files at about 10 MB. Compute the video bitrate:
`video_kbps = target_MB * 8192 / seconds - audio_kbps` (25 s at 9.5 MB with 128k audio -> about 2,980k).

```bash
ffmpeg -y -i final.mp4 -c:v libx264 -preset slow -b:v 2980k -pass 1 -an -f null /dev/null   # Windows: NUL
ffmpeg -i final.mp4 -c:v libx264 -preset slow -b:v 2980k -pass 2 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart final_small.mp4
```

Check the result: duration and frame count unchanged, size under the cap, quality acceptable (look at fast motion;
`ffmpeg -i final_small.mp4 -i final.mp4 -lavfi ssim -f null -` above about 0.95 is usually fine).

## Before upload

1. Owner approves the exact file (and picks captions / music variants).
2. Run `roblox-upload-safety` on the exact file: contact sheets, scene sheet, start / end frames.
3. Upload one video; wait for review (it can take a day or two) before using or announcing it.

## Checklist

- [ ] Real current gameplay, real lighting, no unreleased features
- [ ] Hook in the first 3 s; 15-30 s total; logo end, no call to action
- [ ] No ad claims, prices, Robux, codes, odds, gambling framing; captions sparse and descriptive
- [ ] No voice, lyrics, real footage; music approved by the owner
- [ ] Clean frame: no chat, usernames, owner buttons, scannable codes, links, logos
- [ ] Encoded to spec (and under any size cap), checked after encoding
- [ ] Upload-safety check recorded; owner approved; one upload
