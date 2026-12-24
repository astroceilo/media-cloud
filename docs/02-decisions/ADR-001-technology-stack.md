# ADR-001: Technology Stack

Status: Accepted.

Decision: Laravel 13 + React + Inertia.js + Tailwind CSS/shadcn/ui +
Vite + MySQL.

Reason: Owner is comfortable with PHP/Laravel and React and wants a rich
UI within one maintainable application.

Consequences: Laravel owns business logic and authorization; React is
the Inertia frontend. Node is build tooling, not a separate backend.
Verify PHP and Hostinger compatibility before installation.
