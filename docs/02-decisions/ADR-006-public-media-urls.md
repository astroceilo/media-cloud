# ADR-006: Public Media URLs

Status: Accepted for MVP.

## Context

TemuHari needs copyable media URLs that can be embedded in digital invitations and fetched by browsers without a Media Cloud login.

## Decision

Uploaded media is delivered through public HTTPS URLs. Anyone who obtains a URL may access the corresponding file without authentication. Authentication and authorization protect workspace management actions, not file fetching. `is_protected` prevents Media Users from deleting an asset; it does not make the asset private or revoke its public URL.

## Consequences

- Do not describe public URLs as private, password-protected, or access-controlled.
- Avoid exposing sensitive/private content in this library.
- Use unique stored filenames and safe public storage configuration, but do not treat URL obscurity as authorization.
- Private/signed URLs, expiration, or access-restricted media require a future ADR and explicit product decision.
