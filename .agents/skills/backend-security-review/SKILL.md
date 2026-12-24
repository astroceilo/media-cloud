---
name: backend-security-review
description: Use when reviewing authentication, authorization, uploads, public media delivery, file paths, validation, logging, secrets, sessions, or other Laravel backend security-sensitive changes.
---

# Backend Security Review

Use as a focused threat-oriented review. Follow `docs/05-security/SECURITY.md`, `PERMISSIONS.md`, the SRS, and accepted ADRs.

## Review areas
- Authentication and session/CSRF boundaries.
- Authorization at every server-side route/action, including IDOR and cross-user access attempts.
- Validation of all untrusted input and safe handling of mass assignment.
- Upload allowlists, detected MIME/content, size limits, generated filenames, path traversal, executable file prevention, and safe delivery headers.
- Public URL implications: URL possession grants access; protected status is only a deletion guard.
- SQL/query safety, output escaping, XSS, CSRF, rate limiting, and error disclosure.
- Secret handling and log redaction.
- Storage/database partial failures, deletion/restore correctness, and audit trail integrity.

## Method
1. Identify assets, actors, trust boundaries, and abuse cases relevant to the changed feature.
2. Attempt unauthorized and malformed paths, not only the intended happy path.
3. Check both controller/route middleware and resource-level policy enforcement.
4. Add regression tests for every confirmed vulnerability or permission boundary.
5. Report findings with severity, affected location, reproducible scenario, impact, and concrete remediation.

Do not claim a security audit is complete from reading a diff alone. State what was and was not tested. Never weaken security controls to make a test pass.
