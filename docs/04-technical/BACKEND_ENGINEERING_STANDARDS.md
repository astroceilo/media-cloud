# Backend Engineering Standards — TemuHari Media Cloud

**Status:** Project-specific engineering standard  
**Applies to:** Laravel 13, PHP 8.3 target, MySQL, local filesystem storage, Inertia.js application workflows.

## 1. Core principles

- Prefer Laravel-native features and the established patterns in this repository. Do not introduce a second architecture for the same problem.
- Keep controllers focused on HTTP orchestration. Use Form Requests for input validation, Policies/Gates for authorization, Eloquent relationships for persistence, and focused Actions/Services for non-trivial workflows.
- Do not create abstractions, repositories, interfaces, events, queues, or services without a concrete requirement. Avoid both fat controllers and needless abstraction layers.
- Verify APIs against the installed Laravel/PHP versions and official documentation. Do not assume a feature exists because it appears in a newer release.
- Treat every user-controlled value, uploaded file, filename, path, URL, and metadata field as untrusted.

## 2. HTTP and request handling

- Define routes with explicit middleware and names. Apply authentication to workspace routes and authorization at the resource/action level.
- Validate input on the server with Form Requests or an equally clear centralized validation boundary.
- Return predictable responses and validation errors. Do not expose stack traces, SQL errors, filesystem paths, secrets, or internal exception details to users.
- Use appropriate HTTP status codes. Avoid returning success when a partial operation failed.
- Protect state-changing browser requests with Laravel's normal CSRF/session protections. Do not weaken middleware to make a request work.
- Add rate limits to sensitive or abuse-prone actions where justified, especially login, password reset, and repeated upload endpoints.

## 3. Authentication and authorization

- Authentication answers who the user is; authorization decides what that user may do. Never treat a hidden button or React condition as an authorization boundary.
- Enforce the two approved MVP roles (`admin`, `media_user`) through server-side Policies/Gates and the `users.role_id` relationship.
- Apply the product permission matrix consistently to upload, metadata editing, collections, protection, Trash, restore, force deletion, user management, and activity logs.
- Test both permitted and denied paths, including cross-user cases. Shared library visibility does not imply unrestricted administrative capability.
- Never log passwords, reset tokens, session identifiers, API tokens, or raw secrets.

## 4. Database and Eloquent

- Use migrations as the schema source of truth. Keep schema changes reviewable, reversible where practical, and safe for existing data.
- Add foreign keys, unique constraints, and indexes to enforce invariants at the database layer where appropriate; application validation alone is not enough for uniqueness or referential integrity.
- Use transactions for related database mutations. Remember that filesystem operations are not rolled back by a database transaction; design explicit compensation/cleanup paths.
- Prevent N+1 queries with deliberate eager loading. Select only needed columns for large listings and paginate media results.
- Do not load unbounded collections into memory. Use chunking/lazy iteration for maintenance tasks and large datasets.
- Use row locks or atomic updates only when a real concurrency invariant requires them; document the invariant and test competing operations.
- Never run destructive schema/data commands against production without explicit approval and a verified backup/rollback plan.

## 5. Media upload and filesystem safety

- Follow `UPLOAD_PIPELINE.md` and the approved ADRs. Validate extension, server-detected MIME/content, and size; never trust browser MIME or original filename.
- Generate opaque unique storage names. Keep the original filename only as display metadata after safe normalization.
- Prevent uploaded content from being executed as application code. Keep storage paths outside executable application code paths and verify web-server delivery behavior before production.
- Resolve storage paths from trusted database-relative paths; reject traversal, absolute-path injection, and unexpected path separators.
- Treat public media URLs as public. Do not store confidential content under the assumption that an obscure URL is private.
- Design DB/file operations for partial failure: cleanup newly written files if DB persistence fails; do not remove a file before the corresponding database state is safely changed.
- Soft delete must retain the physical file. Restore must verify the expected file exists. Permanent deletion is Admin-only and must handle missing files safely and audibly.
- Metadata extraction is best-effort and must not make an otherwise valid upload fail unless a specific required field is formally approved.

## 6. Errors, logging, and audit

- Fail explicitly and return safe, actionable messages. Do not swallow exceptions or report success after a failed sub-operation.
- Log operational context sufficient to diagnose failures (correlation/request identifier, actor ID where appropriate, operation, safe error category), but never secrets or media contents.
- Activity logs are business audit records, not a replacement for application error logs. Follow the visibility and retention decisions in product/security documents.
- Avoid duplicate audit events from retries; make event creation deliberate and testable.

## 7. Performance and reliability

- Measure before optimizing. Prioritize query count, pagination, file I/O, memory use during upload/metadata extraction, and hosting resource limits.
- Apply explicit timeouts and bounded retries to external/network operations. Do not retry non-idempotent actions blindly.
- Ensure retryable jobs/operations are idempotent if queues are introduced later. Queue workers are not assumed available on the current hosting plan until verified.
- Do not introduce Redis, Horizon, Octane, microservices, or external storage for MVP without a documented need and approval.

## 8. Backend review checklist

Before considering a backend change complete, check:

- [ ] Requirement and relevant ADR/open decision are understood.
- [ ] Authentication and authorization are enforced server-side.
- [ ] Input validation and safe error responses are covered.
- [ ] Database constraints, transactions, and filesystem consistency are considered.
- [ ] Query count, pagination, and memory behavior are reasonable.
- [ ] Logs contain useful context but no secrets or sensitive payloads.
- [ ] Positive, negative, boundary, and failure-path tests are added.
- [ ] Migrations and deployment implications are documented.
- [ ] Relevant tests, formatter, and static checks were actually run and reported.

## 9. Related guidance

- `DATABASE.md`
- `UPLOAD_PIPELINE.md`
- `TESTING.md`
- `SECURITY.md` and `PERMISSIONS.md`
- `DEPLOYMENT.md` and `BACKUP-RECOVERY.md`
- `.agents/skills/` for task-specific AI agent workflows
