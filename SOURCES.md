# Sources and provenance

## Godot technical collection

- Upstream: https://github.com/EL4CTEO/godot-skills
- Pinned revision: [f70997e613723fffd6048efaa4698f6c74a38283](https://github.com/EL4CTEO/godot-skills/tree/f70997e613723fffd6048efaa4698f6c74a38283)
- Upstream license: MIT; original copyright and permission notice in [licenses/EL4CTEO-godot-skills.txt](licenses/EL4CTEO-godot-skills.txt).
- Upstream stated engine baseline: Godot 4.7.2; verify against the installed engine.
- Imported: `godot-core`, `godot-architecture`, `godot-gdscript`, `godot-csharp`, `godot-testing-debug`, `godot-ui`, `godot-input`, `godot-2d`, `godot-3d-gameplay`, `godot-3d-rendering`, `godot-animation`, `godot-physics`, `godot-mobile-web`, `godot-export-ci`, `godot-performance`, `godot-game-feel`.
- Scope: complete selected skill directories (SKILL.md, references and scripts), not the upstream installer, plugins or test harness.
- Local adaptation: the core skill's routing table lists only skills included here and adds the toolbox review skill. Other imported files retain upstream content.
- Validation: upstream tree comparison and catalog/path checks; the upstream engine test suite has not been executed in this toolbox.

## Toolbox-authored skills

- `godot-code-review`: local review workflow, not a verbatim third-party import. References the Godot documentation and the installed core/implementation skills.

- `hindsight-project-setup`, `hindsight-project-memory`, `hindsight-project-audit`: original toolbox workflows based on project-memory maintenance experience. No upstream skill files copied.
- Technical references: [Hindsight project](https://github.com/vectorize-io/hindsight), [0.10 configuration](https://hindsight.vectorize.io/0.10/developer/configuration), [bank templates](https://hindsight.vectorize.io/1.1/developer/api/bank-templates). Configuration fields were checked against the exposed MCP tool schema; the proposed manifest has not been imported into a running bank. Version compatibility and extraction behavior require local validation.

- General-purpose `hindsight-bank-setup`, `hindsight-memory`, and `hindsight-memory-audit`: toolbox-authored non-repository workflows. The general template follows the documented [Hindsight 0.10 bank-template format](https://hindsight.vectorize.io/0.10/developer/api/bank-templates); live import not tested.
- Repository layout: programming and general categories contain complete skill directories. Imported Godot blobs and upstream paths in attribution remain unchanged.
