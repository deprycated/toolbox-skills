---
name: playwright-bdd
description: Use for user-visible behavior changes, acceptance scenarios and Playwright-BDD tests. Discover registered steps before writing Gherkin, approve changed scenarios, reuse backend fixtures and execute focused tests on the project's actual target.
---

# Playwright BDD

Read the project's AGENTS.md, RULES.md and relevant feature documentation first.
Discover the existing `defineBddConfig`, feature and step globs, fixture module,
package manager, target platform and test launcher. Follow project-specific
requirements. Do not introduce a second runner or configuration without need.

## 1. Decide whether scenarios change

Add or update scenarios for changed observable behavior, missing regression
coverage or an explicit scenario request. Reuse scenarios that already specify
the expected behavior. Do not rewrite scenarios for implementation-only
refactors, visual-only changes, tooling or documentation.

## 2. Discover before drafting

Use locked local dependencies and the project's existing export command.
For a Bun project without a wrapper, use:

```sh
bunx --no-install bddgen export --config path/to/playwright.config.ts
```

For other package managers use their local, no-download equivalent. Export
before drafting any new or changed scenarios, even if a cached list exists.
If export fails, fix the blocker or report it before authoring scenarios.
Read matching step implementations: exported patterns alone do not describe
their complete behavior.

- Reuse registered step patterns verbatim when their semantics match.
- Search all registered step files, including scoped patterns and overlapping
  expressions, before adding a step. Prefer parameterized domain steps and
  data tables; avoid redundant aliases and ambiguous registrations.
- Share implementations across genuinely distinct steps when appropriate.

Draft minimal complete flows with meaningful user-visible outcomes. Include
a short feature description and append new scenarios to existing files.
Avoid click-by-click setup and redundant availability checks.

Show the exact proposed Gherkin or unified diff and the target file path.
Obtain user approval before implementing or finalizing a plan that changes
scenarios. If no scenario changes are needed, continue without this gate.

## 3. Implement and use fixtures

Follow the existing fixture and step registration pattern, such as
`createBdd(test)` with the project's extended test object.

- Prepare unrelated Given preconditions via reusable backend fixtures when
  available. Set only scenario-specific overrides; use valid defaults for
  everything else.
- Use disposable accounts and isolated test databases. Positively verify the
  test environment before writes, validate overrides against domain rules,
  and clean up only resources owned by the scenario. Keep test-only fixture
  controls out of production. Never modify production or real user data.
- Exercise the actual behavior under test via its intended UI. Test
  registration, authentication or onboarding through that UI when these
  flows are themselves the subject. Backend setup must not execute the
  action being tested.
- If a needed fixture does not exist, extend the established fixture harness
  safely or report the blocker. Do not silently repeat long UI setup or
  introduce arbitrary state mutation endpoints.

For installed mobile applications (including Capacitor), use the real
installed app and the project's device/WebView fixture. Do not substitute
desktop Chromium, Vite, mobile viewport emulation or browser fixtures for
installed-app acceptance. Native Back, dialogs, resume and plugins need
device coverage. Browser applications use their actual browser target.

## 4. Generate and execute focused tests

Use the project's existing launcher, package manager and lockfile. Prefer
Bun for Bun projects; do not download unpinned test tooling. Example for a
Bun project without a wrapper (replace the paths and filters):

```sh
bunx --no-install bddgen --config path/to/playwright.config.ts
bunx --no-install playwright test --config path/to/playwright.config.ts --list feature.feature --grep "Scenario title"
bunx --no-install playwright test --config path/to/playwright.config.ts feature.feature --grep "Scenario title"
```

Use the selected platform's configuration consistently for export,
generation, listing and execution. Check that the selected tests match the
intended scenarios and are not empty. Run affected scenarios and relevant
regressions; run the full suite only on explicit request or a mandatory gate.

Treat missing/ambiguous steps and generation errors as failures. Re-export
after step-definition changes and inspect for duplicate registrations.
Do not hide failures with skips, retries or pass-with-no-tests. Run the
project's required unit, integration, type and architecture checks as well.
Report commands, selected scenarios, passed/failed/not run and blockers.
Never claim an unexecuted or wrong-platform test passed.
