---
name: architecture-fitness-functions
description: Create, review, and diagnose architectural fitness functions for Spring Boot modular monoliths using ArchUnit, Spring Modulith, JUnit Jupiter, and Maven verification. Use when adding modules, changing package boundaries, enforcing architectural constraints, checking runtime budgets, or investigating architecture test failures.
---

# Architectural fitness functions

Turn each architectural constraint into a repeatable check with a defined scope, expected result, and failure message. Add or extend coverage whenever a module, adapter, public contract, or dependency boundary changes.

## Start with the application

1. Inspect `AGENTS.md`, `pom.xml`, the application root, existing tests, and CI. Use [modular-hexagonal](../modular-hexagonal/SKILL.md) for the package layout and dependency direction. Reuse existing checks.
2. Identify the protected behavior and a concrete regression the test must catch. For a new module, confirm that both the module model and the ArchUnit import include it.
3. Use [the Java examples](references/architecture-tests.md) for structural tests. Use [testing-boot4](../testing-boot4/SKILL.md) for integration tests. Keep structural checks independent of the Spring context, network, and databases.

## Mandatory structural checks

| Constraint | Check |
| --- | --- |
| Module dependencies | Run `ApplicationModules.of(Application.class).verify()` for cycles, internal access, and declared `allowedDependencies`. Verify the expected modules are discovered. Keep contracts and published event types in the named `api` interface. Check for accidental public contracts in module base packages. |
| Domain purity | Use ArchUnit to restrict domain dependencies to domain types and the JDK. Preserve JSpecify nullness metadata. Check source-only annotations such as Lombok through source inspection or existing lint rules. |
| Dependency direction | Forbid application dependencies on adapters and API dependencies on implementation packages. Keep dependencies between modules within their exposed contracts. |
| Adapter isolation | Check each existing adapter against its siblings, including adapters on the same side. A web controller calls an inbound port. A persistence adapter implements an outbound port. Keep collaborators inside the same adapter legal. |
| Persistence and API boundaries | Confine `@Entity` types to `internal.adapter.out.persistence`. Reject dependencies from web and API types on persistence types. Cover nested DTOs and generic signatures such as `Page<OrderEntity>`. Check serialized responses where declared types hide runtime values. |
| Constructor injection | Reject production field injection using `@Autowired`, `@Inject`, `@Resource`, or `@Value`. Inspect composed annotations in use. |
| Transactions | Check class and method annotations, including composed annotations. Place use-case transactions on public, proxyable application services. Reject transactional controllers and private or final transactional methods. Verify rollback through the injected service when proxy behavior matters. |

## Behavioral and quality checks

- **Authorization.** Exercise the real filter chain and method security. Cover anonymous access, insufficient privileges, wrong tenant or owner, authorized access, and authenticated access to an unmatched route. Use [security-oidc-rbac](../security-oidc-rbac/SKILL.md) for API challenges, browser redirects, and authority mapping.
- **Database portability.** Run the same migration and repository scenarios on MySQL and PostgreSQL with Testcontainers. Compare observable outcomes, including uniqueness, case and accent handling, timestamps, and numeric precision. Follow [jpa-dual-db](../jpa-dual-db/SKILL.md).
- **Query growth.** For critical reads, measure the complete use case including DTO mapping at two representative result sizes. Flush fixtures, clear the persistence context, and control caches before each measurement. With Hibernate statistics enabled, compare the delta of `getPrepareStatementCount()` against the agreed budget for each size. Isolate the session factory from concurrent work because its counters are shared. Include legitimate pagination and batching costs.
- **Maintainability.** Apply configured complexity and maintainability checks during verification. Derive thresholds from the project's agreed requirements and measured baseline. Record the workload, metric, and limit with each budget. When a limit is missing, report measurements and the decision needed before enforcing a new threshold.

## Keep checks effective

- Import production classes from the actual root and retain ArchUnit's failure on empty selections. Assert expected modules and packages explicitly so a missing module cannot hide behind a nonempty global selection. Select the population being protected, then assert the constraint. Selecting only violators can fail a clean project.
- Use descriptive test names and `.because(...)`. Preserve offending types, dependency paths, and expected and observed values. Demonstrate a new rule on a valid case and a representative violation using isolated fixtures or an existing rule test.
- When introducing a new check in a legacy project, document each accepted pre-existing violation with the rule, exact dependency, rationale, owner, tracking issue, and removal date. Keep new violations failing from day one. Remove resolved entries and fail on expired exceptions. Never weaken a running test, regenerate a baseline to absorb failures, or exclude whole packages to pass verification.
- Follow [maven-verify](../maven-verify/SKILL.md). Run the targeted check and full wrapper `verify`. Confirm discovery in the test reports, execution of both database scenarios, and failure propagation to CI. Report unexecuted checks and their cause.

## References

[ArchUnit user guide](https://www.archunit.org/userguide/html/000_Index.html) · [Spring Modulith verification](https://docs.spring.io/spring-modulith/reference/verification.html) · [Hibernate statistics](https://docs.hibernate.org/orm/7.1/javadocs/org/hibernate/stat/Statistics.html)
