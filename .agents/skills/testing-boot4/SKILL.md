---
name: testing-boot4
description: Guides testing in Spring Boot 4.1+ including modular test starters, @MockitoBean, slice tests, Spring Modulith verification, ArchUnit, security RBAC tests, and Testcontainers for both MySQL and PostgreSQL. Use when writing, updating, or debugging tests.
---

# Testing in Spring Boot 4.1+

## Required Spring Boot 4 Imports & Starters
- Web MVC slice:
  - Import: `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`
  - Starter: `org.springframework.boot:spring-boot-starter-webmvc-test`
- Data JPA slice:
  - Import: `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`
  - Starter: `org.springframework.boot:spring-boot-starter-data-jpa-test`
- Bean mocking (Spring Framework 7):
  - Import: `org.springframework.test.context.bean.override.mockito.MockitoBean` / `MockitoSpyBean`
  - Never use removed `@MockBean` / `@SpyBean`.
- Modular monolith verification:
  - Starter: `org.springframework.modulith:spring-modulith-starter-test`
- Note: `@SpringBootTest` does not auto-configure `MockMvc` unless explicitly requested (e.g., `@AutoConfigureMockMvc` from the modular webmvc test module).

## Test Pyramid
1. **Domain & Application unit tests (fast, zero Spring context):**
   - Use Boot-managed JUnit Jupiter (JUnit 6 on Spring Boot 4.1) and AssertJ.
   - Test invariants, boundary values, state transitions, and use-case logic using simple fakes or Mockito mocks for outbound ports.
2. **Architecture tests (mandatory on every build):**
   - Follow [architecture-fitness-functions](../architecture-fitness-functions/SKILL.md) for the required ArchUnit and Spring Modulith checks. Adapt the [JUnit Jupiter examples](../architecture-fitness-functions/references/architecture-tests.md) to the application root.
   - For new modules and boundary changes, verify discovery, exercise the rule against a representative violation, and confirm the tests run in CI.
3. **Web adapter tests (`@WebMvcTest`):**
   - Test request validation, `ProblemDetail` error bodies, Jackson 3 JSON formatting (ISO-8601 dates), and RBAC/OIDC access rules.
4. **Persistence & migration tests (Testcontainers — NOT H2):**
   - Run repository and migration tests against **both MySQL and PostgreSQL** containers using `@ServiceConnection` where applicable so dialect, casing, and migration bugs surface immediately.
   - Verify search, equality, and uniqueness for case and accent variants on both engines where relevant, using production-equivalent collations.
   - Check critical list and detail queries for N+1 regressions using the query growth procedure in `architecture-fitness-functions`.
5. **Security / RBAC test matrix:**
   - Every protected endpoint must test:
     - `401` for unauthenticated bearer API requests or the configured login redirect for unauthenticated browser requests
     - `403` authenticated with wrong role/permission
     - `403`/`404` wrong resource owner (IDOR check, where applicable)
     - `200`/`201`/`204` authorized happy path
   - Test that an authenticated request to an unmatched route receives `403`.

## Cross-boundary regression tests

- For wire changes, follow [API contract testing](../api-contract-testing/SKILL.md) with older requests, clients, and retained events.
- For asynchronous effects, verify [commit, failure, and replay](../spring-modulith-events/SKILL.md). For races, use [bounded concurrency tests](../java-concurrency/SKILL.md).
- For schema changes, exercise [migration upgrades](../database-migrations/SKILL.md) from representative historical data on both engines.

## Test Hygiene
- Descriptive test method names describing behavior and expected outcome.
- Arrange–Act–Assert structure; AssertJ fluent assertions.
- No `Thread.sleep`, no shared mutable state, no test execution order dependencies.
- Never disable or weaken a test to bypass a failure.
