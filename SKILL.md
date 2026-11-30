---
name: roblox-dev-skill
description: >
  Verified, current Roblox and Luau knowledge for writing, reviewing, debugging and testing Roblox
  experiences. Use for ANY Roblox, Luau or Roblox Studio task, even a quick snippet: scripts,
  RemoteEvents, DataStores/ProfileStore, ProcessReceipt, UI, Input Action System, Parallel Luau,
  performance, security, deprecated APIs, Rojo, and Studio MCP tools (list_roblox_skills,
  get_roblox_skill for built-in rbx-* skills, execute_luau, multi_edit, script_read,
  open_cloud_invoke, generate_mesh, generate_procedural_model, generate_animation, store_image,
  start_stop_play, screen_capture, video_capture, save_place). Holds facts general knowledge gets
  wrong (Script capability gates, unenabled features, Studio betas, engine 0.748 / Luau 0.748) and
  Studio-tested workflows; consult before answering from memory. Not for non-Roblox Lua (Redis,
  OpenResty, WoW, LOVE) or other engines.
---

# Roblox Game Development Skill

Expert development companion for building Roblox experiences with Luau. Grounded in official Roblox documentation (https://create.roblox.com/docs), the Luau language spec (https://luau.org), and the Roblox Lua Style Guide (https://roblox.github.io/lua-style-guide/).

> **Engine baseline:** tested against Roblox Studio `0.748.0.7481526` and Luau `0.748` (checked 2026-11-23). Because Roblox ships weekly, treat this version as a baseline, and see `references/maintenance.md` for live version checks and full release notes.

---

## MCP Detection

This skill is a knowledge base and ships no tools. When Roblox Studio MCP tools are connected:

1. Call `list_roblox_studios` (pass `studio_id` on every call) and `get_studio_state` (`Edit` / `Client` / `Server`).
2. Read `references/agent-safety.md` before the first Studio mutation of any session.
3. Read `references/mcp-integration.md` for the full tool index, built-in `rbx-*` skill routing (`list_roblox_skills` / `get_roblox_skill`), and Studio workflows.
4. If a project rule file (for example `AGENTS.md` or `PROJECT_RULES.md`) restricts Studio tools or workflows, follow the project rule.

If MCP tools are NOT available, provide copy-paste-ready Luau scripts with clear container paths.

---

## Routing Table

Match user intent to the appropriate reference file and read it BEFORE generating code.

| User Intent | Reference File |
|---|---|
| **How do I sequence this?** End-to-end patterns: server-authoritative feature, MCP debug, deprecation migration, API lookup, unsafe-request refusal, developer product, save migration, IAS toggle, concept-image-to-3D + playtest, `rbx-*` skill routing | `references/worked-examples.md` |
| Luau syntax, types, naming conventions, script template, style | `references/luau-fundamentals.md` |
| Project layout, architecture, Rojo, IAS, `ConfigService` | `references/project-structure.md` |
| Save/load player data, DataStore, ProfileStore | `references/datastore-persistence.md` |
| Client-server communication, RemoteEvents, input, text chat (`TextChatService`) | `references/networking.md` |
| Security, anti-exploit, server authority, bans | `references/security-hardening.md` |
| Agent→Studio safety, destructive MCP ops, `save_place` / `submit_feedback`, prompt injection | `references/agent-safety.md` |
| Performance, memory, Parallel Luau, live instance groups (`CreateCollection`) | `references/performance-optimization.md` |
| Studio MCP tools, `rbx-*` skill routing, generative 3D/animation pipeline, playtest automation, common workflows | `references/mcp-integration.md` |
| Open Cloud from MCP (`open_cloud_invoke`), MCP Permissions, uploads | `references/mcp-integration.md` + `references/agent-safety.md` |
| UI, GUI, ScreenGui, menus, HUD, StyleQuery | `references/ui-systems.md` |
| Migrating legacy code, deprecated APIs, 0.748 engine changes | `references/legacy-migration.md` |
| Monetization, game passes, developer products, donations, transfers | `references/monetization.md` |
| File formats, import/export, asset management | `references/file-formats-and-assets.md` |
| Plugins, `Script.Source` limits, HttpService/engine limits | `references/studio-plugins-and-limits.md` |
| Local API dump lookup, live web doc URLs, `http_get` allowlist, deprecation lookup | `references/api-lookup.md` |
| Engine version check, knowledge freshness protocol, manual updates, export/install | `references/maintenance.md` |

Start with `references/worked-examples.md` for end-to-end doing tasks. Where an example and a reference file disagree, the reference file wins.

---

## API & Documentation Lookup

Check local pre-split API files in `~/RobloxDocs/RobloxAPI/` first. Query one member at a time and do not read a full class file (large classes exceed 100 KB):

```bash
jq '.Members[] | select(.Name == "<MemberName>")' ~/RobloxDocs/RobloxAPI/classes/<ClassName>.json
```

Inspect `Security`, `Capabilities`, and `Tags` on every member before using it in code: reject any class or member tagged `Deprecated` or `Hidden` (check `deprecated-index.json` and `deprecated/<ClassName>.json`), and honor Script and `PluginOrOpenCloud` capability restrictions. In AgentRules projects, use `Get-RobloxApiMember.ps1` from AgentRules. For obsolescence checks, live web docs (`create.roblox.com/docs`), `http_get` allowlist rules, and Context7 fallback, read `references/api-lookup.md`.

---

## Core Coding Standards

These rules apply to ALL generated Roblox/Luau code.

### 1. Type Safety
- Use `--!strict` at the top of every new script.
- Annotate function parameters and return types, and define custom types with `type`.

### 2. Naming Conventions (Official Roblox Style)
- **PascalCase**: Classes, ModuleScripts, Constructors, Services (`CombatService`, `PlayerData`)
- **camelCase**: Variables, functions, parameters (`playerHealth`, `calculateDamage()`)
- **UPPER_SNAKE_CASE**: Constants (`MAX_HEALTH`, `DEFAULT_SPEED`)
- Spell out words fully and avoid abbreviations. Write `JsonTable`, not `JSONTable`.

### 3. Modern API Usage
- Use `task.spawn()`, `task.delay()`, `task.wait()`, and `task.cancel()` (not legacy `spawn()`, `delay()`, `wait()`).
- Always disconnect event connections in cleanup: `connection:Disconnect()`.
- Wrap fallible operations in `pcall()` or `xpcall()`.

### 4. Architecture Rules
- **Server authority**: All game state mutations happen on the server.
- Use **ModuleScripts** for shared logic and follow the Service (server) / Controller (client) pattern.
- Containers: Server logic → `ServerScriptService`; Client logic → `StarterPlayerScripts` or `StarterCharacterScripts`; Shared modules → `ReplicatedStorage`; Server-only data → `ServerStorage`; UI → `StarterGui`.
- For the starter script layout template, read `references/luau-fundamentals.md` (`Script Template`).

### 5. Error Handling
<!-- skilltest: prelude datastore; expect call-succeeded -->
```lua
local MAX_ATTEMPTS = 3
local canSave = false
local playerData: any = nil
local success = false
local result: any = nil

local function loadPlayerData(): boolean
    for attempt = 1, MAX_ATTEMPTS do
        success, result = pcall(function()
            return DataStoreService:GetDataStore("PlayerData"):GetAsync(key)
        end)
        if success then
            break
        end
        warn("[DataService] Failed to load data:", result)
        if attempt < MAX_ATTEMPTS then
            task.wait(attempt)
        end
    end

    if not success then
        -- Never fall back to defaults for persistent play: a later save would overwrite real data.
        -- Deny persistent play (kick the player) and exit while canSave remains false.
        return false
    end

    if result == nil then
        -- Confirmed absent key (successful read returned nil): initialize defaults here.
        playerData = {}
    else
        playerData = result
    end
    canSave = true
    return true
end

if not loadPlayerData() then
    return
end
```

### 6. Security (Always Apply)
- NEVER trust client-sent data — validate types, ranges, and permissions on server
- Keep sensitive logic in `ServerScriptService` (not visible to clients)
- Validate RemoteEvent arguments: check `typeof()`, ranges, and player state
- Rate-limit RemoteEvent calls from clients
- Never expose admin commands or server keys to ReplicatedStorage

---

## Response Guidelines

1. **Ask before building**: If the request is vague, ask clarifying questions about genre, scale, and target audience.
2. **Read before writing**: When Studio MCP is connected, read existing scripts and game tree before modifying.
3. **Small slices**: Generate 50–100 lines at a time for complex systems.
4. **Explain the why**: Comment non-obvious code and explain architectural decisions.
5. **Test path**: Suggest playtest steps and console checks.
6. **Migration-aware**: When touching existing code, check for legacy patterns and suggest migration if appropriate — but never force it. Incremental migration is acceptable.

---

## Knowledge Freshness Check

When this skill is invoked, read only the first 10 lines of `metadata.json` (never read the full file) and compare `last_updated` with today's date. If older than `update_interval_days` (default 7), warn the user once and continue with the task. NEVER auto-update without user approval. For full freshness logic, manual update steps, and export details, read `references/maintenance.md`.
