---
name: roblox-studio-mcp-automation
description: Driving Roblox Studio from an AI agent or script through the Studio MCP server (execute_luau, multi_edit, script_read, save_place, screen_capture, Play control). Use when pushing scripts into Studio, editing places programmatically, coordinating several Studio windows or agents, relaying large scripts, or verifying what is in a place - source of truth on disk, hash-guarded writes (djb2 over LF, seed 5381) with read-back, one writer per file, an append-only coordination log, Edit vs Play data models, the 200k Source cap, and never using insert_asset for scripts.
---

# Automating Roblox Studio through MCP

Studio is a deployment target, not the place where code lives. Every write is guarded, read back and logged.

## Source of truth on disk

- Every script exists as a file (`src/<ScriptName>.server.lua`, `.client.lua`, `.lua` for modules) in a folder
  under version control. Edit the file first, then push it to Studio.
- Studio content that isn't a script (models, UI built in Studio, settings) is described by builder scripts or
  documented, so it can be rebuilt.
- A manifest maps each file to its Studio path (`ServerScriptService.Shop`) and its expected `{length, hash}`.

## Hash-guarded writes

Hash: **djb2 over the text with line endings normalised to LF, seed 5381**, result mod 2^32. Record it as
`{length, hash}`.

```lua
-- Luau (Studio side)
local function djb2(s: string): (number, number)
	s = s:gsub("\r\n", "\n")
	local h = 5381
	for i = 1, #s do
		h = (h * 33 + string.byte(s, i)) % 4294967296
	end
	return #s, h
end
```

```python
# Python (disk side): must give the same numbers
def djb2(text: str) -> tuple[int, int]:
    data = text.replace("\r\n", "\n").encode("utf-8")
    h = 5381
    for b in data:
        h = (h * 33 + b) % 4294967296
    return len(data), h
```

(Both count bytes; non-ASCII characters are several bytes in UTF-8 in both.)

A push:
1. Read the script's current Source in Studio; compute `{length, hash}`.
2. **Abort** unless it equals the expected old value (someone else may have changed it).
3. Write the new Source.
4. Read it back; it must equal the new file's `{length, hash}`. Report both hashes.

```lua
local ScriptEditorService = game:GetService("ScriptEditorService")
local function guardedWrite(script: LuaSourceContainer, oldLen: number, oldHash: number, newSrc: string)
	local l, h = djb2(script.Source)
	assert(l == oldLen and h == oldHash, ("%s changed: %d/%d"):format(script:GetFullName(), l, h))
	ScriptEditorService:UpdateSourceAsync(script, function() return newSrc end)
	local nl, nh = djb2(script.Source)
	local el, eh = djb2(newSrc)
	assert(nl == el and nh == eh, "read-back mismatch")
	print(script:GetFullName(), "->", nl, nh)
end
```

- **Compile before you apply.** Syntax-check generated code offline (`luau-compile --null file.lua`, or the
  equivalent analyzer), and/or compile it in a temporary ModuleScript inside `pcall` before writing the real script.
- **Patches (hunks)** instead of whole files: each hunk carries the exact old text; the push refuses if any hunk's old
  text is missing or appears more than once.
- **Embedding source in a Luau long string:** `[[...]]` closes early if the text contains `]]` or **ends with `]`**
  (e.g. `items[i]`). Use `[=[ ... ]=]` (more `=` as needed) whenever the text contains `]]` or ends with `]`.

## Size limits

- `Script.Source = text` from Lua is capped at **200,000 characters**. `ScriptEditorService:UpdateSourceAsync` can
  write larger sources; use it for big scripts (and for a temporary ModuleScript you compile-check them in).
- Large scripts are fragile to automate: move new code into new modules instead of growing a 200K script.
- **Big-script relay between windows:** paste a large push into one window, have it write the new Source to a
  temporary DataStore key in the same experience, apply it in the other windows guarded on both old and new hashes,
  then delete the key. (Studio tool sandboxes usually can't fetch from localhost.)

## Never use insert_asset for scripts

Scripts installed through the MCP `insert_asset` path have vanished from published places. Create scripts with
`Instance.new("Script")` (or ModuleScript / LocalScript), set the name and parent, then write the Source with
`UpdateSourceAsync`; or use the MCP `multi_edit` tool. Use `insert_asset` only for models / meshes.

## One writer per file

- Exactly one agent / person owns a script (or a model folder) at a time. Claim it before editing; free it when done.
- Before editing, read the latest hash from the log or the manifest and base the change on it.
- Two writers on one file cause silent overwrites even with guards (the second one aborts, and work gets redone).

## Multi-window coordination: the append-only log

A shared text log (`studio-queue.md`) is the source of truth for who holds what:

```
2026-05-01 14:02 HOLDER  shop-ui      holds ShopClient (lobby, world2 windows) base 48211/1203339877
2026-05-01 14:40 FREE    shop-ui      ShopClient now 49007/2754100412 in lobby + world2 (read back)
2026-05-01 15:10 PUBLISHED manager    world2, lobby; all scripts = src
```

- **Append only** (`>>` in a shell, or an append API). Never rewrite or read-modify-write the file: concurrent writers
  lose lines, and the log has been cut to a fraction of its length that way. Read it with `tail`.
- A change of holder is a new line, not an edit of an old one.

## Edit vs Play data models

- `execute_luau` targets a data model: **Edit** (changes persist until saved), or in Play the **Server** or
  **Client** (changes vanish when Play stops).
- Push scripts and build content in **Edit**. Test in Play. Never "fix" something in Play and assume it stuck.
- `shared` / `_G` inside the tool's sandbox may not be the game's `shared`; to call game functions in Play, create a
  temporary Script (server) or LocalScript (client) that runs in the game's context, and keep it until Play stops
  (destroying it early kills the threads it started).
- Some tools restore camera state after a call; check camera results in a separate call after the event.
- Pin a camera for screenshots with `RunService:BindToRenderStep(name, Enum.RenderPriority.Camera.Value + 1, fn)`.
- Window ids change every time Studio restarts: list instances again instead of reusing old ids.

## Test data while automating

- Arm the mock store (or use the test key) as the first step of any Play test that changes data.
- Coordinate shared test keys through the log; back up before staging, restore only your own backup.
- See `roblox-datastores-saves`.

## Saving and publishing

- Save the place (`save_place`) after significant pushes, so a crash costs little.
- Publishing is a separate, deliberate step with an audit (see `roblox-publishing-release`), usually the owner's call.

## Checklist

- [ ] File on disk changed first; manifest has old and new `{length, hash}`
- [ ] Old hash verified before writing; new hash read back after
- [ ] Generated code compile-checked; long strings escalated (`[=[`) when needed
- [ ] Scripts created with Instance.new + UpdateSourceAsync (never insert_asset)
- [ ] File claimed in the append-only log; freed with the new hash
- [ ] Edits made in Edit, tested in Play; temporary scripts and keys removed
- [ ] Place saved; publish left to the release flow
