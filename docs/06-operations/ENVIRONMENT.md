# Environment Configuration

## Environments

Maintain distinct local, staging (if available), and production configurations. Never reuse production secrets in local development or CI. The exact production runtime and hosting limits must be verified; local versions are not proof of production compatibility.

## Configuration principles

- Commit `.env.example` with variable names and safe placeholders only. Never commit `.env` or real secrets.
- Keep `APP_DEBUG=false` and use a production-appropriate log level in production.
- Use a unique, strong `APP_KEY` per environment; do not rotate it casually because encrypted application data may depend on it.
- Use separate database credentials with least privilege.
- Configure `APP_URL` and the public media base URL explicitly; ensure generated links use HTTPS in production.
- Configure filesystem disk/root and public delivery path deliberately. Never expose application source, `.env`, vendor internals, or private runtime files through the web root.
- Set upload limits consistently across application validation, PHP (`upload_max_filesize`, `post_max_size`, execution limits), and web server/hosting constraints. Application limits must not exceed the effective platform limit.
- Configure trusted proxy/HTTPS behavior correctly for the hosting topology.
- Configure session and cache drivers appropriate to the supported hosting environment. Do not assume Redis or background workers are available.

## Pre-deployment verification

Record the verified values in a private operational checklist (not in public documentation):

- PHP version for both web requests and CLI; required extensions.
- Composer availability/version or a reliable build/dependency deployment method.
- MySQL-compatible server/version and connection parameters.
- Node/build strategy: build assets locally or in CI if Node is unavailable on production.
- Document root and application directory layout.
- Writable storage and cache directories; ownership and permissions.
- Maximum request/body size, timeout, disk quota, inode quota, and any process restrictions.
- SSH and Artisan/migration execution capability.
- HTTPS certificate and domain routing.
- Backup access and restore capability.

## Safe change procedure

1. Change `.env.example` when a new variable is introduced; document its purpose and safe default.
2. Update deployment/environment documentation.
3. Validate required configuration at application startup or deployment where practical.
4. Never print secret values when diagnosing configuration.
5. After changing production configuration, run smoke tests for login, upload, public media URL, and storage access.

## Local setup notes

Local development currently uses Laragon on Windows. Keep machine-specific absolute paths out of committed configuration. Use `.env` locally and keep it ignored by Git. Prefer portable relative storage paths and framework filesystem configuration.
