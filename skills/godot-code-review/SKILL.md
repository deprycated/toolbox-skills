---
name: godot-code-review
description: Review Godot 4.x GDScript, C#, scenes and resources for correctness, architecture, lifecycle, performance and test regressions. Use for code review, pull requests, bug audits and pre-release checks.
compatibility: Godot 4.x; use the project's installed engine and existing verification tools.
---

# Godot code review

## Establish context

Read project instructions, architecture, the proposed diff and affected callers. Identify engine version, renderer, platform, scripting language and test framework. Use the sibling godot-core skill for engine API lookup and the appropriate implementation skill for unfamiliar code.

## Review checklist

- Correctness: check actual API signatures, node paths, input actions, resource UIDs, scene dependencies, null handling and invalid state transitions.
- Lifecycle: inspect scene entry/exit, deferred work, signals, timers, tweens and callbacks that may outlive their owner. Check actual ownership; do not assume every signal requires manual disconnection.
- Architecture: preserve existing module boundaries; avoid global state, redundant autoloads and duplicated domain logic. Check that shared Resource mutation is intentional.
- Physics and timing: use the appropriate callback for physics and frame updates; account for pause, time scale and variable frame rates. Verify gameplay timers and asynchronous cancellation where applicable.
- Persistence: check schema changes, migration, interrupted writes, invalid input and backwards compatibility when saves are affected.
- Performance: flag expensive per-frame work, unnecessary allocations, repeated loading and unbounded growth only with a credible execution path. Profile before proposing speculative optimization.
- UI and mobile: inspect focus, touch input, anchors/containers, safe areas, orientation, suspension/resume and device-specific assumptions when relevant.
- Tests: prefer deterministic rule tests, scene integration tests for wiring and regressions, and device checks for touch/rendering. Follow the existing project test framework rather than adding another by default.

## Verify findings

Run the smallest relevant parser/build check and regression tests, then smoke-test changed scenes when possible. Use the sibling godot-core and godot-testing-debug skills. Check the installed engine's API before calling an API deprecated or invalid. Follow the project's own Godot version and conventions; see the [official GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html).

Headless runs do not establish rendering quality or mobile usability. Record what was actually executed and what remains unverified. Do not silently install addons, alter project settings or modify files during review unless asked.

## Report

Lead with findings ordered by severity. For each, provide file and line, observable failure or concrete risk, reasoning, and a minimal proposed correction. Separate confirmed defects from hypotheses and optional improvements. If no findings are supported, state that explicitly and list verification gaps.
