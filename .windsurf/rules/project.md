---
trigger: always_on
---

# Windsurf Project Rule — TemuHari Media Cloud

- Read the repository-root `AGENTS.md` before making changes. Treat it as the canonical source of project-specific engineering rules.
- Read `README.md` and the relevant documents under `docs/` before implementing or changing behavior.
- Check `docs/OPEN_DECISIONS.md`; never silently decide unresolved product, security, storage, upload, or hosting requirements.
- Follow accepted ADRs, SRS acceptance criteria, security requirements, and the task workflow in `AGENTS.md`.
- Do not duplicate or override the canonical rules in this file. If instructions conflict, stop and explain the conflict rather than guessing.

- For UI work, follow `docs/04-technical/UI_UX_STANDARDS.md`; avoid generic AI-generated layouts, decorative metrics, fake data, and unverified visual claims.
- Follow `docs/04-technical/AI_CODING_WORKFLOW.md` for bounded tasks, safe implementation, verification, and factual completion reports.

For Laravel/PHP, database, backend security, or backend tests, consult the relevant task skill under `.agents/skills/` and `docs/04-technical/BACKEND_ENGINEERING_STANDARDS.md`. Load only skills relevant to the current task.
