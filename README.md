# Roblox VFX Creator

A reusable skill for turning a video or image reference into a Roblox Studio VFX plan and implementation. It decomposes timing, silhouette, colour and motion into layers, maps them onto emitters, beams, trails and meshes, and iterates against the reference. It labels uncertain observations rather than inventing visual details.

## Install

Copy this repository's contents into a folder named `roblox-vfx-creator` under your project's `.agents/skills/` for Codex, or `.claude/skills/` for Claude Code. Keep `SKILL.md` and its supporting files together, preserving their names and relative paths. Restart or refresh the agent session if the skill is not discovered. The common SKILL.md format was checked against the official Codex and Claude skill documentation; runtime discovery has not yet been tested.

## Use

Give the agent a reference video (or link, clip or frames), desired effect, target platform and any constraints. Ask it to use the Roblox VFX Creator skill. If the reference cannot be viewed, provide key frames and timestamps rather than guessing. The agent should produce an actionable layer and timing plan, then build and test it in Studio where authorized.

## Research and limitations

The inventory captures observed properties and numeric asset references from the collected Studio scene, not every Marketplace asset. `Coverage.md` describes the scope and exclusions. `Inventory.html`, `Asset-index.csv` and the object/relationship files retain occurrence context. A texture ID is not a Toolbox model listing ID; availability, permissions, alpha and appearance may require verification. Script-source IDs, runtime-generated references and nonnumeric built-ins are excluded from the reported index. Do not execute scripts from untrusted Toolbox models.
