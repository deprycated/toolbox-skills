# Audit procedure

## Scope and checkpoint

Pin full repository SHA, bank ID, branch and review time. Load prior successful SHA, source memory IDs, update timestamps or content hashes, pending findings and dependent checks. If the interface does not filter by time, page the active list and compare locally. Git diff identifies changed/removed paths; map paths to topics and explicit source_paths metadata. Also inspect new or edited memories, pending findings, contradictions, provenance mismatches and affected observations/models. Periodically review the whole bank (weekly incremental and monthly broader review are suggested, not mandatory). A merge hook can mark affected topics for review, not silently rewrite memory.

## Lifecycle decision table

| Finding | Operation |
|---|---|
| Original evidence extracted incorrectly | update_memory, preserve original provenance |
| Implementation changed | Retain new revision, verify, then invalidate previous source |
| Incorrect document tags | Patch document if supported; inspect effects on all associated facts |
| Incorrect provenance metadata | Retain correctly sourced replacement, verify, then invalidate old |
| Stale derived observation | Curate underlying raw facts; verify recomputed observation |
| Duplicate | Preserve unique evidence and invalidate redundant source |
| Useful historical decision | Preserve with explicit historical context |
| Planned feature implemented | Retain current implementation; retire obsolete planning guidance |
| Uncertain claim | Investigate or flag; do not fabricate replacement |

Invalidation is preferred to destructive deletion. If unsupported, leave records unchanged and report the blocker. Verify every write after partial failures. Do not use document deletion to retire individual facts. For legacy bundles, map every substantive source to a verified replacement, preserve unique historical evidence and only retire the covered units; never invalidate a whole bundle merely because some facts overlap. Document and memory counts differ.

## Report and verification

For each finding record full source and observation IDs, canonical key/document, old and new SHA, evidence paths/lines, classification, action and proposed replacement. Include coverage counts, exact vs semantic duplicates, access gaps, pending findings and whether tests/live environments were actually checked.

After approved writes, read active facts again, check extracted content, correct scope and structured provenance, and verify old facts are excluded from recall. Inspect affected observations and full mental model contents, not only freshness. Refresh affected models; read back the actual query if modified. Model summaries are fallible. Unverified outputs or queued operations remain pending. A checkpoint should distinguish successful review from completed remediation.

Suggested checkpoint structure (toolbox convention, not API payload):

```json
{
  "bank_id": "project-example",
  "repository": "owner/repository",
  "branch": "main",
  "last_successful_review_sha": "<full-sha>",
  "reviewed_at": "<ISO-8601>",
  "source_facts": {},
  "pending_findings": [],
  "pending_observation_checks": [],
  "pending_model_refreshes": []
}
```

Store source fact entries keyed by full ID with updated_at/content hash and source paths. Do not put bank contents or credentials in a public repo. If durable checkpoint storage is unavailable, use prior audit reports when available and state the limitation.
