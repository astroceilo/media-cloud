# ADR-005: Trash and Activity Audit

Status: Accepted for MVP.

Decision: Soft-delete first. Admin alone restores and permanently
deletes. Admin sees all activity logs; media users see only their own.

Consequences: Soft delete does not remove physical file. Permanent
deletion needs careful file/database handling. Logs must not contain
secrets.
