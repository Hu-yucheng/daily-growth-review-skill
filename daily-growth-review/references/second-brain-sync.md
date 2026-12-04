# Second Brain Sync V3.1

Use stable IDs for one canonical review and related problems, actions, knowledge, recall, mentor insights, health summaries, and assets. Before writing, read the destination schema and query by stable ID. Upsert instead of duplicating. Write the canonical target first, read back key fields, then update authorized mirrors. Return verified, failed, unavailable, conflict, or write_reported_unverified per destination. If no connector exists, return portable Markdown/YAML. Never store real profiles, health details, photos, credentials, database IDs, or Vault paths in the public repository.

```yaml
second_brain_sync:
  review_id: null
  revision: 1
  canonical_target: null
  read_receipts: []
  destinations: []
```
