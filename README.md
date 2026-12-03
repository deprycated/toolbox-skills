# Toolbox Skills

A curated collection of reusable [Agent Skills](https://agentskills.io/) for software engineering, game development and general knowledge work. Each skill packages task-specific instructions, references and, where useful, executable verification helpers. Install only what a project needs.

## Credits and upstream projects

This toolbox is a curated distribution, not the original author of the third-party skills. Credit for the imported Godot instructions, examples and verification helpers belongs to their upstream maintainers and contributors.

| Original project | Author / contributors | Included skills | License |
| --- | --- | --- | --- |
| [EL4CTEO/godot-skills](https://github.com/EL4CTEO/godot-skills) | [EL4CTEO](https://github.com/EL4CTEO) and [contributors](https://github.com/EL4CTEO/godot-skills/graphs/contributors) | 16 Godot skills, including bundled scripts and references | [MIT](licenses/EL4CTEO-godot-skills.txt) |
| [toolbox-skills](https://github.com/deprycated/toolbox-skills) | [deprycated](https://github.com/deprycated) | Toolbox-authored `godot-code-review`, Hindsight project and general memory skills and integration | See licensing below |

The imported collection is pinned to [`f70997e`](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283). Please visit the original repository for the full collection, upstream updates and issue reporting.

## Skill catalog

### Programming: Godot

Godot 4.x game development, with the imported technical collection targeting **Godot 4.7+** (upstream baseline 4.7.2). Includes GDScript, C#, 2D, 3D, mobile and automated verification.

| Skill | Purpose | Original source |
| --- | --- | --- |
| [godot-core](skills/programming/godot-core/SKILL.md) | Engine version, API lookup, project inspection, scene edits and smoke runs | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-core) (adapted) |
| [godot-architecture](skills/programming/godot-architecture/SKILL.md) | Scene composition, resources, state machines and persistence | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-architecture) |
| [godot-gdscript](skills/programming/godot-gdscript/SKILL.md) | Typed GDScript and parser checks | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-gdscript) |
| [godot-csharp](skills/programming/godot-csharp/SKILL.md) | C#/.NET integration and builds | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-csharp) |
| [godot-testing-debug](skills/programming/godot-testing-debug/SKILL.md) | Automated tests, diagnostics and debugging | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-testing-debug) |
| [godot-code-review](skills/programming/godot-code-review/SKILL.md) | Evidence-based review of correctness, architecture and runtime risks | Toolbox original |
| [godot-ui](skills/programming/godot-ui/SKILL.md) | Control nodes, containers, themes and responsive layout | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-ui) |
| [godot-input](skills/programming/godot-input/SKILL.md) | Input actions, touch and controllers | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-input) |
| [godot-2d](skills/programming/godot-2d/SKILL.md) | 2D scenes, tilemaps and cameras | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-2d) |
| [godot-3d-gameplay](skills/programming/godot-3d-gameplay/SKILL.md) | 3D controllers, cameras and level structure | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-3d-gameplay) |
| [godot-3d-rendering](skills/programming/godot-3d-rendering/SKILL.md) | Renderers, lighting, materials and graphics | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-3d-rendering) |
| [godot-animation](skills/programming/godot-animation/SKILL.md) | AnimationPlayer, AnimationTree and tweens | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-animation) |
| [godot-physics](skills/programming/godot-physics/SKILL.md) | Physics bodies, collisions and queries | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-physics) |
| [godot-mobile-web](skills/programming/godot-mobile-web/SKILL.md) | Mobile constraints, lifecycle and browser considerations | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-mobile-web) |
| [godot-export-ci](skills/programming/godot-export-ci/SKILL.md) | Export presets, platform builds and CI | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-export-ci) |
| [godot-performance](skills/programming/godot-performance/SKILL.md) | Profiling, optimization and threading | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-performance) |
| [godot-game-feel](skills/programming/godot-game-feel/SKILL.md) | Player feedback, effects and responsiveness | [EL4CTEO](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283/skills/godot-game-feel) |

### Programming: Hindsight project memory

