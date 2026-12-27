# AGENTS.md

## Stack & Version Guardrails
- **Java:** JDK 25 (inspect `<java.version>` in `pom.xml` before using any preview features).
- **Framework:** Spring Boot 4.1.x+ (Spring Framework 7, Spring Security 7, Jakarta EE 11, Hibernate 7, Jackson 3).
- **Build:** Maven wrapper (`./mvnw` on Unix/macOS, `mvnw.cmd` on Windows). Never run global `mvn` when the wrapper exists.
- **Databases:** MySQL and PostgreSQL via JPA (Hibernate 7). All shared code and migrations must work identically on both.
- **Auth:** OpenID Connect (OIDC) + Role-Based Access Control (RBAC).
- **Architecture:** Modular Monolith (Spring Modulith 2.x) + Hexagonal Architecture (Ports & Adapters).
- **Standards:** Clean Code, JSpecify null-safety, constructor injection only.

## Build & Verification Commands
- Fast compile check: `./mvnw -q test-compile`
- Full verification: `./mvnw verify`
- Single test: `./mvnw test -Dtest=ClassName#methodName`
- Dependency tree: `./mvnw dependency:tree -Dincludes=groupId:artifactId`
- Always inspect `pom.xml` before adding dependencies. Spring Boot 4 uses **modular starters**—never upgrade versions blindly or assume transitive starters exist.

## Working Discipline
1. **Think before coding:** State assumptions explicitly. When requirements are ambiguous or have trade-offs, stop and ask before implementing.
2. **Simplicity first (YAGNI):** Before writing new code or abstractions, check whether the task needs to exist and whether JDK 25, Spring Boot 4, or an existing helper already solves it. Write the minimum clean code required—**never** skip validation, security, RBAC, or error handling.
3. **Surgical changes:** Touch only what the task requires. Match repository style, do not refactor unrelated code, and clean up only orphans introduced by your change.
4. **Goal-driven execution:** Convert vague tasks into verifiable success criteria (e.g., failing test → passing test, reproduction → fix, `./mvnw verify` green).
5. **Source-driven accuracy:** Verify Spring Boot 4.1 / Spring Framework 7 / Spring Security 7 / Hibernate 7 APIs against the project's classpath, `pom.xml`, or official docs—never guess from Spring Boot 3 memory.

## Hard Rules (Never Violate)
1. **No Spring Boot 3 / Jackson 2 / Spring Security 6 legacy APIs:**
   - Use Jackson 3 databind (`tools.jackson.databind.json.JsonMapper`). Standard annotations such as `@JsonProperty` and `@JsonIgnore` still use `com.fasterxml.jackson.annotation.*`. Avoid Jackson 2 databind (`com.fasterxml.jackson.databind.*`).
   - Use `org.springframework.test.context.bean.override.mockito.MockitoBean` / `@MockitoSpyBean`, NOT removed `@MockBean` / `@SpyBean`.
   - Use `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest` and `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`.
   - Use Lambda DSL and `PathPatternRequestMatcher`; never `.and()`, `authorizeRequests()`, `AntPathRequestMatcher`, or `MvcRequestMatcher`.
   - Use JSpecify (`org.jspecify.annotations.*`), NOT JSR-305 or `javax.annotation.*` / `javax.inject.*`.
2. **Hexagonal boundary:** The `domain` package must remain pure Java (no Spring, JPA, or Jackson imports).
3. **Module boundary:** Modules communicate only through `api` packages or domain events. Never import another module's `internal.*`.
4. **Dual-DB portability:** No vendor-specific SQL or types (`JSONB`, `ARRAY`, `SERIAL`, `ILIKE`, MySQL backticks) in shared JPA/JPQL code.
5. **No entity leakage:** Never expose JPA entities from controllers or across module boundaries.
6. **Test integrity:** Never skip (`-DskipTests`), weaken, or `@Disabled` failing tests to make a build pass.
7. **Clean Code:** Small cohesive methods, early returns/guard clauses, meaningful names, no swallowed exceptions, no commented-out code, no field injection.
8. **Architectural fitness functions.** Follow [architecture-fitness-functions](.agents/skills/architecture-fitness-functions/SKILL.md) when adding modules or changing boundaries. Add or extend ArchUnit and Spring Modulith tests, verify the affected behavior, and require all mandatory checks to pass in Maven `verify` and CI.

## Task-specific skills

Select the relevant `.agents/skills/<name>/SKILL.md` for the affected behavior. Inspect the target project's dependencies and tooling before applying technology-specific guidance.

- **Java and domain changes** — `java-clean-code`, `domain-driven-design`, `modular-hexagonal`, `spring-boot-4-jdk25`. Use `architecture-decision-records` for decisions with lasting trade-offs.
- **Contracts and delivery** — `api-design`, `security-oidc-rbac`, `spring-modulith-events`, `resilience-patterns`, `java-concurrency`.
- **Persistence** — `jpa-dual-db`, `database-migrations`, `database-performance`.
- **Verification** — `testing-boot4`, `architecture-fitness-functions`, `maven-verify`.
- **Operations** — `docker-patterns`, `kubernetes-springboot`, `deployment-patterns`, `observability`, `production-readiness`.
- **Optional extensions** — `redis-patterns`, `kafka-patterns`, `helm-patterns`, `gitops-patterns`, `terraform-patterns`, `java-performance`, `api-contract-testing`. Use these when the task or existing stack calls for them.

## Workflow Skills (Use On Demand)
- Feature discovery / unclear specs → `spec-and-grill`
- Multi-step feature or refactor → `plan-and-slice`
- Writing production behavior → `tdd-workflow`
- Pre-PR review / verification → `review-and-verify`
- Explicitly requested terse/concise output → `terse-mode`

## Project Context & Docs (When Present)
- Domain vocabulary: `docs/GLOSSARY.md`
- Architecture decisions: `docs/adr/` (see `architecture-decision-records`)
- Optional structural graph (if generated by Graphify): `graphify-out/GRAPH_REPORT.md`

## Project-Specific Overrides
<!-- Customize these lines for your repository -->
- **Root package:** `com.example.app`
- **Migration tool:** Flyway (or Liquibase)
- **OIDC provider & roles claim:** e.g., Keycloak (`realm_access.roles`), Entra ID (`roles`), Okta (`groups`), Auth0 (custom claim)
- **Formatter / linter:** e.g., Spotless / Checkstyle (`./mvnw checkstyle:check` or `./mvnw spotless:check`)
