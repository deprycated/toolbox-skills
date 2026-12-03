# Canonical records

One document per independently replaceable fact or tightly coupled invariant. A topic tag is an index, not a document boundary. Use stable semantic keys such as canonical/rpc/compatibility, canonical/persistence/optimistic-locking or canonical/testing/runner. Use a unique physical document ID for each revision; do not reuse IDs if the server overwrites previous evidence.

Illustrative retain payload (replace all placeholders with observed values and check the installed tool schema):

```json
{
  "bank_id": "project-example",
  "document_id": "canonical/rpc/compatibility@<full-commit-sha>",
  "content": "Gameplay RPC requests with incompatible protocol versions are rejected before accessing player state.",
  "context": "Verified current project implementation",
  "tags": ["canonical-main", "topic:rpc", "status:implemented"],
  "metadata": {
    "canonical_key": "canonical/rpc/compatibility",
    "source_commit": "<full-commit-sha>",
    "source_branch": "main",
    "source_paths": "[\"src/api/protocol.ts\",\"tests/protocol.test.ts\"]",
    "verified_on": "<YYYY-MM-DD>",
    "classification": "current-state",
    "supersedes": "[]"
  }
}
```

The example is not a claim about a real project. Adapt branch and tags to project policy. If several revisions at the same commit are needed, add a unique revision suffix. Arrays in string-valued metadata are serialized JSON; validate round trips. Store provenance in metadata, not extra fact sentences. Do not label unmerged branch work canonical-main.

Use classification current-state, decision, historical, planned or experience. Distinguish extraction time, original event time and verification date. A historical decision remains useful when its scope and rationale are explicit. Tests are evidence of intended behavior when inspected; only execution establishes a result.

List or search active facts and document revisions before retention. Check actual extracted units and IDs after retention; even a named exact strategy may extract multiple units or translate text. Only use a strategy known to exist in the target bank. Correct extraction errors in place; retire redundant provenance-only units only with approval and after checking metadata remains on substantive facts. Keep unique historical evidence. Never assume a generated observation is an independent source.
