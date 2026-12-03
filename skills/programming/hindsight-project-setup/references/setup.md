# Configuration and setup

The JSON bank template is a proposed portable Hindsight manifest, not an export of a live bank. The project profile is a separate toolbox convention, not a Hindsight API request. Adjust it to real repository paths and commands.

## Apply safely

1. Confirm installed server version and discover its bank template schema/import support. See [bank templates](https://hindsight.vectorize.io/1.1/developer/api/bank-templates) and [0.10 configuration](https://hindsight.vectorize.io/0.10/developer/configuration). The template uses the version-1 manifest shape; compatibility with any particular installed server must be checked.
2. Export existing configuration and save a private backup. Validate manifest against the installed schema and use the supported dry-run import. Never include a live token in commands or logs. If import is unsupported, translate the bank object to supported update_bank.config_updates fields and reconcile directives/models individually, without resetting unmentioned settings.
3. Preview the changes, including mental model ID/name collisions and tag scope. Apply with explicit approval; verify readback. Do not create duplicates on retries.
4. Test with disposable bank data: a current fact, a historical decision, a planned feature, a conflicting replacement, and an irrelevant session note. Check extracted units, tags, structured metadata, strict tag filtering, invalidation, derived observations and mental model synthesis.
5. Keep administrative tools restricted to the maintenance actor where possible. Normal coding agents need narrowly scoped retain/recall/reflect and reads. Server permissions enforce access; directives are prompts, not security controls.

## Provision new banks

Use [bank-template.json](bank-template.json) as the native manifest for a new software-project bank. It configures the bank, directives and mental model definitions; it does not copy memories or generated summaries from another project.

### Per-bank import (recommended on shared servers)

In the Control Plane, create a bank, enable **Import from template**, and paste the manifest. Choose a unique project bank ID. Alternatively use the API, with a bank ID containing only URL-safe characters. Set the server URL and authentication token in your shell using your deployment's normal secret handling.

```sh
# Run from this references directory. Set HINDSIGHT_URL and BANK_ID first.
# For authenticated deployments, set HINDSIGHT_API_KEY securely.
: "${HINDSIGHT_URL:?Set HINDSIGHT_URL}"
: "${BANK_ID:?Set BANK_ID to a new project bank ID}"
curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer ${HINDSIGHT_API_KEY:?Set API key}" \
  "${HINDSIGHT_URL%/}/v1/bank-template-schema"

curl --fail-with-body --silent --show-error \
  -X POST -H "Authorization: Bearer ${HINDSIGHT_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @bank-template.json \
  "${HINDSIGHT_URL%/}/v1/default/banks/${BANK_ID}/import?dry_run=true"
```

Check the dry-run result and confirm the target is the intended new bank before applying. Run the same POST with `dry_run=false` only after approval. For unauthenticated local deployments, omit the Authorization header rather than inventing a key. Import is an upsert: existing mental models are matched by ID and directives by name. Never assume that targeting an existing bank is harmless. Verify the applied overrides via the bank's export endpoint and inspect the mental models after they finish regenerating.

### Automatic default for new banks (dedicated project-memory servers)

Hindsight 0.10 documents the server environment variable `HINDSIGHT_API_DEFAULT_BANK_TEMPLATE`. It accepts a JSON-encoded version-1 manifest, not a filename. Generate the single-line value from the reviewed template:

```sh
export HINDSIGHT_API_DEFAULT_BANK_TEMPLATE="$(jq -c . bank-template.json)"
```

Pass that value to the Hindsight API process through its deployment environment (for Docker/Portainer, set the API container's environment variable and redeploy using your normal procedure). Merely exporting it in a host shell does not change an already running container. The setting is applied once when a bank is first created or implicitly initialized; it does not retroactively update existing banks. Template overrides take precedence over corresponding server defaults. Invalid manifests may be logged and ignored, so verify a newly created disposable bank rather than treating successful creation as proof of template application.

Use the server-wide default only if all newly created banks should follow this project-memory policy. On a shared personal/project server, prefer explicit per-bank import. Keep bank IDs, repository URLs, topic mappings and verification commands in the separate project profile, not the global template. Configure the agent connection to select the correct bank; templates do not enforce project isolation or schedule audits.

References: [Hindsight 0.10 bank templates](https://hindsight.vectorize.io/0.10/developer/api/bank-templates), [Hindsight 0.10 configuration](https://hindsight.vectorize.io/0.10/developer/configuration).

## Defaults and rationale

Custom extraction emphasizes high-signal English facts; compare it with concise mode on representative data. Enable observations for synthesis, but prefer raw source facts for ordinary recall. A 3000-token default recall budget is a starting point, not a benchmark. Increase only for a justified task. Skepticism/literalism are soft reasoning preferences, not verification guarantees. Do not override provider/model, chunk size or concurrency globally without measuring the deployment.

Mental models use full regeneration with raw world/experience facts and exclude other models to limit recursive synthesis. No automatic refresh is enabled: refresh affected models after approved reconciliation and inspect content. Freshness describes inputs, not repository correctness. Change queries only when scope is wrong, not whenever code changes.

## Project integration

Put the profile in a project-owned location. Link the three skills from AGENTS.md as appropriate. For OMP and Codex, configure their supported Hindsight MCP connection separately; do not assume tool names, transport or authorization. Verify the selected bank each session. Store audit checkpoints outside the memory bank, ignored by Git if local, or in a durable approved CI store. Never claim a checkpoint survived if it cannot be loaded.

No live bank settings are changed by installing these files.
