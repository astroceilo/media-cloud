# Backup and Recovery

## Scope

A usable backup must cover both the MySQL database and original media files. A database-only backup can leave metadata pointing to missing files; a media-only backup can leave files without their records and organization metadata.

## Backup requirements

- Back up the database and media storage as a coordinated set, or record timestamps/versions that allow a consistent recovery point.
- Include application configuration needed to restore service, but store secrets separately in a secure password/secret manager.
- Protect backups with access controls and encryption at rest/in transit where supported.
- Keep backups outside the same failure domain as the production account where practical. A copy on the same hosting disk is not sufficient protection against account/disk loss.
- Define schedule, retention, and storage location before production launch. Exact cadence and retention remain operational decisions and must not be guessed.
- Monitor backup job result, age, size, and available storage. A job is not successful merely because a command exited without an obvious error.

## Recovery procedure

1. Declare the incident and stop risky write operations if continuing could worsen inconsistency.
2. Identify the target recovery point and the scope of loss/corruption.
3. Preserve a copy of the current failed state for investigation where feasible.
4. Restore the database and matching media backup to a controlled environment first when possible.
5. Verify application version/schema compatibility and required environment configuration.
6. Check representative media records against physical files; verify file sizes and public URL behavior.
7. Verify authentication, authorization, collections, tags, usage types, Trash state, and activity history.
8. Obtain approval before replacing production data. Communicate the expected data-loss window.
9. Restore production, run smoke tests, and monitor errors/storage.
10. Record the incident, recovery point, actions, data lost, and follow-up work.

## Restore testing

Perform restore drills before relying on backups for production. A backup that has never been restored is unverified. Test in an isolated environment and confirm database/media consistency and application startup. Record the date, backup set, result, duration, and issues.

## Recovery objectives

Define Recovery Point Objective (maximum acceptable data loss) and Recovery Time Objective (maximum acceptable service downtime) with the product owner/operations owner before launch. Do not claim an RPO/RTO until backup frequency and restore capability have been measured.

## Related lifecycle behavior

Soft-deleted assets remain physically stored until Admin permanently deletes them. Backups may therefore include files in Trash. Permanent deletion does not imply immediate removal from historical backups; backup expiry follows the approved retention policy.
