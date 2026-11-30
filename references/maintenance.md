# Engine Version, Knowledge Freshness, and Maintenance

## Current Tested Engine Baseline

> **Engine**: Roblox Studio **0.748.0.7481526** with **Luau 0.748** (released 2026-11-20) — dump
> downloaded, re-split, and diffed against 0.746 on **2026-11-23**, with every developer-visible
> change run in Studio 0.748. 960 classes / 664 enums; locally, 270 class files named `*Service`
> (351 classes carry the `Service` tag) and 48 deprecated classes (579 members). The official docs
> were checked through 2026-11-23. Newly usable in 0.748: `EditableMesh:AddFace`,
> `SceneAnalysisService:GetCollisionGeometryMemoryAsync`, `AssetService:GetLatestVersionUriAsync`,
> `BoxHandleAdornment.DoubleSided`, `PhysicsActivitySensor`, and `GuiObject.SelectionGained`
> direction. Also usable: `RaycastParams.Margin` / `SizeGradient`, `Color3` contrast methods,
> `GamepadService:EnableGamepadCursor()` with no argument.
>
> Roblox ships roughly weekly, so this line is stale by design — never quote it as today's version.
> Re-derive it instead:
>
> ```bash
> curl -s "https://clientsettings.roblox.com/v2/client-version/MacStudio"   # or WindowsStudio64
> curl -s "https://api.github.com/repos/luau-lang/luau/releases?per_page=1" | grep tag_name
> ```
>
> The `WindowsStudio` (no `64`) endpoint returns a long-stale value — use `WindowsStudio64` or
> `MacStudio`. When in doubt about an API, look it up below rather than recalling it.

---

## Knowledge Freshness Check

Nothing about this is automatic — there is no scheduler, hook, or background job behind it. It is an
instruction to *you*, the agent reading this file: **when this skill is invoked**, read only the
first 10 lines of `metadata.json` in this skill directory and compare `last_updated` to the
current date. Those lines hold `last_updated` and `update_interval_days`. Do not read the whole
file: its `update_history` makes it about 72 KB, about 18,000 tokens, for one date.

### Logic:
```
IF (current_date - last_updated) > update_interval_days (default: 7):
    WARN the user once, in your first reply:
    "⏰ Roblox Dev Skill knowledge was last updated on {last_updated}, {days} days ago.
     Say if you want a knowledge update."
    ...then CONTINUE with the task. Do not stop and wait for an answer.
    Check each engine API that you use against the local API dump or the official docs.
    Do not update anything unless the user asks for an update.
ELSE:
    Proceed normally — knowledge is fresh.
```

This check is a warning, not a stop. Old knowledge is a reason to check each API, not a reason to
stop the task. This agrees with the obsolescence check above: staleness never blocks the answer.

### Decision Rules:
- **NEVER auto-update** without user approval — always ask first
- **Source of truth**: https://create.roblox.com/docs, https://devforum.roblox.com
- **Decision maker**: Always the user (never the AI alone)
- **Update process**: Deep research → fact-check → QnA with user → apply → audit
- **After update**: Update `metadata.json` with new timestamp, version, and changes. Keep
  `last_updated` and `update_interval_days` in the first 10 lines, before `update_history`,
  because the freshness check reads only those lines.

---

## Manual Knowledge Update

The user can trigger a full knowledge update at any time by asking for one in plain language —
"update roblox skill knowledge", "refresh roblox dev skill", "roblox-update".

> **`/roblox-update` is NOT a registered slash command.** Earlier versions of this file presented it
> as one; it has never been installed in `~/.claude/commands/` or shipped by a plugin, so typing it
> resolves to nothing. It is a phrase this skill listens for, and that is all it has ever been.

### Update Protocol:
1. **Research** — Search for latest Roblox changes since `last_updated` timestamp
   - DevForum release notes, API changelog, deprecation notices
   - Use web search for "Roblox developer updates {year}" and "Roblox API changes {month} {year}"
   - Visit https://devforum.roblox.com/c/updates/release-notes/58
2. **Compare** — Cross-check findings against existing reference files
3. **Report** — Present findings to user with clear "what changed" summary
4. **Discuss** — QnA with user on any decisions (add/remove/modify content)
5. **Apply** — Update reference files (keep what's correct, update what changed)
6. **Audit** — Full fact-check (same pattern as initial audit: file integrity + content verification)
7. **Stamp** — Update `metadata.json` with new timestamp and changelog entry

> [!IMPORTANT]
> All updates must be research-based. No improvisation. When in doubt, ask the user.
> Fallback: consult official docs via context7 MCP or direct web search.

---

## Export / Publish

This skill is designed to be export-ready for GitHub publishing. See `README.md`
in the skill root directory for the complete structure and usage guide.

Users install it with the one-line installers in the repository (`install.sh`, `install.ps1`,
`install.cmd`), which link it into each agent's skills folder. When copying it by hand, the folder
**must be named `roblox-dev-skill`** — the Agent Skills spec requires the folder name to match the
`name` field above, and stricter agents skip a skill whose folder does not.
