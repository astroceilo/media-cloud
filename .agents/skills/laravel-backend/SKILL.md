---
name: laravel-backend
description: Use when implementing, reviewing, or refactoring Laravel 13 and PHP backend code: routes, controllers, Form Requests, Eloquent models, policies, services/actions, storage workflows, migrations, and application behavior.
---

# Laravel Backend Engineering

Use this skill for Laravel/PHP implementation and review. Project-specific requirements in `AGENTS.md`, PRD, SRS, ADRs, and `BACKEND_ENGINEERING_STANDARDS.md` take precedence over generic advice.

## Workflow
1. Inspect neighboring routes, controllers, models, requests, policies, services, and tests. Follow the existing project pattern unless it is incorrect or insecure.
2. Read the relevant product requirement, ADR, open decision, and backend standard before changing behavior.
3. Verify version-sensitive APIs against the installed Laravel version and official documentation. Do not invent methods or copy examples from another major version without checking.
4. Make the smallest coherent change. Avoid speculative abstractions and unrelated refactors.
5. Add positive, negative, boundary, and failure-path tests. Run focused tests first, then relevant quality checks.

## Laravel defaults
- Use Form Requests for meaningful request validation and Policies/Gates for authorization.
- Keep controllers focused; extract non-trivial workflows into a narrowly scoped Action/Service when it improves clarity or reuse.
- Prefer Eloquent relationships and query scopes that match established project conventions.
- Use dependency injection where it improves testability; do not wrap every call in an interface by default.
- Use transactions for related database writes, while separately handling filesystem side effects.
- Eager-load relationships intentionally and paginate potentially large collections.
- Return safe, consistent validation and error responses. Never expose exception details to clients.

## TemuHari-specific constraints
- Two roles only in MVP: `admin` and `media_user`, stored through `roles` and `users.role_id`.
- Shared media visibility does not mean shared administrative permissions.
- Enforce the permission matrix on the server; frontend checks are presentation only.
- Public media URLs are public. `is_protected` prevents Media User deletion; it is not privacy control.
- Uploads require server-side extension, detected MIME/content, and size validation. Generate unique storage names and store relative paths.
- Soft deletion retains physical files. Restore and force-delete must handle filesystem/database divergence safely.
- Metadata extraction is best-effort and must not block valid uploads unless a requirement explicitly says otherwise.
- Do not add queue infrastructure, Redis, external object storage, transcoding, or extra architecture to MVP without approval.

## Completion report
State changed files, behavior changed, tests/checks actually executed, results, and anything not verified. Never claim a test passed if it was not run.
