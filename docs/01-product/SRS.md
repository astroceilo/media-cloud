# Software Requirements Specification

## Purpose and scope

Defines observable MVP requirements for a Laravel + React/Inertia
application that stores audio/video files on hosting filesystem and
metadata in MySQL.

## Actors

-   `admin`
-   `media_user`
-   Unauthenticated visitor (login page only; no registration)

## Functional requirements

### Authentication and users

-   FR-AUTH-01: Authentication required for workspace.
-   FR-AUTH-02: No public registration.
-   FR-AUTH-03: Admin can create, update, deactivate, and reset user
    accounts.
-   FR-AUTH-04: Roles are `admin` and `media_user`.
-   FR-AUTH-05: Login/logout activity is logged without credentials.

### Upload

-   FR-UP-01: Authenticated users upload audio and video.
-   FR-UP-02: Support single and multiple file selection.
-   FR-UP-03: Each file has independent progress and status.
-   FR-UP-04: One failed file does not invalidate successful files in
    the batch.
-   FR-UP-05: Server validates allowlisted type, detected MIME/content,
    and configured size.
-   FR-UP-06: Generate unique stored filename; preserve original
    filename as metadata.
-   FR-UP-07: Preserve original file; no transcoding in MVP.
-   FR-UP-08: Successful upload returns a copyable public URL.
-   FR-UP-09: Store uploader, size, extension, MIME, media type, path,
    timestamps.
-   FR-UP-10: Admin configures limits within infrastructure limits.
-   FR-UP-11: Library remains usable during uploads.

### Library and metadata

-   FR-LIB-01: All authenticated users see shared media.
-   FR-LIB-02: Search filename and available metadata.
-   FR-LIB-03: Filter by media type; sort and paginate.
-   FR-LIB-04: Preview formats supported by browser.
-   FR-LIB-05: Copy public URL.
-   FR-LIB-06: Edit permitted descriptive metadata.
-   FR-LIB-07: Retain uploader attribution.
-   FR-META-01: Extract technical metadata best-effort (duration,
    bitrate, dimensions, codec, sample rate where available).
-   FR-META-02: Extract audio title/artist/album/genre/artwork when
    available.
-   FR-META-03: Missing metadata never blocks upload.
-   FR-META-04: Genre, tags, and usage are optional.
-   FR-META-05: Collections are shared.
-   FR-META-06: An asset may belong to multiple collections.
-   FR-META-07: Usage classification supports multiple values.

### Permissions and lifecycle

-   FR-PERM-01: Each asset has `is_protected`.
-   FR-PERM-02: Only admin changes protection.
-   FR-PERM-03: Media user may delete any non-protected asset,
    regardless of uploader.
-   FR-PERM-04: Media user cannot delete protected assets.
-   FR-PERM-05: Admin may delete any asset.
-   FR-PERM-06: Enforce authorization server-side.
-   FR-PERM-07: Admin sees all logs; media user sees own logs only.
-   FR-PERM-08: Only admin restores and permanently deletes.
-   FR-PERM-09: Only admin manages users and system configuration.
-   FR-TRASH-01: App deletion soft-deletes database record.
-   FR-TRASH-02: Soft delete does not remove physical file.
-   FR-TRASH-03: Admin can restore.
-   FR-TRASH-04: Admin can permanently delete record and file.
-   FR-LOG-01: Log login/logout, upload, edit, delete, restore,
    force-delete, protection, collection/tag, user, and configuration
    changes.
-   FR-LOG-02: Log actor, action, subject, timestamp, and relevant
    properties.
-   FR-LOG-03: Never log secrets, passwords, tokens, or file contents.

## Non-functional requirements

-   NFR-SEC-01: Validate uploads server-side; do not trust client
    filename/MIME.
-   NFR-SEC-02: Uploaded files must not execute as server-side scripts.
-   NFR-SEC-03: Use CSRF protection and secure sessions.
-   NFR-SEC-04: Authorize every protected endpoint.
-   NFR-SEC-05: Production errors do not expose stack traces/secrets.
-   NFR-REL-01: Handle database/filesystem partial failures.
-   NFR-PERF-01: Paginate media and logs.
-   NFR-PERF-02: Use conservative configurable upload concurrency.
-   NFR-UX-01: Show per-file progress and useful errors.
-   NFR-MAINT-01: Keep business logic testable and separated from
    presentation.

## Acceptance criteria

Admin can create users; both roles upload allowed files; multiple upload
has per-file progress; URLs work; media user can delete another user's
normal asset but cannot delete protected asset even through direct
request; collections are shared; log visibility is correct; admin can
restore/force-delete; invalid and oversized files are rejected.

## Open deployment decisions

Confirm max file sizes, extensions/MIME allowlist, concurrency,
storage/public path, PHP/web-server upload limits, CLI PHP, MySQL
version, Composer/Artisan access, and worker availability.
