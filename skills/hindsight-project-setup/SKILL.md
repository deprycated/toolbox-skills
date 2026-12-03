---
name: hindsight-project-setup
description: Configure a reusable Hindsight memory bank for a software project, including retention, observations, reflection, provenance and mental models. Use for new projects or reviewing existing memory configuration.
compatibility: Hindsight with bank templates or equivalent bank configuration APIs; verify installed server schema and permissions.
---

# Project memory setup

Read project instructions and identify repository, canonical branch, bank ID, server version, available tools and owner-approved write scope. One bank per project is the default; do not mix unrelated projects or assume tags are security boundaries.

Use [bank-template.json](references/bank-template.json) as a starting point. Read [configuration and setup](references/setup.md) before applying it. Inspect the existing bank first. Export its configuration and compare settings, directive names and mental model IDs. Never apply or reset a live bank merely because a skill is loaded.

Keep project-specific identity, paths, topic mapping, verification commands and exceptions in a reviewed project profile. Do not put credentials in the profile. See [project-profile.example.json](references/project-profile.example.json).

Prefer concise, independently replaceable source documents, with metadata separate from fact text. Use sibling skills hindsight-project-memory for ordinary work and hindsight-project-audit for reconciliation.

Dry-run the import against the installed schema and a disposable bank first. Report unsupported fields, proposed changes and any cost or recall trade-offs. Apply only after approval. Read back the applied configuration and verify representative retention, recall and generated summaries; do not confuse success responses with semantic correctness.
