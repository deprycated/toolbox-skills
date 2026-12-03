---
name: hindsight-bank-setup
description: Set up a Hindsight memory bank for general-purpose research, personal organization or knowledge work. Use for bank template selection, onboarding and safe configuration review outside software repository workflows.
compatibility: Hindsight with bank templates or equivalent bank configuration APIs; verify the installed schema.
---

# General memory bank setup

Identify the purpose, owner, bank ID, language, sensitivity and access boundaries. Keep unrelated users and purposes isolated. Choose a bank deliberately; tags are not access control. Use the programming-specific hindsight-project-setup skill instead for source-code and repository memory.

Review [bank-template.json](references/bank-template.json) and adapt its missions and retention scope to the approved use case. Do not retain secrets, credentials, incidental private details or sensitive information without an explicit need and authorization. Keep configuration and credentials separate.

Use the installed server's [bank template API](https://hindsight.vectorize.io/0.10/developer/api/bank-templates). Fetch the live schema, preview the import with dry_run=true, inspect overrides, and apply only with approval. The import may create or update a bank. Export existing settings before modifying an existing bank; do not overwrite unrelated settings. The Control Plane can also import a template during bank creation.

For dedicated servers only, consider the documented HINDSIGHT_API_DEFAULT_BANK_TEMPLATE environment variable. It takes JSON rather than a filename and affects newly initialized banks, not existing ones. On a shared instance, prefer per-bank template imports.

Test retention, recall and invalidation on disposable non-sensitive facts. Read back the applied settings and inspect extracted facts. Do not infer success from a successful import alone. Use hindsight-memory for ordinary knowledge work and hindsight-memory-audit for maintenance.
