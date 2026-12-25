# blend2076

Playbook, agent skill, and steering rules for AI-assisted **Cyberpunk 2077** character, hair, garment, and hard-surface cyberware authoring using **Blender MCP**, **i-scene-cp77-gltf**, and **WolvenKit CLI** — built 100% from vanilla game donors and procedural Python scripts.

## Contents

- [`AGENTS.md`](AGENTS.md) — Auto-loaded agent entrypoint routing all sessions to the latest steering rules and skill playbook.
- [`STEERING.md`](STEERING.md) — Core guardrails, coordinate conventions, visual QA loop, and safety rules.
- [`skills/cp2077-blender-char/SKILL.md`](skills/cp2077-blender-char/SKILL.md) — End-to-end engineering skill covering basehead sculpting, hair kitbashing & hood cages, garment tailoring, UV texture baking, matte fabric PBR, hard-surface cyberware, zero-stretch ragdoll skinning, and WolvenKit packing.

## Prerequisites

- **Blender 5.x** with the official **Blender MCP** server enabled and the **Cyberpunk 2077 Blender Add-on (`i_scene_cp77_gltf`)** installed.
- **WolvenKit CLI** for vanilla `.archive` extraction, `.glb` export/import, and `.archive` packing.
- A local copy of *Cyberpunk 2077* for extracting vanilla donor meshes (never modify the game installation directory directly).

## Usage

1. Load [`STEERING.md`](STEERING.md) as workspace steering or read [`skills/cp2077-blender-char/SKILL.md`](skills/cp2077-blender-char/SKILL.md) before starting a Blender MCP character session.
2. Keep all working scripts, donor GLBs, baked textures, and renders in relative workspace folders (`glb/`, `scripts/`, `out_glb/`, `out_tex/`, `renders/`, `blend/`).
3. Follow the multi-angle visual render loop (`Front | 3/4 | Side | Back` + `Close-Up`) and run the automated ragdoll skinning audit before importing into WolvenKit.

## License

Unlicense — see [`LICENSE`](LICENSE).
