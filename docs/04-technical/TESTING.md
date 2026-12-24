# Testing Strategy

## Purpose

Define a repeatable test approach for TemuHari Media Cloud. Tests protect authorization, shared-library behavior, upload integrity, public media delivery, and the Trash lifecycle. Tests must run locally and in CI without touching production data or real uploaded files.

## Test layers

1. **Unit tests** — isolated rules and services: filename generation, metadata normalization, usage/tag rules, and small domain decisions.
2. **Feature tests** — Laravel HTTP behavior, validation, authentication, policies, database changes, storage behavior, and response contracts. This is the primary layer for MVP.
3. **Integration tests** — boundaries between database, filesystem, metadata extraction, and application services. Use fakes or controlled temporary resources.
4. **End-to-end tests** — critical browser workflows after the core UI stabilizes: sign-in, upload, organize, copy URL, delete, and admin restore. Playwright is an option; do not make it a prerequisite for every early feature.

## Tooling baseline

- PHPUnit with Laravel's testing helpers. Use one test framework consistently; do not add Pest alongside PHPUnit without an explicit decision.
- Laravel HTTP tests and model/database factories.
- `Storage::fake()` for upload and file lifecycle tests.
- `RefreshDatabase` or an equivalent isolated test database strategy.
- Laravel Pint for PHP formatting.
- Static analysis (PHPStan/Larastan) may be introduced after the baseline application is scaffolded and configured.
- Playwright may cover a small number of high-value browser journeys.

## Organization and naming

- Put unit tests under `tests/Unit` and HTTP/feature tests under `tests/Feature`, following Laravel conventions.
- Name tests after the behavior, e.g. `MediaUploadTest`, `MediaAuthorizationTest`, `TrashLifecycleTest`.
- Prefer behavior-focused test names: `media_user_cannot_delete_protected_asset`.
- Keep fixtures small and synthetic. Never commit real client media, credentials, or production data.

## Minimum MVP coverage

### Authentication and authorization

- Guests cannot access workspace routes.
- Admin and Media User can sign in; disabled accounts cannot.
- Media User can access shared media and collections, but cannot manage users or system settings.
- Media User cannot change protection, restore, or permanently delete.
- Media User cannot delete a protected asset; Admin can perform permitted administrative actions.
- Admin sees all activity logs; Media User sees only their own.

### Upload and metadata

- Accept only configured extension/MIME combinations and enforce configured size limits.
- Reject mismatched extension/content, spoofed MIME headers, invalid files, and disallowed formats.
- Generate unique storage names; preserve the original filename as metadata.
- Multiple-file uploads report success/failure per file; one failure must not falsely mark other files as failed.
- Metadata extraction failure is non-fatal and must not discard an otherwise valid upload.
- Verify the original file is retained and no transcoding is performed in MVP.
- Verify database and filesystem cleanup/compensation for partial failures.

### Shared library and lifecycle

- All authenticated users see shared media and shared collections.
- An asset can have multiple tags, collections, and usage types.
- Public media URL is fetchable without workspace authentication, consistent with ADR-006.
- Soft delete removes an item from normal library views but retains the physical file.
- Admin can restore and permanently delete from Trash.
- Protected status is a deletion guard for Media Users, not a privacy control.

### Audit and safety

- Record actor, action, subject, timestamp, and relevant non-sensitive properties.
- Never record passwords, tokens, session secrets, or file contents in logs.
- Ensure a deleted subject does not make its audit history disappear through cascading deletion.

## Running tests

Use the commands supported by the installed Laravel version and repository scripts. Typical commands after application scaffolding:

```bash
php artisan test
php artisan test --testsuite=Unit
php artisan test --testsuite=Feature
./vendor/bin/pint --test
```

Run tests against a dedicated test database or SQLite configuration where compatible. Never point automated tests at production. If a test requires MySQL-specific behavior, run it against an isolated MySQL test database.

## Definition of done

A change is ready for review when relevant tests are added/updated, authorization-denied paths are covered, formatting and configured checks pass, and the result is documented. A passing test suite does not replace manual verification of production configuration, storage permissions, or backup restoration.

## Decisions still required

Exact format allowlist, upload limits/concurrency, metadata library, and some account/retention behaviors remain in `OPEN_DECISIONS.md`. Tests must reflect approved configuration rather than inventing these values.
