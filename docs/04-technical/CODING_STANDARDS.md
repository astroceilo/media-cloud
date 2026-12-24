# Coding Standards

## General

Use clear English identifiers; user-facing copy may be Indonesian.
Prefer readable, focused code. Avoid unnecessary dependencies and
abstractions.

## PHP/Laravel

Follow PSR-12 and Laravel conventions. Use Form Requests,
Policies/Gates, Eloquent relationships, migrations, dependency
injection, and thin controllers. Put non-trivial workflows in
Actions/Services. Use transactions for related database writes. Never
commit `.env` or secrets. Define mass-assignment strategy deliberately.

## React/Inertia

Prefer TypeScript for new components if scaffold supports it. Use
functional components/hooks, reusable accessible components, Inertia
navigation, and server-side validation. Frontend authorization checks
are not security controls. Keep upload queue/progress state focused.

## Database

Use migrations and foreign keys. Add indexes for real query patterns.
Use JSON for flexible metadata, not as a replacement for relational
tables. Preserve audit attribution.

## Testing

Test both allowed and denied permission paths; MIME spoofing; invalid
extensions; size limits; duplicate filenames; partial failures; shared
visibility; activity-log scoping; soft delete, restore, and permanent
deletion.

## Git

Suggested branches: `feat/media-upload`, `feat/media-library`,
`feat/activity-logs`, `fix/upload-validation`, `docs/srs-update`. Use
focused imperative commits, e.g. `feat: add protected media policy`.
