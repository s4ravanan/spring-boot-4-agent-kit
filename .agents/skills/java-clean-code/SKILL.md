---
name: java-clean-code
description: "Use when writing or reviewing Java 25 code, simplifying complex methods, removing duplication, or refactoring while preserving behavior and public contracts."
---

# Java clean code and refactoring

## Establish behavior

- Identify callers, inputs from older versions, return values, exceptions, and side effects. Before moving logic, run the closest test. Add a characterization test where a branch or side effect lacks coverage.
- Name methods for one business action. Split parsing, policy, and I/O at existing boundaries. Replace nested conditions with guard clauses only when the order of validation, authorization, and effects stays correct.
- Apply SOLID to a concrete change. Extract a port for an external dependency, a value object for a repeated invariant, or a policy for rules that evolve independently. Merge duplication only when the underlying business rule is shared. Avoid speculative extension points.

## Review the implementation

- Use constructor injection and final dependencies. Prefer immutable records for data. Defensively copy mutable components at construction and on access when needed. A record containing a mutable list still exposes that list.
- Follow [Spring Boot and JDK conventions](../spring-boot-4-jdk25/SKILL.md) for nullness. Use `Optional` for an explicitly absent result. Avoid unchecked casts, raw collections, and side effects inside stream pipelines.
- Preserve the cause when translating exceptions. Keep domain errors independent of HTTP and persistence. Log once at the handling boundary with safe context.
- Example refactor — extract `Order.cancel(reason)` from a controller, keep authorization and transaction orchestration in the use case, and map the outcome in the web adapter.

## Verify

Run the affected tests before and after the refactor. Compare observable results for valid, invalid, and repeated requests. Run the project's formatter and [boundary checks](../architecture-fitness-functions/SKILL.md) when applicable. Report behavior changes separately from mechanical edits.
