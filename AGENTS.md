# blend2076 — CP2077 Blender Character Authoring Agent Entrypoint

Before planning, sculpting, scripting, exporting, or packing any *Cyberpunk 2077* character, hair, garment, texture, or cyberware asset in this workspace, **automatically read and follow** the latest living docs in this repo:

1. [`STEERING.md`](STEERING.md) — Non-negotiable provenance, Blender MCP safety, coordinate/rig conventions, ragdoll stress-test gate, and WolvenKit packing guardrails.
2. [`skills/cp2077-blender-char/SKILL.md`](skills/cp2077-blender-char/SKILL.md) — Detailed engineering playbook and battle-tested patterns (baseheads, hair cards & hood cages, tailored outfits & collars, 3D-to-UV baking, matte cloth PBR, hard-surface cyberware, zero-stretch ragdoll skinning, and WolvenKit CLI import/packing).
3. [`README.md`](README.md) — Workspace directory layout and tool prerequisites.

## Continuous Learning Rule
- Whenever a build, render, ragdoll test, or WolvenKit pack uncovers a new pitfall, flag quirk, or better geometry/PBR technique, **update `STEERING.md` and `skills/cp2077-blender-char/SKILL.md` in the same session** so future runs inherit it automatically.
- Keep all committed docs 100% free of hardcoded local/absolute paths, usernames, personal emails, or secrets.
