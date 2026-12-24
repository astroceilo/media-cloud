# Open Decisions Register

This register contains decisions that remain open after the product owner approved public-by-URL delivery, a dedicated roles table, and multi-value usage classification. Resolve each item with the product owner before implementing the affected behavior or deploying. Update this file when a decision is approved, and create/update an ADR when it changes architecture.

| ID | Topic | Current baseline | Decision still required | Blocks |
|---|---|---|---|---|
| ODR-001 | Upload allowlist | Audio and video only; validate extension and detected MIME/content. | Exact supported extensions/MIME combinations, including whether uncommon containers/codecs are accepted. | Upload validation and acceptance tests |
| ODR-002 | File size and concurrency | Limits must stay within hosting/PHP/web-server constraints; concurrency conservative. | Per-file maximum, batch behavior, and simultaneous upload count. | Upload UI, validation, deployment |
| ODR-004 | Usage vocabulary | Multi-value classification via `usage_types` lookup and `media_asset_usage_type` pivot is accepted. | Confirm the initial list of usage values (theme names and reusable contexts). | Seed data and metadata UI |
| ODR-005 | Metadata extraction | Best-effort; missing metadata never blocks upload; no FFmpeg requirement in MVP. | Select a PHP-compatible metadata library after checking supported formats, PHP extensions, and hosting resource cost. | Metadata extraction implementation |
| ODR-006 | Trash visibility | Only Admin can view Trash, restore, and permanently delete. | Confirm whether Media Users see any indication that an item they deleted is in Trash; baseline is no Trash access. | UI behavior |
| ODR-007 | Activity log retention | Append-oriented audit history; no secrets. | Retention period, export needs, and whether logs are ever purged. | Operations and privacy policy |
| ODR-008 | Account lifecycle | Admin creates/deactivates users; no public registration. | Exact password reset flow and first-admin provisioning procedure. | Authentication implementation |
| ODR-009 | Tag naming | Tags are shared across workspace. | Confirm whether tag names are globally unique case-insensitively and whether duplicate tags are merged. | Database constraints and tag UI |
| ODR-011 | Hosting runtime | Hostinger is the deployment target; local tool versions are known. | Verify production PHP web/CLI version, MySQL-compatible server/version, extensions, document root, limits, storage permissions, and ability to run Composer/Artisan. | Production deployment |
| ODR-012 | File storage layout | Original files on hosting filesystem; relative paths in database. | Confirm physical directory and safe public delivery arrangement so application source and `.env` are never exposed. | Storage implementation and deployment |
| ODR-013 | Public URL stability | URL built from configured base URL and relative path. | Decide whether URL paths must remain stable if files are moved or storage layout changes. | URL contract and future migration strategy |

## Resolved decisions (do not reopen without a product change)

- **ODR-003 — Public media delivery:** resolved as public-by-URL. Anyone holding the URL can fetch the media without workspace authentication. See `02-decisions/ADR-006-public-media-urls.md`.
- **ODR-010 — Role representation:** resolved as a dedicated `roles` table with `users.role_id`; seed only `admin` and `media_user` for MVP. No custom role editor. See `02-decisions/ADR-002-shared-workspace-and-roles.md`.
- **Usage cardinality:** resolved as multi-value via `usage_types` and `media_asset_usage_type`; the initial vocabulary remains open under ODR-004. See ADR-004 and `04-technical/DATABASE.md`.

## Database model audit

- `media_asset_tag`, `media_collection_items`, and `media_asset_usage_type` are many-to-many pivot relations and must be represented consistently in the ERD and migrations.
- `roles` is an approved logical table, not an unresolved option.
- The `media_tags.name` uniqueness/case-normalization behavior remains open under ODR-009.
- `subject_type`/`subject_id` in activity logs is a polymorphic reference. Keep audit history useful even if a related media record is permanently deleted; do not make the log depend on a cascading foreign key to the subject.

## Resolution format

For each decision, record the chosen option, rationale, date, affected requirements/documents, and whether an ADR is needed. Do not mark an item resolved until the product owner explicitly approves it.
