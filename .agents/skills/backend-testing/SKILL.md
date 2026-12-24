---
name: backend-testing
description: Use when writing or reviewing Laravel PHPUnit tests for routes, policies, validation, database behavior, uploads, filesystem operations, audit logs, and failure handling.
---

# Backend Testing

Follow `docs/04-technical/TESTING.md` and the existing PHPUnit conventions in the repository. Do not introduce Pest or another test framework unless the project owner approves a change.

## Test design
- Cover observable behavior, not private implementation details.
- Include success, unauthenticated, unauthorized, invalid input, boundary, not-found, and failure cases where applicable.
- Use database isolation and factories/seeders consistent with the project.
- Use Laravel fake storage for upload tests; assert stored paths, metadata, public URL behavior, and cleanup.
- Test MIME spoofing, invalid extensions, oversize files, duplicate original names, partial batch success, and metadata extraction failure.
- Test role boundaries, protected assets, shared visibility, activity-log scoping, soft delete, restore, and permanent deletion.
- Test filesystem/database divergence and missing-file scenarios without destroying real local files.
- Assert that responses and logs do not leak secrets, absolute paths, or exception traces.

## Execution
Run the narrowest relevant test first, then the full suite when practical. Report exact commands and results. Do not delete, skip, weaken, or rewrite a failing test merely to obtain a green run; investigate the cause and explain unresolved failures.
