# Security Requirements

## Authentication

No public registration. Use Laravel-supported authentication/session
mechanisms, password hashing, login throttling, HTTPS, and secure
cookies. Deactivate accounts when audit attribution must be preserved.

## Uploads

Validate size, extension, and detected MIME/content server-side using
allowlists. Generate unique stored filenames. Never execute uploaded
content; configure upload storage to prevent PHP/script execution. Do
not trust metadata or client-supplied fields.

## Authorization

Authorize every protected endpoint on the server. Media users cannot
delete Protected assets. Only admin restores, force-deletes, manages
users, and changes system settings. Scope media-user logs to
authenticated user ID on server.

## Logs and data

Never log passwords, tokens, cookies, SSH credentials, or file contents.
Escape filenames and metadata on output. Do not expose absolute
filesystem paths, stack traces, or secrets.

## Public URLs

MVP decision: media delivery is public-by-URL. Anyone who obtains a media URL can fetch the file without authentication. Do not treat an unguessable path as access control or promise confidentiality. Workspace actions (upload, edit metadata, delete, manage collections/users) remain authenticated and authorized. Protected status prevents deletion by Media Users only; it does not make a file private or disable its URL. Private/signed delivery is out of MVP and requires a separate ADR and design.

## Backup and deletion

Soft delete is not backup. Back up database and media files and test
restore. Permanent deletion is admin-only and explicit.

## Production checklist

HTTPS; debug off; secrets outside source control; strong admin
credentials; login throttling; uploads non-executable; correct
permissions; least-privileged DB user; safe errors; verified backups.
