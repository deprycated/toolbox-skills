# Configuration and setup

The JSON bank template is a proposed portable Hindsight manifest, not an export of a live bank. The project profile is a separate toolbox convention, not a Hindsight API request. Adjust it to real repository paths and commands.

## Apply safely

1. Confirm installed server version and discover its bank template schema/import support. See [bank templates](https://hindsight.vectorize.io/1.1/developer/api/bank-templates) and [0.10 configuration](https://hindsight.vectorize.io/0.10/developer/configuration). The template uses the version-1 manifest shape; compatibility with any particular installed server must be checked.
2. Export existing configuration and save a private backup. Validate manifest against the installed schema and use the supported dry-run import. Never include a live token in commands or logs. If import is unsupported, translate the bank object to supported update_bank.config_updates fields and reconcile directives/models individually, without resetting unmentioned settings.
3. Preview the changes, including mental model ID/name collisions and tag scope. Apply with explicit approval; verify readback. Do not create duplicates on retries.
4. Test with disposable bank data: a current fact, a historical decision, a planned feature, a conflicting replacement, and an irrelevant session note. Check extracted units, tags, structured metadata, strict tag filtering, invalidation, derived observations and mental model synthesis.
5. Keep administrative tools restricted to the maintenance actor where possible. Normal coding agents need narrowly scoped retain/recall/reflect and reads. Server permissions enforce access; directives are prompts, not security controls.

## Defaults and rationale

Custom extraction emphasizes high-signal English facts; compare it with concise mode on representative data. Enable observations for synthesis, but prefer raw source facts for ordinary recall. A 3000-token default recall budget is a starting point, not a benchmark. Increase only for a justified task. Skepticism/literalism are soft reasoning preferences, not verification guarantees. Do not override provider/model, chunk size or concurrency globally without measuring the deployment.

Mental models use full regeneration with raw world/experience facts and exclude other models to limit recursive synthesis. No automatic refresh is enabled: refresh affected models after approved reconciliation and inspect content. Freshness describes inputs, not repository correctness. Change queries only when scope is wrong, not whenever code changes.

## Project integration

Put the profile in a project-owned location. Link the three skills from AGENTS.md as appropriate. For OMP and Codex, configure their supported Hindsight MCP connection separately; do not assume tool names, transport or authorization. Verify the selected bank each session. Store audit checkpoints outside the memory bank, ignored by Git if local, or in a durable approved CI store. Never claim a checkpoint survived if it cannot be loaded.

No live bank settings are changed by installing these files.
