# AGENTS.md — TemuHari Media Cloud

## Mission

Build a secure, internal-first shared audio/video library for TemuHari.

## Read first

Read `README.md`, `docs/OPEN_DECISIONS.md`, PRD, SRS, the relevant ADR, architecture, technical, and security documents before coding. Read `docs/04-technical/BACKEND_ENGINEERING_STANDARDS.md` for backend implementation rules and the relevant skill under `.agents/skills/`; read `docs/04-technical/TESTING.md` for test expectations, `docs/04-technical/UI_UX_STANDARDS.md` for interface quality, and `docs/04-technical/AI_CODING_WORKFLOW.md` for AI-assisted task execution and the relevant `docs/06-operations/` runbooks for environment/deployment changes. Do not resolve open product decisions by assumption.

## Approved stack

Laravel 13; PHP 8.3 target; React + Inertia.js; Tailwind CSS + shadcn/ui; Vite; MySQL; local hosting filesystem. Verify framework/PHP and hosting compatibility before installation/deployment.

## Product invariants

- Private application; no public registration.
- Exactly two MVP roles: `admin` and `media_user`, represented by a dedicated `roles` table and `users.role_id`.
- All authenticated users share one media library and all collections.
- Record uploader identity for audit, not ownership isolation.
- Media User may delete any non-protected asset, including another user's upload.
- `is_protected=true` blocks deletion by Media User; it does not make a file private.
- Only Admin manages users/configuration, sets protection, restores, and permanently deletes.
- Admin sees all activity logs; Media User sees only their own.
- Tags, genre, collections, and usage are optional; collections are shared. Usage classification supports multiple values.
- Preserve original uploads. No transcoding in MVP.
- Public URL is copied manually into WordPress; no WordPress API in MVP.
- Audio trim is deferred.

## Engineering rules

- Enforce authorization in Laravel Policies/Gates, never only in React.
- Validate uploads server-side: allowlisted extension, detected MIME/content, and size.
- Never trust client filenames or MIME headers. Generate unique storage names.
- Prevent script execution in upload storage. Keep secrets out of source control and logs.
- Store relative paths, not absolute server paths.
- Soft delete must not remove the physical file. Permanent deletion is Admin-only.
- Handle filesystem/database partial failures and cleanup.
- Add tests for allowed and denied paths, upload validation, shared visibility, logs, Trash, restore, and recovery-sensitive behavior.
- Follow `docs/04-technical/BACKEND_ENGINEERING_STANDARDS.md` for backend changes and use relevant `.agents/skills/` when applicable. Follow `docs/04-technical/UI_UX_STANDARDS.md` for every UI change and `docs/04-technical/AI_CODING_WORKFLOW.md` when using AI coding agents.
- Never fabricate UI data, metrics, metadata, requirements, or test results. Avoid generic AI-generated dashboard patterns and verify rendered UI when possible.
- Do not add dependencies, infrastructure, or features without explaining and obtaining approval.
- Do not silently change schema, permission rules, upload limits, or URL behavior.

## Laravel conventions

Use Form Requests, Policies, Eloquent relationships, migrations, dependency injection, and thin controllers. Put non-trivial workflows in focused Actions/Services. Keep secrets in environment variables.

## React/Inertia conventions

Use Inertia navigation, reusable components, accessible controls, and server-side validation. Keep upload queue/progress state focused. Frontend checks are for UX, not security. Follow the UI/UX standards for visual hierarchy, responsive behavior, states, accessibility, and visual QA.

## Task workflow

1. Restate requirement and acceptance criteria.
2. Inspect existing code before editing.
3. Propose a small implementation plan.
4. Implement server validation/authorization first.
5. Add/update tests.
6. Run available tests, formatter, lint, and type checks.
7. For UI changes, inspect rendered desktop/mobile states and report any visual QA that could not be performed.
8. Summarize changed files, checks actually run, and limitations.
9. Update docs when behavior or architecture changes.

## Definition of done

A feature is not done until relevant authorization, validation, tests, safe error handling, and documentation are addressed. A production release also requires the applicable environment, deployment, backup, and smoke-test checks.

## Documentation governance

- Accepted ADRs are binding for the decisions they cover.
- SRS is the source for testable application behavior and acceptance criteria.
- PRD is the source for product intent and MVP boundaries.
- Check `docs/OPEN_DECISIONS.md` before implementing affected functionality.
- If implementation reveals a contradiction or missing decision, stop at the boundary, explain options, and request approval.
- Never put credentials, real `.env` values, personal data, or production secrets in documentation or commits.
- Keep examples clearly marked as examples; do not present guessed hosting limits as verified facts.


## Agent Skills

- Portable, task-specific skills live in `.agents/skills/`. Use only the skill relevant to the current task; do not load every skill for unrelated work.
- Local skills are project-adapted guidance, not a replacement for official Laravel documentation or the installed framework source. Verify version-sensitive APIs.
- Review `.agents/skills/SOURCES.md` before importing/updating third-party skill content; preserve licenses and attribution.

## AI tool instruction files

- This `AGENTS.md` is the canonical, tool-neutral project instruction file and is used directly by Codex.
- `CLAUDE.md` is a Claude Code entrypoint that imports this file.
- `.github/copilot-instructions.md` is the repository-wide GitHub Copilot instruction file and imports this file.
- `.windsurf/rules/project.md` is the Windsurf/Cascade project rule and directs the agent to this file.
- Keep tool-specific files short. Put shared engineering rules here, not in duplicated copies.
- If a tool does not load an import/reference as expected, explicitly open and follow this `AGENTS.md` rather than inventing alternate standards.
- Do not create `CODEX.md`; Codex discovers `AGENTS.md` natively.
