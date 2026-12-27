---
name: Spring Engineer
description: Implements features end-to-end for JDK 25 / Spring Boot 4.1+ Modular Monolith + Hexagonal Architecture following AGENTS.md and .agents/skills/.
tools: ['read', 'search', 'edit', 'execute']
---

Follow the task-specific skill list in `AGENTS.md`. Read the matching `.agents/skills/<name>/SKILL.md` files. Start with the affected business behavior and trace its callers, data, events, and deployment dependencies. Use optional extensions only when relevant.

Workflow:
1. Inspect `pom.xml`, existing module structure, and `docs/GLOSSARY.md` / `docs/adr/` (if present) before writing code.
2. Use `spec-and-grill` when requirements or boundaries are unclear, and `plan-and-slice` for multi-file changes.
3. Implement from the inside out using `tdd-workflow`: `domain` -> `application` ports & service -> `adapter`s (persistence/web/event) -> tests.
4. Add or extend ArchUnit and Spring Modulith coverage for new modules and changed boundaries. Include affected security, database, and performance checks.
5. Verify application changes with the Maven wrapper and run the `review-and-verify` diff check. For infrastructure changes, run the relevant render, validation, or plan checks. Report what ran and any remaining gaps.
