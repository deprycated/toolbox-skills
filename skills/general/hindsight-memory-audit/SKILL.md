---
name: hindsight-memory-audit
description: Review and reconcile general-purpose Hindsight memory for stale, duplicated, incorrect or unsupported facts, provenance errors and misleading derived summaries. Use for non-programming bank maintenance and retention review.
compatibility: Hindsight with memory listing, retention and lifecycle tools; verify available operations.
---

# General memory audit

For repository-specific reconciliation use hindsight-project-audit instead.

Default to read-only. Identify the authorized bank and audit scope, then inspect active raw facts, sources, document revisions, dependent observations and mental model contents. Compare claims to available authoritative sources or explicit user corrections. Distinguish evidence dates from extraction dates and acknowledge unavailable evidence. Do not promote historical context or an unverified claim into current truth.

| Finding | Proposed operation |
| --- | --- |
| Extraction misrepresents original evidence | Correct the raw fact in place, preserving provenance |
| Underlying fact changed | Retain a new sourced revision; verify, then reversibly invalidate old fact |
| Wrong provenance | Replace with correctly sourced fact; verify before retirement |
| Wrong document tags | Patch supported metadata after checking affected facts |
| Duplicate | Preserve unique evidence and retire redundant units |
| Stale derived observation | Curate underlying raw facts and inspect recomputed observation |
| Useful historical fact | Preserve with explicit historical scope |
| Unknown validity | Flag uncertainty; do not fabricate replacement |

Report IDs, evidence, proposed operations and coverage limitations before writes. Apply only approved operations, in small batches. Never use document deletion to retire an individual fact. If invalidation is unavailable, report the limitation instead of deleting records. Respect explicit removal requests and separately approved deletion procedures; reversible invalidation is not permanent erasure.

Read back every replacement before retiring predecessors. Verify actual active facts and relevant derived observations after changes. Refresh affected mental models only when authorized; inspect their saved queries and regenerated content, not just freshness flags. Record pending operations and failures. Do not claim completion when readback is unavailable.
