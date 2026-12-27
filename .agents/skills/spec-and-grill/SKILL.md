---
name: spec-and-grill
description: Clarifies ambiguous requirements through focused questions, updates domain vocabulary and ADRs, and produces a concise specification with test seams before coding. Use when starting a non-trivial feature, architecture change, or underspecified request.
---

# Spec & Grill (Before Writing Code)

## When to Trigger
Use this workflow before implementing any non-trivial feature, module change, security rule change, or database schema change where requirements, edge cases, or module boundaries are unclear. Skip for trivial one-line fixes.

## Step-by-Step Procedure
1. **Check existing context first:** Inspect `docs/GLOSSARY.md` (if present), existing ADRs (`docs/adr/`), relevant module `api/` packages, and `pom.xml` before asking questions. Do not ask things the repo already answers.
2. **Grill ambiguities (concisely):** Ask short, high-signal questions one batch at a time until these branches are resolved:
   - Exact domain terms & invariants (which module owns this aggregate?).
   - Public contract (REST endpoints, `api` named interface / events, error cases).
   - Authorization (which OIDC roles/permissions, and who owns the resource?).
   - Data & migrations (MySQL & PostgreSQL portability, uniqueness/collation, indexing, concurrency/`@Version`).
   - Failure & rollback behavior (idempotency, retries, timeouts, partial failure).
3. **Record durable decisions:**
   - Add or update new domain terms in `docs/GLOSSARY.md` when present.
   - Use [architecture-decision-records](../architecture-decision-records/SKILL.md) when choosing between meaningful architectural alternatives with lasting trade-offs (e.g., sync API call vs domain event, dual-DB migration strategy).
4. **Write a crisp spec (seams before prose):**
   - **Goal & Non-goals** (explicitly list what is out of scope).
   - **Module & Hexagonal placement** (`api/`, `internal/domain`, `application/port/*`, `adapter/*`).
   - **Test seams** (which public domain invariants, inbound ports, REST endpoints, DB migrations, and fitness functions will be tested).
   - **Done criteria** (observable outcomes that pass `./mvnw verify`).
5. **Wait for confirmation** before writing production code on ambiguous or high-impact changes.
