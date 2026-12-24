# Monitoring and Maintenance

## MVP monitoring goals

Detect failures that can interrupt login, uploads, media delivery, or data integrity. Start with the monitoring capabilities available on the hosting plan; do not assume an external observability platform, daemon, queue worker, or shell scheduler is available.

## What to monitor

### Application

- HTTP availability and response errors (especially repeated 5xx responses).
- Authentication failures and unusual administrative actions, without logging credentials or tokens.
- Upload success/failure rates and repeated validation/storage errors.
- Metadata extraction failures; these should be observable but remain non-fatal to valid uploads.
- Application exception logs and deployment smoke-test results.

### Storage and database

- Disk space and inode usage; both can constrain file-heavy workloads.
- Media storage growth and Trash growth.
- Database availability, connection errors, and backup freshness.
- Mismatch signals such as a database record whose file is missing, or an orphan file with no corresponding record.
- Permission/ownership problems on upload, cache, and log directories.

## Logging rules

- Use structured, actionable application logs where practical.
- Include correlation/request identifiers where available.
- Never log passwords, session cookies, access tokens, secret environment values, or file contents.
- Avoid unnecessary personal data in logs.
- Keep application logs separate from the activity log: operational diagnostics are not a substitute for the user-facing audit trail.
- Define log rotation/retention and access controls before production launch.

## Alerts and response

Prioritize alerts for site unavailable, repeated upload failures, storage nearing a platform limit, database connection failures, stale/failed backups, and unexpected growth in error logs. Set thresholds only after measuring the actual hosting quota and normal workload.

For an alert: confirm impact, check recent deployments/configuration changes, inspect safe logs, protect data integrity, apply the documented rollback/recovery procedure if needed, and record the outcome.

## Routine maintenance

- Review storage/inode usage and backup status regularly.
- Review dependency/security updates and apply them through a tested release.
- Verify HTTPS/domain renewal and production configuration.
- Periodically test restore procedures and media/database consistency.
- Review admin accounts and access when team membership changes.
- Review audit-log and backup retention decisions.

## Deferred capabilities

External error tracking, uptime monitoring, metrics dashboards, automated orphan-file scans, and alert integrations may be introduced when the hosting environment and operational needs justify them.
