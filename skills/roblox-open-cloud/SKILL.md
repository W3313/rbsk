---
name: roblox-open-cloud
description: Using Roblox Open Cloud APIs from scripts, tools or agents - API keys and OAuth, scopes, asset uploads, game passes and developer products, DataStores, MessagingService, Luau execution, server restarts. Use when calling apis.roblox.com, handling an Open Cloud key, creating or updating passes / products, uploading assets for a group-owned game, or debugging 401 / 403 / 429 errors - key hygiene (never print or commit keys), least-privilege scopes, passes and products cannot be deleted, group-owned uploads, and what 403 "User is moderated" means.
---

# Open Cloud

Open Cloud lets tools do what Creator Hub does: upload assets, manage passes and products, read DataStores, publish
messages, run Luau against a place. It acts with the full authority of the key's owner, so treat keys like
passwords.

## Auth options

| Option | When |
|---|---|
| API key (header `x-api-key`) | scripts and tools you run; created in Creator Hub > Open Cloud > API Keys |
| OAuth 2.0 app | a tool other people sign in to |
| A tool's own token (e.g. Studio's built-in MCP / Assistant permissions) | agent work inside Studio; scopes granted per place in Studio's settings |

## Key hygiene (non-negotiable)

- Store the key in a local file outside any repository, or a secret manager. Load it into an environment variable
  at run time.
- **Never print, echo, log, paste, screenshot or commit a key.** Not in chat, not in a bug report, not in a commit
  message. Mask it in any output (`****abcd`).
- Never ask someone to paste a key into a chat; ask them to save it to a file you can read.
- Add key files to `.gitignore`; scan diffs for `x-api-key` and long base64-looking strings before committing.
- Least privilege: only the scopes the task needs, only the experiences it needs, an IP allowlist and an expiry where
  possible.
- If a key may have leaked: revoke it in Creator Hub first, then create a new one.
- In-game code never contains keys. For outbound HTTP from game servers, use the experience's Secrets store
  (`HttpService:GetSecret`).

```python
import os, requests
KEY = open(os.environ["ROBLOX_KEY_FILE"], encoding="utf-8").read().strip()   # never print KEY
H = {"x-api-key": KEY}
r = requests.get(f"https://apis.roblox.com/cloud/v2/universes/{UNIVERSE_ID}", headers=H, timeout=30)
print(r.status_code, r.json().get("displayName"))  # print results, not headers
```

## Common endpoints (base `https://apis.roblox.com`)

| Task | Endpoint | Scope (examples) |
|---|---|---|
| Upload an asset (model, image, audio, video) | `POST /assets/v1/assets` (multipart: `request` JSON + `fileContent`), then poll `GET /assets/v1/operations/{id}` | `asset:read`, `asset:write` |
| Create / update a game pass | `POST` / `PATCH /game-passes/v1/universes/{universeId}/game-passes[/{gamePassId}]` (multipart) | `game-pass:write` |
| Create / update a developer product | `/developer-products/v2/universes/{universeId}/developer-products[...]` | `developer-product:write` |
| DataStores | `/cloud/v2/universes/{universeId}/data-stores/...` | `universe-datastores.objects:read` (write scopes only if truly needed) |
| Publish a cross-server message | `POST /cloud/v2/universes/{universeId}:publishMessage` | `universe-messaging-service:publish` |
| Run Luau against a place version | `POST /cloud/v2/universes/{u}/places/{p}/luau-execution-session-tasks`, then GET the task | `universe.place.luau-execution-session:write` |
| Restart servers | `POST /cloud/v2/universes/{universeId}:restartServers` | `universe:write` |

Check the current reference (create.roblox.com/docs/cloud) before relying on a path or field: several of these are
beta and change.

## Assets

- Upload as the **owner of the experience**: for a group-owned game, set `creationContext.creator.groupId`, so the
  game is allowed to load the asset. Uploading as a user to a group game can fail or leave assets the game can't use.
- An uploaded model may arrive as a package: remove the `PackageLink` after inserting if you want a plain copy.
- For a UI image owned by the group without touching a pass / product icon: upload as a Decal, insert it in Studio,
  read the Decal's `Texture` (that is the image id).
- **Every upload passes `roblox-upload-safety` first.** Moderation hits the account that owns the key.

## Passes and products

- **They cannot be deleted.** Plan names, descriptions and prices before creating; keep a table of every id and its
  purpose.
- Create them **off sale** (`isForSale = false`) until the game code that grants them is published.
- Multipart PATCH may need the icon re-sent; read the item back after every change (price, on-sale, name).
- Regional / managed pricing flags exist per item; test what players will actually be charged.
- Don't create test items in the live experience; use a separate test experience.

## Errors

| Code | Usually means | Do |
|---|---|---|
| 400 | malformed request (multipart field names, JSON in `request`) | compare with the reference example |
| 401 | missing / invalid / expired key | check the key file and expiry (don't print the key) |
| 403 "insufficient scope" / "not granted" | key lacks the scope or the resource isn't in its allow list | add the exact scope name; probe with a harmless GET first |
| **403 "User is moderated"** | **the account that owns the key is under moderation** (e.g. a warning to acknowledge) | **stop all calls and uploads**; the owner reads the notice on the Roblox site; not a scope problem |
| 409 | conflict (e.g. a place open in an active Team Create session) | close the session or use Creator Hub |
| 429 | rate limited | back off exponentially; spread requests |
| 5xx | Roblox side | retry with backoff; check the status page |

## Safety rules for agents

- DataStore writes through Open Cloud touch **real players' saves**: read-only by default, writes only with the
  owner's explicit go-ahead, back up first, change one key, read it back.
- Server restarts kick everyone: only when the owner says so.
- Messages and notifications reach real players: owner's say-so.
- Log every write call (endpoint, target id, result), never the key.

## Checklist

- [ ] Key loaded from a file / env var; never printed, logged or committed
- [ ] Least-privilege scopes; IP allowlist / expiry where possible
- [ ] Assets uploaded as the experience owner (group game = group); upload-safety check done
- [ ] Passes / products planned (no delete), created off sale, read back after changes
- [ ] DataStore writes, restarts and messages only with the owner's go-ahead
- [ ] 403 "User is moderated" = stop everything and tell the owner
