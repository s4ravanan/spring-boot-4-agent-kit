---
name: maven-verify
description: Runs Maven wrapper verification, manages Spring Boot 4 modular starters and BOMs, and diagnoses build, test, or architecture check failures cleanly. Use when editing pom.xml or debugging Maven compile, test, plugin, or packaging errors.
---

# Maven Build & Diagnostics

## Commands
- Use `./mvnw` (Unix/macOS) or `mvnw.cmd` (Windows) consistently.
- Fast compile check: `./mvnw -q test-compile`
- Full verification (unit, slice, Modulith, ArchUnit, checkstyle/spotless if configured): `./mvnw verify`
- Single test class/method: `./mvnw test -Dtest=ClassName#methodName`
- Dependency inspection: `./mvnw dependency:tree -Dincludes=groupId:artifactId`
- Effective POM inspection (when diagnosing BOM/plugin issues): `./mvnw help:effective-pom -Doutput=target/effective-pom.xml`

## Spring Boot 4 POM Rules
- Keep Spring Boot 4.1.x+ as parent (or BOM) and import `spring-modulith-bom` 2.x aligned with your Spring Boot minor version.
- Do not hardcode versions for BOM-managed dependencies.
- Declare explicit modular starters (e.g., `spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-webmvc-test`, `spring-boot-starter-data-jpa-test`).
- Ensure `<java.version>25</java.version>` (or `maven.compiler.release=25`) is configured cleanly without unnecessary preview flags.

## Architectural fitness functions

- Follow [architecture-fitness-functions](../architecture-fitness-functions/SKILL.md) when changing architecture checks or diagnosing violations. Inspect the effective POM and test dependencies for ArchUnit and Spring Modulith.
- Run structural `*Test` classes with Surefire. When using Failsafe for `*IT`, bind both `integration-test` and `verify`. Bind required quality checks by the `verify` phase.
- Run the wrapper's `verify` goal in CI. Check current Surefire and Failsafe reports for the expected suites and both database runs. Treat missing or skipped mandatory checks as verification failures. Preserve nonzero build exits.

## Failure Diagnosis Checklist
When a build fails, check in this order:
1. Missing modular starter in Spring Boot 4 (auto-config or test slice class not on classpath).
2. Stale imports (Jackson 2 `com.fasterxml.jackson.databind.*`, `@MockBean`, old `@WebMvcTest` / `@DataJpaTest` packages, `AntPathRequestMatcher`, `javax.annotation.*`). Jackson 3 databind uses `tools.jackson.databind.*`, and standard Jackson annotations still use `com.fasterxml.jackson.annotation.*`.
3. Spring Modulith `modules.verify()` or ArchUnit boundary violation.
4. Testcontainers Docker availability or MySQL vs PostgreSQL SQL/migration mismatch.
5. Actual root cause at the bottom of the stack trace—never hide failures behind `-DskipTests`, plugin disabling, or `spring-boot-starter-classic`.
