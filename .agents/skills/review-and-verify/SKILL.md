---
name: review-and-verify
description: Performs diff-first 5-axis code review, runs Maven verification and static checks, and prepares clean atomic commits before merging or shipping. Use when reviewing changes, finishing a feature, checking a PR, or preparing a commit.
---

# Review & Verify (Diff-First Pre-PR Gate)

## Step 1 — Inspect the Diff First
- Start with targeted diffs rather than re-reading the entire repository:
  - `git status`
  - `git diff --stat`
  - `git diff -- '*.java'`
  - `git diff -- 'pom.xml' 'src/main/resources/**'`
- Check `pom.xml` to see which verification/static plugins are configured (Checkstyle, Spotless, SpotBugs, PMD, JaCoCo, OWASP Dependency-Check, ArchUnit, Spring Modulith).

## Step 2 — 5-Axis Review Checklist
1. **Correctness & Edge Cases:** Null safety (JSpecify `@NullMarked`/`@Nullable`), boundary inputs, UTC timestamps, `BigDecimal` precision/scale, idempotency, explicit error handling.
2. **Architecture (Modular Monolith + Hexagonal):**
   - Zero Spring/JPA/Jackson imports inside `domain`.
   - Zero cross-module `internal.*` imports (use `api` named interface or events).
   - No JPA entities exposed in controllers or across modules.
   - Fitness functions extended for changed boundaries ([architecture-fitness-functions](../architecture-fitness-functions/SKILL.md)).
   - Domain terms match `docs/GLOSSARY.md` (when present) and decisions align with `docs/adr/`.
3. **Security (Spring Security 7 / OIDC / RBAC):**
   - Default-deny fallback (`.anyRequest().denyAll()`), Lambda DSL, `PathPatternRequestMatcher`.
   - `@PreAuthorize` + ownership checks (IDOR/BOLA) on protected operations.
   - Complete bearer JWT validation (`iss`, `aud`, `exp`/`nbf`) and no secrets, tokens, or PII in code, logs, or `ProblemDetail`.
   - CSRF intact for cookie-based flows; SSRF guards on dynamic outbound `RestClient` URLs.
4. **Data & Performance (Dual-DB MySQL + PostgreSQL):**
   - No vendor-specific SQL/types, reserved words, or unverified collation differences.
   - Migration files added (never `ddl-auto: update`).
   - Lazy associations, no N+1 queries, proper `@Transactional` placement (no self-invocation, `readOnly = true` for reads), `@Version` where concurrent updates occur.
5. **Clean Code & Scope Discipline:**
   - Surgical diff—no unrelated refactoring or dead code.
   - Small cohesive methods, early returns, no over-engineering or legacy APIs (`com.fasterxml.jackson.databind.*`, `@MockBean`, old test slice imports). Note: standard Jackson annotations (`@JsonProperty`, `@JsonIgnore`) still use `com.fasterxml.jackson.annotation.*`.
   - Tests cover happy path, validation, errors, RBAC (`401`/`403`/wrong owner/unmatched route), and dual-DB persistence where touched.

## Step 3 — Verify & Report
- Run `./mvnw verify` (plus any configured static checks not already bound to `verify`).
- Report findings ordered by severity (**Critical → High → Medium → Low**) with exact file/line references and concrete fixes.
- Distinguish verified checks (commands run + results) from anything not run (e.g., Docker unavailable for Testcontainers).

## Step 4 — Commit Hygiene (When Committing)
- Never commit secrets, `.env` files, or generated local output (e.g., `graphify-out/` if ignored).
- Prefer small, atomic commits with clear imperative messages (Conventional Commits if the repo uses them).
