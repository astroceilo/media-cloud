# GitHub Copilot Instructions — TemuHari Media Cloud

@AGENTS.md

Treat the root `AGENTS.md` as the canonical project instruction set. Before changing code, consult the relevant product, decision, architecture, technical, and security documents under `docs/` as directed there. Check `docs/OPEN_DECISIONS.md` before implementing anything affected by an unresolved decision. Do not create conflicting conventions or duplicate the full project rules in this file.

For UI work, follow `docs/04-technical/UI_UX_STANDARDS.md`. For AI-assisted implementation workflow and completion reporting, follow `docs/04-technical/AI_CODING_WORKFLOW.md`. Do not generate generic dashboard decoration, fake data, or claim checks that were not run.

For Laravel/PHP, database, backend security, or backend tests, use the relevant task skill under `.agents/skills/` and follow `docs/04-technical/BACKEND_ENGINEERING_STANDARDS.md`. Do not load unrelated skills.
