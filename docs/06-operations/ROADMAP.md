# Roadmap

## Phase 0 --- Discovery

Inspect reference source ZIP if available; verify Hostinger PHP CLI/web,
Composer, MySQL, SSH, document root, upload limits, and storage
permissions. Finalize allowed formats and file-size/concurrency limits.

## MVP Sprint 1 --- Foundation

Laravel project; React/Inertia/Tailwind/shadcn/Vite; MySQL; auth; seeded
admin; base layout.

## Sprint 2 --- Users and authorization

Admin/media_user roles; admin user management; Policies; authorization
tests.

## Sprint 3 --- Upload

Audio/video validation; unique names; local storage; DB records;
single/multiple queue; per-file progress, retry, cancel, errors; public
URL.

## Sprint 4 --- Library

Audio/video views; search, filters, sorting, pagination; preview; copy
URL; metadata display/edit.

## Sprint 5 --- Organization and protection

Shared collections/tags; optional usage classification; metadata
extraction where supported; Protected assets.

## Sprint 6 --- Audit and lifecycle

Activity logs and visibility; Trash; restore; permanent deletion;
storage/database consistency tests.

## Sprint 7 --- Hardening and deployment

Security tests; production config; backup/restore; deploy to
`media.temuhari.com`; acceptance testing.

## V2 --- Audio tools

Audio trim editor; waveform preview; start/end selection; stream-copy
where suitable and re-encode only when necessary; save as new asset;
link derived asset to original via `parent_asset_id`; generate new URL;
preserve original.

## Later, not committed

WordPress integration, external object storage, video transcoding, usage
analytics/quota alerts, advanced media delivery. Do not start deferred
scope during MVP without approval.
