# API & Documentation Lookup Reference

### Priority 1: Local API Reference (`~/RobloxDocs/`)

**Always check local files first** — they are pre-split and require no network. Measured on
**0.748.0.7481526**: the full dump is **8,798,639 bytes**; the **960** split class files run
**101 B min, 2,065 B median, 4,887 B mean, 106,393 B max** (~0.02% of the dump per typical class).

```bash
# Portable size check (macOS/Linux/Windows; avoid `stat -f %z`, which misreports symlinks/Linux)
python3 -c "import os,glob,statistics as s; d=os.path.expanduser('~/RobloxDocs/RobloxAPI'); \
z=sorted(os.path.getsize(f) for f in glob.glob(d+'/classes/*.json')); \
print('dump', os.path.getsize(os.path.realpath(d+'/dumps/latest.json')), 'B | n', len(z), \
'min', z[0], 'median', int(s.median(z)), 'mean', int(s.mean(z)), 'max', z[-1])"

# Query one member. Do not read a full class file (large classes exceed 100 KB).
# Use jq below. AgentRules projects can also use Get-RobloxApiMember.ps1 from AgentRules.
jq '.Members[] | select(.Name == "<MemberName>")' ~/RobloxDocs/RobloxAPI/classes/<ClassName>.json
cat ~/RobloxDocs/RobloxAPI/service-index.json
cat ~/RobloxDocs/RobloxAPI/deprecated-index.json
ls ~/RobloxDocs/RobloxAPI/classes/ | grep -i <keyword>
grep -l '"<PropertyName>"' ~/RobloxDocs/RobloxAPI/classes/*.json
```

**Obsolescence check:** Read `updatedAt` OR `checkedAt` (older installs may lack `checkedAt`) from
`~/RobloxDocs/RobloxAPI/.current-version`:
```bash
cat ~/RobloxDocs/RobloxAPI/.current-version
```
If older than 7 days or missing, **fall back to Priority 2** and offer to refresh (never
background or auto-run without user approval):
```bash
~/RobloxDocs/scripts/roblox-api-monitor.sh                      # macOS, Linux, WSL, Git Bash
python "%USERPROFILE%\RobloxDocs\scripts\roblox-api-monitor.py"    # Windows without bash
```
If `~/RobloxDocs` does not exist, point the user to the installer's `--docs-only` (`-DocsOnly`) flag.

### Priority 2: Live Web Sources (Fallback)

| Resource | URL | Use For |
|----------|-----|--------|
| **LLM docs index** | `https://create.roblox.com/docs/llms.txt` | Browse all available doc pages by topic |
| **Full docs (single file)** | `https://create.roblox.com/docs/llms-full.txt` | Comprehensive single-file reference |
| **Per-page markdown** | `https://create.roblox.com/docs/en-us/{path}.md` | Read specific doc pages in clean markdown |
| **Engine API index** | `https://create.roblox.com/docs/reference/engine/llms.txt` | Luau API classes, methods, events |
| **Open Cloud API index** | `https://create.roblox.com/docs/cloud/llms.txt` | **Primary discovery** for all Cloud REST API: features, domains, guides, auth |
| **OpenAPI spec (raw)** | `https://create.roblox.com/docs/cloud/openapi.json` | Machine-readable OpenAPI spec for MCP/code-gen tools |
| **Deprecated API check** | `https://robloxapi.github.io/ref/class/<Name>.html` | Visual deprecated member check |

> **`http_get` allowlist**: only `create.roblox.com/docs` and `github.com/Roblox/libmp` ending in
> `.md` or `llms.txt` (`llms-full.txt`, `openapi.json`, `robloxapi.github.io` are rejected — use
> the host fetch tool or `curl`; read LibMP via `raw.githubusercontent.com`). Use `query` to save tokens.

### Lookup Workflow
1. Check the matching **reference file** (Routing Table) and, when MCP is connected, `get_roblox_skill`.
2. Query the single member in **`~/RobloxDocs/RobloxAPI/classes/<Name>.json`** (`Security`, `Capabilities`, `Tags`) with `jq` (or `Get-RobloxApiMember.ps1` in AgentRules). Do not read the full class file.
3. Fetch per-page markdown (`https://create.roblox.com/docs/en-us/{path}.md`) or browse `llms.txt`.
4. For **Open Cloud / REST**, check `https://create.roblox.com/docs/cloud/llms.txt` (call via `open_cloud_invoke` from MCP — no API key needed).
5. **Fallback**: Context7 (`resolve-library-id` → `query-docs`, or `npx ctx7@latest library "Roblox"` → `docs <id> "<question>"`).
6. If still unclear, ask the user before proceeding.

> **Important**: Engine APIs (`game:GetService()`) and Open Cloud REST APIs (`x-api-key` /
> `open_cloud_invoke`) are **completely separate systems**. For deprecations, check
> `deprecated-index.json` → `deprecated/<ClassName>.json` → `robloxapi.github.io/ref` → Context7 (`resolve-library-id` → `query-docs`).
