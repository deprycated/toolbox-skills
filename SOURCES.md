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

## Toolbox-authored skill

- `godot-code-review`: local review workflow, not a verbatim third-party import. References the Godot documentation and the installed core/implementation skills.

## Playwright-BDD

- Upstream: https://github.com/vitalets/playwright-bdd
- Pinned revision: [45e2163247bb92ef6b6a253d9ef88ae15b9abb61](https://github.com/vitalets/playwright-bdd/tree/45e2163247bb92ef6b6a253d9ef88ae15b9abb61/skills/playwright-bdd).
- License: MIT; original copyright and permission notice in [licenses/vitalets-playwright-bdd.txt](licenses/vitalets-playwright-bdd.txt) and the installed skill directory.
- Scope: adapted `playwright-bdd` skill; no framework code, dependencies or test harness imported.
- Local adaptation: reusable version of the [LoamFall workflow](https://github.com/deprycated/loamfall/pull/315), with local locked tooling, mandatory step export and reuse, safe backend fixtures, scenario approval, focused execution and installed-device acceptance for mobile targets. Project-specific origins, commands and fixture implementations remain in the project.
- Validation: source and repository path review only; agent discovery and test execution not run.
