# TemuHari Media Cloud

**Documentation baseline:** v1.5
**Product:** internal shared audio/video library for TemuHari
**Target:** `media.temuhari.com`

## Project purpose

TemuHari Media Cloud is an internal-first web application for storing, organizing, previewing, and distributing reusable audio/video assets used by TemuHari digital wedding invitations, themes, and client projects.

## Approved MVP stack

- Laravel 13
- PHP 8.3 baseline (verify exact runtime compatibility locally and on production)
- React + Inertia.js
- Tailwind CSS + shadcn/ui
- Vite
- MySQL
- Hostinger local filesystem for MVP

Local development tool versions recorded during setup: PHP 8.3.38, MySQL 8.4.13, Node.js 24.24.0, npm 11.21.3, Composer 2.11.4, Git 2.56.1.windows.2, and GitHub CLI 2.108.0. These are local versions, not verified Hostinger production versions.

## Documentation map

- `AGENTS.md` — canonical contributor and AI coding-agent instructions (also used by Codex).
- `CLAUDE.md` — Claude Code entrypoint; imports `AGENTS.md`.
- `.github/copilot-instructions.md` — GitHub Copilot repository instructions; imports `AGENTS.md`.
- `.windsurf/rules/project.md` — Windsurf/Cascade project rule that points agents to `AGENTS.md`.
- `docs/OPEN_DECISIONS.md` — unresolved decisions and resolved decision index.
- `docs/REVIEW_NOTES.md` — documentation change and review record.
- `docs/01-product/PRD.md` — product goals, users, scope, and success criteria.
- `docs/01-product/SRS.md` — functional and non-functional requirements.
- `docs/02-decisions/` — accepted Architecture Decision Records (ADRs).
- `docs/03-architecture/ARCHITECTURE.md` — application boundaries and runtime architecture.
- `docs/04-technical/DATABASE.md` — logical data model; migrations are implementation authority.
- `docs/04-technical/CODING_STANDARDS.md` — coding conventions.
- `docs/04-technical/BACKEND_ENGINEERING_STANDARDS.md` — Laravel/PHP backend, database, filesystem, security, and reliability standards.
- `.agents/skills/` — portable task-specific agent skills for Laravel backend, database engineering, backend security review, and backend testing; see `SOURCES.md` for upstream references and attribution.
- `docs/04-technical/UPLOAD_PIPELINE.md` — upload lifecycle and consistency rules.
- `docs/04-technical/TESTING.md` — test strategy and minimum MVP coverage.
- `docs/04-technical/CI-CD.md` — automated quality checks and release workflow.
- `docs/04-technical/UI_UX_STANDARDS.md` — product-specific visual, UX, responsive, accessibility, and anti-generic-UI standards.
- `docs/04-technical/AI_CODING_WORKFLOW.md` — safe, bounded AI-assisted implementation and verification workflow.
- `docs/05-security/` — security requirements and permission matrix.
- `docs/06-operations/ENVIRONMENT.md` — local/staging/production configuration.
- `docs/06-operations/DEPLOYMENT.md` — hosting verification and deployment checklist.
- `docs/06-operations/BACKUP-RECOVERY.md` — database/media backup and restoration.
- `docs/06-operations/MONITORING.md` — operational health checks.
- `docs/06-operations/INCIDENT-RESPONSE.md` — incident handling runbook.
- `docs/06-operations/ROADMAP.md` — delivery phases and deferred scope.

## Confirmed MVP decisions

- Media files are public-by-URL; anyone holding a URL can fetch the file. Workspace operations require authentication.
- `is_protected` prevents Media Users from deleting an asset; it does not make media private or revoke URL access.
- Roles use a dedicated `roles` table (`admin`, `media_user`) referenced by `users.role_id`; no custom role editor in MVP.
- Usage classification is multi-value using a controlled `usage_types` lookup and many-to-many pivot. Initial vocabulary remains open.
- All Media Users share one library and all collections; uploader identity is retained for audit, not ownership isolation.
- Media Users may delete any non-protected asset, including another user's upload. Only Admin manages users/configuration, sets protection, restores from Trash, and permanently deletes.
- Admin can view all activity logs; Media Users can view only their own activity.
- Original uploads are retained. No transcoding, audio trimming, external object storage, or WordPress API integration in MVP.

## Authority and conflict resolution

1. An accepted ADR governs the architectural decision it records.
2. SRS governs observable product behavior and acceptance criteria.
3. PRD governs product intent and MVP scope.
4. Technical and operational documents provide implementation guidance and must remain consistent with the above.
5. `AGENTS.md` governs coding workflow; it does not override product requirements or accepted ADRs.
6. Tool-specific instruction files (`CLAUDE.md`, `.github/copilot-instructions.md`, and `.windsurf/rules/project.md`) are thin entrypoints/adapters. They must defer to `AGENTS.md` and must not create independent project standards.

If documents conflict, do not guess. Record the conflict, identify affected requirements, and ask the product owner to approve a resolution.

## Repository status and scaffolding

Laravel 13.49.0 has been initialized in the application repository using the React Starter Kit. The project includes React, Inertia.js, TypeScript, Tailwind CSS, shadcn/ui, Laravel Fortify, and Wayfinder. Laravel Boost 2.11.2 is installed as a development dependency and was configured for Codex (guidelines, skills, and MCP).

This documentation package is maintained separately from the application scaffold. When integrating it, copy the documentation's `docs/`, `AGENTS.md`, `CLAUDE.md`, `.github/`, `.windsurf/`, and `.agents/skills/` into the application repository. Merge `.agents/skills/` rather than replacing it, and do not overwrite Boost-generated `.codex/`, `boost.json`, or other application files. Preserve the Laravel application files and review any existing instruction files before replacing them.
