# blend2076 — CP2077 Blender Character Authoring Agent Entrypoint

Before planning, sculpting, scripting, exporting, or packing any *Cyberpunk 2077* character, hair, garment, texture, or cyberware asset in this workspace, **automatically read and follow** the latest living docs in this repo:

1. [`STEERING.md`](STEERING.md) — Non-negotiable provenance, Blender MCP safety, coordinate/rig conventions, ragdoll stress-test gate, WolvenKit packing guardrails, and host timeshare rules.
2. [`skills/cp2077-blender-char/SKILL.md`](skills/cp2077-blender-char/SKILL.md) — Detailed engineering playbook and battle-tested patterns (baseheads, hair cards & hood cages, tailored outfits & collars, 3D-to-UV baking, matte cloth PBR, hard-surface cyberware, zero-stretch ragdoll skinning, and WolvenKit CLI import/packing).
3. [`README.md`](README.md) — Workspace directory layout and tool prerequisites.

## Multi-Agent Host Timeshare (`cp_lock.ps1`)
All local CP2077 workspaces (`cb2076`, `cb2078`, `cb2079`, `2076-chars`, `2076-voices`) share `%LOCALAPPDATA%\cp_broker` via `..\cp-devkit\tools\cp_lock.ps1` (see `../cp-devkit/docs/TIMESHARE_ARCHITECTURE.md`):
- **Blender MCP interactive sessions:** Acquire `-LockProfile blender_mcp_session` (`..\cp-devkit\tools\cp_lock.ps1 hold -LockProfile blender_mcp_session -Worktree "." -AcquireTimeoutSeconds 600 -MaxRunSeconds 900`) before using `blender_blender` MCP tools, and release immediately after your modeling/render pass completes.
- **Headless CPU Blender builds:** Prefer `blender --background --python <script>` under `-LockProfile blender_headless_cpu` so batch builds run in parallel with live game tests in sibling repos (and unimpeded during human play).
- **WolvenKit CLI export/import/pack:** Wrap with `..\cp-devkit\tools\cp_lock.ps1 run -LockProfile wkit_export_import -Worktree "." -AcquireTimeoutSeconds 600 -MaxRunSeconds 900`.
- **No nested lock deadlocks:** Release any `blender_mcp_session` `hold` lease before invoking `cp_lock.ps1 run` for `wkit_export_import` or `gitl_live_test`. Respect `HUMAN_PAUSE` (exit `20`) and Option 1 direct-launch unmanaged `Cyberpunk2077.exe` + 30s post-exit human cooldown (`human_activity.json`, exit `21`).

## Continuous Learning Rule
- Whenever a build, render, ragdoll test, or WolvenKit pack uncovers a new pitfall, flag quirk, or better geometry/PBR technique, **update `STEERING.md` and `skills/cp2077-blender-char/SKILL.md` in the same session** so future runs inherit it automatically.
- Keep all committed docs 100% free of hardcoded local/absolute paths, usernames, personal emails, or secrets.

## Runtime Coexistence & Pre-Commit Hygiene
- **Antigravity vs Kimi Coexistence:** See `../cp-devkit/AGENTS.md` and `../cp-devkit/.kimi/README.md`. Antigravity uses `~/.gemini/config` + `../cp-devkit/{skills,agents,rules}`; Kimi Code uses `~/.kimi-code` + `../cp-devkit/.kimi`. Use only the paths belonging to your current runtime and never modify the other runtime's config. In Kimi `/skill:pi` runs, each fresh `pi-author` self-tests atomic probes and self-checks contact sheets first via `Read`, while `pi-verify` runs the final sign-off gate.
- **Pre-Commit Hygiene Gate:** Run `powershell.exe -NoProfile -ExecutionPolicy Bypass -File ..\cp-devkit\tools\check_repo_hygiene.ps1 -RepoRoot .` before committing or pushing (also enforced automatically on staged commits by the managed `.git/hooks/pre-commit` hook).
