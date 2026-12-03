---
name: hindsight-project-audit
description: Audit, reconcile and migrate Hindsight project memory against current repository source, provenance and derived mental models. Use for stale-memory review, post-merge reconciliation, duplicate cleanup and canonical document migration.
compatibility: Hindsight with memory listing, retention and lifecycle tools; check installed capabilities before applying changes.
---

# Project memory audit

Default to read-only. Read project instructions, bank profile and [audit procedure](references/audit-procedure.md). Pin the canonical branch HEAD. Inventory active source facts, document revisions, dependent observations and mental model contents. Use a trusted prior checkpoint to focus on new or changed memories and paths; fall back to a broader review if access or history is incomplete.

Compare relevant claims with executable source, accepted ADRs, tests and actual workflows. Distinguish inspected tests from executed tests. Identify extraction errors, implementation drift, metadata errors, duplication, historical knowledge, missing facts and uncertain claims. Report proposed operations and evidence before writes. Do not infer completion from an open PR, successful retain or fresh model flag.

Apply only approved operations, in small batches. Retain replacement facts with new provenance, verify actual extraction and coverage, then reversibly invalidate old source facts. Correct extraction errors in place only when original evidence was misrepresented. Derived observations must be reconciled via their source facts. No permanent deletion by default. Verify after errors because a batch can partially succeed.

Refresh affected mental models after reconciliation, inspect actual source queries and generated summaries, and report pending operations. Persist a trustworthy checkpoint outside the bank only when the corresponding review is complete. Do not hide access limitations or advance checkpoints on failed reviews.
