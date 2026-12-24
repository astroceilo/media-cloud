# Incident Response

## Purpose

Provide a simple response sequence for availability, security, data-loss, and media-storage incidents. Adapt the process to the size of the team; do not imply a staffed 24/7 operation unless one exists.

## Incident categories

- **Availability:** application or public media delivery is unavailable.
- **Upload/storage integrity:** uploads fail, files are missing, or database and filesystem state diverge.
- **Security:** suspected account compromise, unauthorized access, exposed secret, or unsafe file execution.
- **Data loss/corruption:** database or media files are deleted, corrupted, or inaccessible.

## Response sequence

1. Confirm the symptom and scope; distinguish a single-user issue from a service-wide incident.
2. Record discovery time, affected functionality, and relevant request/deployment identifiers.
3. Contain the issue: disable affected functionality/accounts or restrict access when necessary and authorized.
4. Preserve relevant logs and evidence; do not copy secrets or unnecessary personal data into incident notes.
5. Assess whether data integrity or public media exposure is affected.
6. Restore service using a tested rollback or `BACKUP-RECOVERY.md` procedure. Avoid ad-hoc destructive database/filesystem operations.
7. Verify login, role permissions, upload, media URL delivery, and database/filesystem consistency.
8. Notify affected stakeholders with factual impact and known limitations.
9. Document root cause, timeline, recovery actions, data impact, and preventive follow-ups.

## Security-specific actions

If a credential or secret may be exposed, revoke/rotate it using the provider's supported process, update the affected environment securely, and review access logs where available. If an account is suspected compromised, disable it and reset credentials through the approved account lifecycle. Do not claim a public media URL is private: media is intentionally public-by-URL under ADR-006.

## After-action review

Focus on system improvements rather than blame. Add tests for the failure mode, update runbooks and open decisions, and assign an owner/date to corrective actions.
