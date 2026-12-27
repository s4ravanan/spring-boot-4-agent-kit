---
name: tdd-workflow
description: Enforces seam-based Red-Green-Refactor TDD tied to domain invariants and public ports before writing production code. Use when implementing new business logic, fixing bugs, or changing module behavior.
---

# TDD Workflow (Seam-Based Red → Green → Refactor)

## Core Rule
Write **no production behavior** without a failing test that proves the requirement or reproduces the bug first.

## Loop
1. **Red — Define the test at a real seam:**
   - Choose the right seam from [testing-boot4](../testing-boot4/SKILL.md):
     - Pure business rules/invariants → `domain` unit test (no Spring).
     - Orchestration & transactions → `application` use-case test against inbound/outbound ports.
     - HTTP contract, validation, `ProblemDetail`, RBAC (`401`/`403`/unmatched deny) → `@WebMvcTest`.
     - Queries, N+1, migrations, dual-DB SQL → Testcontainers (MySQL **and** PostgreSQL).
   - Use exact domain vocabulary from `docs/GLOSSARY.md` (when present) in test names and assertions.
   - Test **behavior through public interfaces**, never private methods or internal fields.
   - Run the single test (`./mvnw test -Dtest=Class#method`) and confirm it **fails for the expected reason**.
2. **Green — Minimal passing implementation:**
   - Write only the simplest clean code needed to make the failing test pass.
   - Do not add speculative branches or unrequested abstractions.
   - Re-run the targeted test and confirm green.
3. **Refactor — Clean up under green tests:**
   - Remove duplication, apply guard clauses, sharpen naming, verify Clean Code and hexagonal boundaries.
   - Keep changes surgical to the current slice.
   - Re-run the targeted test, then `./mvnw verify` when the slice finishes (includes Modulith + ArchUnit fitness functions).

## Bug-Fix Rule
Always reproduce the bug with a failing regression test first, verify it fails identically, fix the root cause, and keep the regression test.

## Anti-Patterns (Never Do)
- Writing tests that mirror implementation details instead of public behavior.
- Mocking domain value objects, `record`s, or everything in sight when simple fakes work.
- Weakening assertions, skipping tests, or adding `@Disabled` to get a green build.
