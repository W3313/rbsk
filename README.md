# rbsk: Roblox skills for Claude Code

A set of [Claude Code](https://claude.com/claude-code) skills for Roblox game development: how to build, test, ship
and run a Roblox game to a professional standard, written down so an AI agent (or a new teammate) gets it right the
first time.

They cover the whole loop (design, Luau, saves, UI, 3D models, monetization, performance, QA, publishing, live ops,
trailers) plus the things teams usually learn the hard way: upload moderation, Studio crash recovery, hash-guarded
script pushes through the Studio MCP server, and coordinating several agents on one game. The rules come from a
team shipping live Roblox games and from current Roblox documentation.

## Install

Each skill is a folder with a `SKILL.md`. Claude Code loads skills from `~/.claude/skills/` (all your projects) or
from a project's `.claude/skills/` (that project only).

macOS / Linux:

```bash
git clone <this-repo-url> rbsk
mkdir -p ~/.claude/skills
cp -r rbsk/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone <this-repo-url> rbsk
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse rbsk\skills\* "$HOME\.claude\skills\"
```

For one game only, copy the folders into that game's repository under `.claude/skills/` instead.

Pick and choose: every skill stands alone, so copy only the ones you want. To update, pull and copy again.

## How they're used

Claude reads each skill's `description` and loads the skill when a task matches (for example, any upload triggers
`roblox-upload-safety`, any purchase code triggers `roblox-monetization`). You can also ask for one by name, or type
`/<skill-name>` in Claude Code.

Some skills assume the Roblox Studio MCP server (Studio's built-in MCP, or another Studio bridge) for driving
Studio; the rules still apply when you work by hand.

## Skills

| Skill | Use it for |
|---|---|
| [roblox-output-quality](skills/roblox-output-quality/SKILL.md) | The definition of done: PC / phone / tablet checks, no placeholders, read-back, evidence, honest reports |
| [roblox-game-design-review](skills/roblox-game-design-review/SKILL.md) | Reviewing a feature before building: cohesion with the game plan, add on don't change, first-minute impact, costs |
| [roblox-luau-scripting](skills/roblox-luau-scripting/SKILL.md) | Server authority, remote validation and rate limits, module structure, size limits, typed Luau, error handling |
| [roblox-datastores-saves](skills/roblox-datastores-saves/SKILL.md) | Saves that never wipe: UpdateAsync, session locks, retries, test keys and mock stores, migrations, leaderboards |
| [roblox-monetization](skills/roblox-monetization/SKILL.md) | Passes vs products, idempotent ProcessReceipt, gifting, honest sales, timed deals, boost stacking, off-sale until live |
| [roblox-ui-ux](skills/roblox-ui-ux/SKILL.md) | HUDs across devices: safe areas, tap targets, overlap checks, layout traps, kid-friendly copy, flat art, honest shop UI |
| [roblox-3d-modeling](skills/roblox-3d-modeling/SKILL.md) | Blender -> Studio: budgets, naming and markers, pivot and scale, PBR vs colour ramps, collisions, NaN checks, wheels, originality |
| [roblox-performance](skills/roblox-performance/SKILL.md) | FPS, memory and load time on phones: MicroProfiler, budgets, streaming, low performance mode |
| [roblox-economy-balancing](skills/roblox-economy-balancing/SKILL.md) | Pacing, price ladders, multipliers, offline income, odds, big numbers, simulating before shipping |
| [roblox-liveops-events](skills/roblox-liveops-events/SKILL.md) | Codes with an off switch, weekly resets from the clock, rewards paid once, timed events, clear event UI |
| [roblox-analytics-funnels](skills/roblox-analytics-funnels/SKILL.md) | AnalyticsService funnels and events, reading Creator Hub, turning drop-offs into fixes |
| [roblox-playtest-qa](skills/roblox-playtest-qa/SKILL.md) | Kid-style QA, device matrix, first-time-user checks, purchase edge cases, bug reports, regression passes |
| [roblox-policy-compliance](skills/roblox-policy-compliance/SKILL.md) | Text filtering, PolicyService, no off-platform links or rewards, honest like asks, odds, IP and privacy |
| [roblox-upload-safety](skills/roblox-upload-safety/SKILL.md) | Mandatory check before any upload: codes, links, handles, logos, chat, brands; contact sheets; what to do if warned |
| [roblox-trailers-video](skills/roblox-trailers-video/SKILL.md) | Trailers from real gameplay: Roblox's video rules, capture, eased cameras, 15-30 s structure, encoding |
| [roblox-publishing-release](skills/roblox-publishing-release/SKILL.md) | Save vs publish, pre-publish audit, multi-place order, old servers, confirming in Activity History, rollback |
| [roblox-studio-crash-recovery](skills/roblox-studio-crash-recovery/SKILL.md) | AutoSaves backup, Review, relinking with Save to Roblox As > Overwrite, auditing against source |
| [roblox-studio-mcp-automation](skills/roblox-studio-mcp-automation/SKILL.md) | Driving Studio from agents: source on disk, hash-guarded writes and read-back, append-only log, no insert_asset for scripts |
| [roblox-open-cloud](skills/roblox-open-cloud/SKILL.md) | Open Cloud keys and scopes, asset uploads, passes and products (no delete), group-owned assets, error codes |
| [roblox-agent-team-workflow](skills/roblox-agent-team-workflow/SKILL.md) | Several agents on one game: specialist briefs, one writer per file, shared test accounts, hand-over notes |

## Customising

The skills are opinionated defaults. Fork them and add your own game's rules (style tokens, budgets, standing rules
from your owner) to the relevant `SKILL.md`, keeping the `name` and `description` frontmatter intact so Claude keeps
finding them.

## Contributing

Corrections and new lessons are welcome as issues or pull requests. Keep skills generic: no game names, ids, keys or
personal details, and check Roblox APIs against the current documentation at
[create.roblox.com/docs](https://create.roblox.com/docs).
