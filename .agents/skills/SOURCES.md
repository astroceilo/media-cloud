# Agent Skill Sources and Attribution

The skills in this repository are **project-adapted guidance**, not verbatim copies of upstream skill packs. They are tailored to TemuHari Media Cloud's approved scope, stack, and ADRs. Review upstream repositories for their current license, attribution, version, and installation instructions before importing or updating any upstream files.

## Reviewed references

1. **Laravel Boost — `laravel-best-practices`** (MIT, maintained by Laravel): https://github.com/laravel/boost/tree/main/.ai/laravel/skill/laravel-best-practices  
   Used as a reference for consistency-first Laravel workflows, version verification, focused changes, and rule-based backend practices.
2. **Laravel Boost documentation**: https://laravel.com/docs/13.x/boost  
   Reference for Laravel-specific AI guidelines, on-demand skills, project rules, and the distinction between always-loaded guidelines and task-specific skills.
3. **AsyrafHussin/agent-skills** (MIT): https://github.com/AsyrafHussin/agent-skills  
   Reviewed for the modular separation of Laravel/PHP best practices, database optimization, security, testing, and frontend skills.
4. **ikamal7/agent-skills**: https://github.com/ikamal7/agent-skills  
   Reviewed as an example of a Laravel 13-oriented full-stack skill collection. No files are copied from this repository.

## Adaptation and license policy

- These local skills contain original, project-specific instructions informed by the references above; they do not bundle upstream source files.
- The upstream Laravel Boost skill is MIT-licensed. Preserve its license and attribution if upstream files are ever copied into this repository.
- Do not assume every repository listed here has the same license. Check the exact license before copying code, prompts, scripts, or skill text.
- Pin upstream revisions/versions in a future update record before adopting third-party files. Do not automatically sync unreviewed upstream changes.
- Project requirements, accepted ADRs, security policy, and actual installed framework version always override generic third-party guidance.