Reusable workflows for project-scoped agent memory, independent of language and framework.

| Skill | Purpose |
| --- | --- |
| [hindsight-project-setup](skills/programming/hindsight-project-setup/SKILL.md) | Portable bank configuration, project profile, safe onboarding |
| [hindsight-project-memory](skills/programming/hindsight-project-memory/SKILL.md) | Task-scoped recall, durable retention and provenance |
| [hindsight-project-audit](skills/programming/hindsight-project-audit/SKILL.md) | Incremental auditing, lifecycle reconciliation and granular migration |

The setup skill includes a [bank template](skills/programming/hindsight-project-setup/references/bank-template.json) and [project profile example](skills/programming/hindsight-project-setup/references/project-profile.example.json). These are toolbox-authored defaults, not a live bank export. Verify the installed Hindsight schema and dry-run before applying.

### General: Hindsight

| Skill | Purpose |
| --- | --- |
| [hindsight-bank-setup](skills/general/hindsight-bank-setup/SKILL.md) | General-purpose bank setup and [native template](skills/general/hindsight-bank-setup/references/bank-template.json) |
| [hindsight-memory](skills/general/hindsight-memory/SKILL.md) | Scoped recall, retention and evidence for general knowledge work |
| [hindsight-memory-audit](skills/general/hindsight-memory-audit/SKILL.md) | General fact reconciliation, lifecycle and summary verification |

Choose the programming-specific Hindsight workflow for repository memory and the general workflow for other knowledge work. Do not activate both for the same task.

## Installation

Clone the toolbox and copy selected complete skill directories into a project's agent skill directory. For Oh My Pi (OMP), use `.agents/skills/` in the project root:

```sh
git clone https://github.com/deprycated/toolbox-skills.git
cd /path/to/your/project
mkdir -p .agents/skills
TOOLBOX=/absolute/path/to/toolbox-skills
cp -R "$TOOLBOX"/skills/programming/godot-* .agents/skills/
```

This installs the coherent Godot collection. To install fewer skills, copy the corresponding directories by name. Keep the references and scripts with each skill; the core verification workflow expects sibling GDScript, C# and testing skills as applicable.

For Claude Code, use the project's `.claude/skills/` directory instead. For Codex and other Agent Skills clients, use their documented skill discovery directory. Restart or reload the agent if necessary. Pin the toolbox checkout to a reviewed commit for reproducible installations.

### General-purpose skills

```sh
cp -R "$TOOLBOX"/skills/general/hindsight-* .agents/skills/
```

Copy individual skill directories, not the category folder itself. Installed skill names and sibling locations are unchanged. If updating an existing installation, replace the existing named skill directories rather than installing a duplicate copy.

## Hindsight quick start

Copy the three complete skill directories into the appropriate agent skill directory, for example:

```sh
cp -R "$TOOLBOX"/skills/programming/hindsight-project-* .agents/skills/
```

Connect the agent to Hindsight separately, choose a project-scoped bank and use the setup skill to review the template and project profile. Use the memory skill for everyday repository tasks and the audit skill for approved reconciliation. Installation alone does not provision or modify a bank.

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
  programming/
    <skill-name>/
      SKILL.md
      references/  # optional
      scripts/     # optional
  general/
    <skill-name>/
      SKILL.md
      references/  # optional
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

The 16 imported Godot skills are distributed under the upstream [MIT license](licenses/EL4CTEO-godot-skills.txt). Copyright © 2026 EL4CTEO. Original copyright and permission notices are retained.

The toolbox adapts the routing table of `godot-core` to match the available skills. The other imported files retain their upstream content. The `godot-code-review` and Hindsight project and general skills are toolbox-authored workflows, not upstream imports.

See [SOURCES.md](SOURCES.md) for precise provenance, scope, revision and local changes. No repository-wide license has been selected for original toolbox content.

Thanks to the upstream maintainers and contributors for making these skills available, and to the [Godot Engine community](https://github.com/godotengine/godot) and [documentation contributors](https://github.com/godotengine/godot-docs) for the engine and technical references. Godot itself is not bundled with this toolbox.
