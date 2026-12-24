# Hostinger Deployment Checklist

## Target

`media.temuhari.com` on the existing Hostinger account. Verify
per-subdomain PHP settings, filesystem, SSH, and resource limits; do not
assume they are independent.

## Verify before deployment

-   PHP web and PHP CLI versions.
-   Composer version and ability to run Composer/Artisan.
-   MySQL server version and database provisioning.
-   Required PHP extensions.
-   `upload_max_filesize`, `post_max_size`, `max_execution_time`,
    `memory_limit`.
-   Writable storage/cache directories.
-   Document root and whether it can point to Laravel `public/`.
-   SSH access and process/worker support.
-   Vite build/deployment approach.

## SSH credentials

Hostinger's panel may state that changing hosting password sets it for
FTP and SSH. Do not assume it is the Hostinger account login password.
Verify the current panel wording and use SSH-only password if offered.
Never commit or share SSH credentials with AI tools.

## Deployment outline

1.  Build frontend assets locally or in supported build environment.
2.  Upload code and built assets.
3.  Install production Composer dependencies if supported.
4.  Configure environment securely.
5.  Back up DB, then run reviewed migrations.
6.  Set permissions.
7.  Ensure web root exposes only Laravel `public/`.
8.  Verify HTTPS, login, uploads, public URLs, Trash, and logs.

Never expose `.env`, `vendor`, or application source publicly. If
document root cannot be configured safely, design a hosting-specific
layout before deployment.

## Node

Node/npm are used to install frontend dependencies and build Vite
assets. A separate Node server is not required for normal
Laravel/Inertia production.

## Rollback and go-live

Back up DB and media before release. Keep previous known-good release.
Test rollback. Verify upload, multiple upload, URL, Protected policy,
Trash, log scope, and invalid/oversized-file rejection.
