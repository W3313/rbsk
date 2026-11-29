---
name: roblox-upload-safety
description: Mandatory moderation check before ANY upload to Roblox - videos, trailers, game thumbnails, icons, images, decals, textures, models, audio, ads. Use whenever a file is about to be uploaded through Creator Hub, Studio, Open Cloud or an MCP tool, or when making art or footage that will be uploaded later. Checks every frame for barcodes / QR-like patterns, URLs, @handles, platform names or logos, chat boxes and real brands, with the ffmpeg contact-sheet method and the steps to take if the account gets a moderation warning.
---

# Upload safety (moderation)

**Every upload is reviewed by automated moderation, and a hit lands on the account that owns the upload, and with it
on the live game and every API key that account owns.** Check before anything leaves the machine.

## The incident this skill comes from

A team uploaded a short gameplay video for their game page. It had no links, no socials and no community names. The
only code-like thing in it was a **barcode sticker on a cardboard box** in the opening shot, part of an in-game model.
Hours later the account received a **"Directing Users Off-Platform"** warning. Until the owner acknowledged it, the
account was locked: every Open Cloud call answered `403 "User is moderated"`, and Studio could not load DataStores,
assets or groups, so playtests failed to load saves. All uploads, pass / product work and testing stopped for every
person and agent on the team.

Scannable codes (barcodes, QR codes) are treated as off-platform links. Whether it was a false positive does not
matter: never give the checker anything that can be read that way.

## Never in any upload

Video frames, images, thumbnails, icons, decals, textures and models' textures:

- [ ] **Barcodes, QR codes, anything that looks scannable**: stickers, shipping labels, grids of black and white
      squares, striped "ticket" codes, dot matrices. Replace them in the game itself (a plain label), not only in one
      video, so future footage can't catch them.
- [ ] **URLs, domains, @handles, #hashtags**, emails, phone numbers, "link in bio", "dm me", "join my ...".
- [ ] **Platform names or logos**: Discord, YouTube, TikTok, Instagram, X / Twitter, Twitch, Guilded, Facebook,
      Snapchat, Reddit, Telegram, WhatsApp, Patreon, and look-alikes (a game-controller blob, a red play button, a
      music-note logo). In-game parody apps are fine only if they don't copy a real app's logo shape.
- [ ] **Chat boxes or text boxes** with other people's messages (Roblox chat, bubble chat, the game's own fake chat).
      Record with chat off and a clean HUD.
- [ ] **Real brands**: logos, badges, wordmarks on cars, watches, clothes, food; real people; other games' names or art.
- [ ] **Robux and reward claims in marketing**: "FREE ROBUX", "50% OFF", "FREE UGC", prices, codes, giveaways.
- [ ] **Real usernames** on name tags, leaderboards, owner signs (privacy, and they can contain anything).
- [ ] **Audio**: spoken or sung links / socials, voice-over, lyrics; use original or catalog music only.

## How to check

### Video: contact sheets

Sample the final file (the exact file you will upload, after the last encode):

```bash
mkdir -p sheets frames
# 1 frame per second, 25 per sheet (sheet N = seconds 25*(N-1) .. 25*N-1). For short trailers use fps=4.
ffmpeg -i final.mp4 -vf "fps=1,scale=480:-1,tile=5x5" sheets/sheet_%02d.png
# Scene changes too: catches short flashes a fixed sample rate misses
ffmpeg -i final.mp4 -vf "select='gt(scene,0.25)',scale=480:-1,tile=5x5" -fps_mode vfr sheets/scenes_%02d.png
# Full-size frames of the first and last 3 seconds and every title card
ffmpeg -i final.mp4 -t 3 -vf fps=4 frames/start_%03d.png
ffmpeg -sseof -3 -i final.mp4 -vf fps=4 frames/end_%03d.png
```

(Older ffmpeg: use `-vsync vfr` instead of `-fps_mode vfr`.)

1. Look at every tile of every sheet.
2. Zoom into signs, screens, monitors, stickers, posters, shirts, billboards, phone UIs in the game, HUD text and
   leaderboards at full size.
3. Note the shot list: which in-game models appear. Check each model's textures directly.

### Images, icons, thumbnails, decals, textures

- View at 100% and at 25%: a pattern of small squares can read as a code when shrunk.
- Check the corners and the background, not just the subject.
- Generated images (AI or procedural) are checked like photos: they invent text, logos and pseudo-QR noise.

### Models

- Inspect every texture map of the model (colour, normal), not only the shaded result.
- Licensed models: remove badges, plates and wordmarks (see `roblox-3d-modeling`).

### Record the check

Next to the file, write one line, and keep the contact sheets:

```
checked final.mp4 (24.0 s): sheets 01-02 + scene sheets + start/end frames for codes / links / handles /
platform logos / chat / brands / names: none found. Checker: <who>, <date>.
```

## Upload procedure

1. The owner has approved this exact file (public-facing uploads are the owner's call).
2. Check done and recorded (above).
3. Upload **one file at a time**, as the account / group that owns the game.
4. Read the asset's moderation state before using its id anywhere.
5. Video quotas are small (3 game-page video uploads a month at the time of writing) and **rejected videos still
   count**. A rejected or flagged upload is expensive; a second look is cheap.

## If it happens anyway

1. **Stop all uploads and Open Cloud calls**, in every session and tool, at once. Retrying makes nothing better.
2. Symptoms that mean the account is moderated: Open Cloud `403 "User is moderated"`, Studio failing to load
   DataStores / assets / groups, a notice on the Roblox site.
3. The **owner** reads the notice on the Roblox site (reason, item, duration). Don't guess the cause from the
   symptoms.
4. A Warning is not a ban: the owner acknowledges it to reactivate the account, or appeals from the notice if it is
   wrong. Only the owner does this; never handle the owner's credentials.
5. Find the cause in the file (the contact sheets make this fast), fix it at the source (cut the shot, replace the
   in-game texture), re-check everything with this list, and re-upload only on the owner's word.
6. Write down what triggered it so the next upload avoids it.

## Checklist

- [ ] Owner approved this exact file
- [ ] Contact sheets (rate + scene) and start / end frames reviewed; images at 100% and 25%
- [ ] No codes, links, handles, platform names or logos, chat, brands, real names, Robux claims
- [ ] Audio clean (no voice, lyrics or spoken links; original or catalog music)
- [ ] Check recorded next to the file
- [ ] One upload at a time, as the game's owner; moderation state read before use
