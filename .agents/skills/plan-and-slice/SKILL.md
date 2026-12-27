---
name: plan-and-slice
description: Breaks an approved feature or refactor into small, rollback-friendly vertical slices with exact files and verification steps. Use when planning multi-file changes, new modules, migrations, or refactors before editing code.
---

# Plan & Vertical Slicing

## Planning Rules
1. **Vertical slices, not giant horizontal dumps:** Prefer completing one thin end-to-end behavior at a time (e.g., happy path first, then edge/error cases, then secondary rules).
2. **Hexagonal implementation order inside each slice:**
   1. `internal/domain` model, value objects, invariants, domain exceptions
   2. `internal/application/port/in`, `port/out`, and use-case service (plus `api/` contracts if exposed cross-module)
   3. `internal/adapter/out/persistence` (migration + JPA entity + repository + adapter)
   4. `internal/adapter/in/web` (controller + request/response records + validation + RBAC)
   5. Tests at each seam (unit, slice, Testcontainers MySQL & PostgreSQL, Modulith/ArchUnit fitness functions)
3. **Keep every task atomic and verifiable:** For each step, name:
   - Exact files to create or modify (no speculative edits).
   - Concrete verification command (e.g., `./mvnw test -Dtest=OrderDomainTest`).
   - Expected observable outcome.
4. **Isolate risky work:** For large cross-module refactors, suggest creating a dedicated git branch or git worktree before editing so `main` stays clean and rollback is trivial.
5. **Trim scope (YAGNI):** Remove any step that isn't required by the spec. Never invent future-proofing abstractions for hypothetical callers.
6. **Keep planning concise:** Stop planning and start executing once the next slice is unambiguous and approved.
