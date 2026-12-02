# Toolbox Skills

A curated collection of reusable [Agent Skills](https://agentskills.io/) for software engineering and game development. Each skill packages task-specific instructions, references and, where useful, executable verification helpers. Install only what a project needs.

## Skill catalog

### Godot

Godot 4.x game development, with the imported technical collection targeting **Godot 4.7+** (upstream baseline 4.7.2). Includes GDScript, C#, 2D, 3D, mobile and automated verification.

| Skill | Purpose |
| --- | --- |
| [godot-core](skills/godot-core/SKILL.md) | Engine version, API lookup, project inspection, scene edits and smoke runs |
| [godot-architecture](skills/godot-architecture/SKILL.md) | Scene composition, resources, state machines and persistence |
| [godot-gdscript](skills/godot-gdscript/SKILL.md) | Typed GDScript and parser checks |
| [godot-csharp](skills/godot-csharp/SKILL.md) | C#/.NET integration and builds |
| [godot-testing-debug](skills/godot-testing-debug/SKILL.md) | Automated tests, diagnostics and debugging |
| [godot-code-review](skills/godot-code-review/SKILL.md) | Evidence-based review of correctness, architecture and runtime risks |
| [godot-ui](skills/godot-ui/SKILL.md) | Control nodes, containers, themes and responsive layout |
| [godot-input](skills/godot-input/SKILL.md) | Input actions, touch and controllers |
| [godot-2d](skills/godot-2d/SKILL.md) | 2D scenes, tilemaps and cameras |
| [godot-3d-gameplay](skills/godot-3d-gameplay/SKILL.md) | 3D controllers, cameras and level structure |
| [godot-3d-rendering](skills/godot-3d-rendering/SKILL.md) | Renderers, lighting, materials and graphics |
| [godot-animation](skills/godot-animation/SKILL.md) | AnimationPlayer, AnimationTree and tweens |
| [godot-physics](skills/godot-physics/SKILL.md) | Physics bodies, collisions and queries |
| [godot-mobile-web](skills/godot-mobile-web/SKILL.md) | Mobile constraints, lifecycle and browser considerations |
| [godot-export-ci](skills/godot-export-ci/SKILL.md) | Export presets, platform builds and CI |
| [godot-performance](skills/godot-performance/SKILL.md) | Profiling, optimization and threading |
| [godot-game-feel](skills/godot-game-feel/SKILL.md) | Player feedback, effects and responsiveness |

## Installation

Clone the toolbox and copy selected complete skill directories into a project's agent skill directory. For Oh My Pi (OMP), use `.agents/skills/` in the project root:

```sh
git clone https://github.com/deprycated/toolbox-skills.git
cd /path/to/your/project
mkdir -p .agents/skills
TOOLBOX=/absolute/path/to/toolbox-skills
cp -R "$TOOLBOX"/skills/godot-* .agents/skills/
```

This installs the coherent Godot collection. To install fewer skills, copy the corresponding directories by name. Keep the references and scripts with each skill; the core verification workflow expects sibling GDScript, C# and testing skills as applicable.

For Claude Code, use the project's `.claude/skills/` directory instead. For Codex and other Agent Skills clients, use their documented skill discovery directory. Restart or reload the agent if necessary. Pin the toolbox checkout to a reviewed commit for reproducible installations.

## Godot quick start

1. Install the project's intended Godot version and Python 3.9+ for the imported helper scripts. C# projects also need the appropriate .NET SDK.
2. Run the core helper from the project root to discover the engine:

   ```sh
   python3 .agents/skills/godot-core/scripts/run_godot.py version
   python3 .agents/skills/godot-core/scripts/project_inspect.py
   ```

3. Set `GODOT_EXE` explicitly if discovery selects the wrong executable.
4. Use the core skill with the relevant implementation skill. Confirm version-dependent APIs against the installed engine, run parser/build checks, import and smoke-test the project, then run its existing tests.
5. For UI, visual effects and mobile changes, verify on a rendered build or target device; headless checks are not a substitute.

The imported helpers are third-party code. Inspect them before execution and run them within the project's normal agent sandbox. These skills do not install Godot, export templates, testing plugins or mobile SDKs.

## Repository layout

```text
skills/
  <skill-name>/
    SKILL.md
    references/  # optional
    scripts/     # optional
licenses/
  EL4CTEO-godot-skills.txt
SOURCES.md
README.md
```

## Maintenance

- Prefer narrowly scoped skills with useful trigger descriptions.
- Keep project-specific requirements in the project's AGENTS.md, RULES.md and architecture documentation.
- Preserve upstream reference files, helper scripts, copyright notices and source revisions.
- Verify relative paths, YAML metadata and version assumptions before publishing an update.
- Avoid duplicate skills that prescribe competing workflows.
- Record upstream updates and local adaptations in [SOURCES.md](SOURCES.md).

## Attribution and licensing

The imported Godot skills are from [EL4CTEO/godot-skills](https://github.com/EL4CTEO/godot-skills), distributed under its [MIT license](licenses/EL4CTEO-godot-skills.txt). See [SOURCES.md](SOURCES.md) for the exact revision and local changes. No repository-wide license has been selected for original toolbox content.
