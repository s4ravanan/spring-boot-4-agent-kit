---
name: spring-boot-4-jdk25
description: Guides idiomatic JDK 25 and Spring Boot 4.1+ development including modular starters, Jackson 3, JSpecify null-safety, RestClient, RFC 9457 errors, and observability. Use when writing Spring configuration, DTOs, REST APIs, HTTP clients, or Java classes.
---

# Spring Boot 4.1+ & JDK 25 Standards

## JDK 25 Idioms
- Use `record`s for DTOs, value objects, commands/queries, events, and `@ConfigurationProperties`.
- Use `sealed` interfaces/classes with exhaustive `switch` pattern matching for closed domain states and outcomes.
- Use **flexible constructor bodies** (JEP 513) to validate and normalize arguments before `super()` / `this()`.
- Use **`ScopedValue`** (JEP 506) instead of `ThreadLocal` when propagating immutable request/correlation context (especially with virtual threads).
- Only use finalized JDK 25 features unless `pom.xml` explicitly enables `--enable-preview`.
- Do not use `import module ...;` across layers where explicit imports keep architectural dependencies obvious during review.

## Spring Boot 4 / Framework 7 Rules
- **Modular starters:** Declare explicit starters in `pom.xml` (e.g., `spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, `spring-boot-starter-security-oauth2-resource-server`, `spring-boot-starter-actuator`, `spring-boot-starter-opentelemetry`). Do NOT use `spring-boot-starter-classic` as a shortcut.
- **Jackson 3:** Use `tools.jackson.databind.json.JsonMapper` and configure it through `JsonMapper.builder()`. Standard annotations such as `@JsonProperty` and `@JsonIgnore` use `com.fasterxml.jackson.annotation.*`. ISO-8601 strings for date/time are the default.
- **Null-safety (JSpecify):** Annotate packages with `@NullMarked` (`org.jspecify.annotations.NullMarked`) and explicitly annotate nullable parameters/returns/fields with `@Nullable`. Do not use JSR-305 or `javax.annotation.Nullable`.
- **Dependency injection:** Constructor injection only. Never use field `@Autowired`.
- **Configuration:** Bind properties via immutable `@ConfigurationProperties` records with `@Validated` rather than scattering `@Value`. Use `Optional` bindings cleanly where supported.
- **HTTP clients:** Use `RestClient` (never legacy `RestTemplate`) with explicit connect and read timeouts. When calling dynamic or externally supplied URLs, enforce SSRF protection (`InetAddressFilter` in Spring Boot 4.1+).
- **Servlet container:** Tomcat 11 / Jetty 12.1 (Servlet 6.1). Undertow is removed in Spring Boot 4.

## REST API & Error Handling
- Validate incoming request records with Jakarta Validation 3.1 (`@Valid`, `@NotBlank`, `@Size`, `@Positive`, etc.).
- Return RFC 9457 `ProblemDetail` from a centralized `@RestControllerAdvice`; include stable error codes/types without leaking stack traces or internal SQL/class names.
- Support pagination (`Pageable` / cursor) on collection endpoints—never return unbounded lists.
- Use proper HTTP status codes (`201 Created` + `Location` for creation, `204 No Content` for void deletes, `400`/`404`/`409`/`422` as appropriate).

## Observability
- Use `spring-boot-starter-opentelemetry` / Micrometer for metrics and traces.
- Configure Actuator health readiness/liveness probes cleanly.
- Use structured logging with correlation/trace IDs. Never log passwords, tokens, API keys, or PII.
