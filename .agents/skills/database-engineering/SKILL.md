---
name: database-engineering
description: Use when designing or changing MySQL schema, Laravel migrations, Eloquent relationships, indexes, transactions, query performance, data integrity, or database tests.
---

# Database Engineering

Follow `docs/04-technical/DATABASE.md`, accepted ADRs, and `BACKEND_ENGINEERING_STANDARDS.md`.

- Start from actual access patterns and documented entities; do not add speculative tables or generic JSON blobs to avoid modeling.
- Use appropriate primary/foreign keys, unique constraints, nullability, defaults, and indexes. Explain each non-obvious index.
- Keep migrations deterministic and reviewable. Consider existing rows, deployment order, rollback behavior, and compatibility with the production MySQL version.
- Use transactions for multi-row invariants. Understand that filesystem writes/deletes are outside the DB transaction.
- Prevent N+1 queries; inspect query count and paginate large media lists.
- Avoid unbounded `get()` calls and loading full media collections into memory.
- Use locking only to protect a specific race condition; document and test it.
- Test constraints, relationship behavior, rollback assumptions, soft-delete behavior, and concurrent-sensitive workflows where practical.
- Never run destructive production migrations or data commands without explicit approval and a verified recovery plan.
