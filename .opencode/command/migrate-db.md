---
description: "Create database migration"
agent: database-migrations
subtask: true
---

Create zero-downtime migration for $ARGUMENTS.

Include:
- Up migration script
- Down migration script (rollback)
- Data backfill if needed
- Validation checks
- Rollback strategy

Create safe, reversible migration.
