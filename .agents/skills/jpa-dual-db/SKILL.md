---
name: jpa-dual-db
description: Enforces Hibernate 7 / JPA 3.2 best practices that run identically on both MySQL and PostgreSQL, preventing N+1 queries, transaction proxy bugs, and dialect lock-in. Use when writing JPA entities, Spring Data repositories, queries, transactions, or database migrations.
---

# JPA (Hibernate 7) for MySQL & PostgreSQL

## Dual-DB Portability
- Never rely on `spring.jpa.hibernate.ddl-auto=update` or `create-drop`. Manage schema strictly via versioned migrations (Flyway or Liquibase).
- Use lowercase `snake_case` for all table, column, index, and constraint names (MySQL on Linux is case-sensitive).
- Avoid SQL reserved words across both engines (`user`, `order`, `group`, `key`, `role`, `status`, `value`, `check`, `references`).
- **Primary keys:** Prefer application-generated IDs (e.g., UUID v7 generated in the domain layer) stored in a portable column type (`VARCHAR(36)` / `CHAR(36)` or consistent Hibernate mapping verified on both DBs) to avoid `AUTO_INCREMENT` vs `SERIAL`/sequence divergence and keep the domain layer DB-independent.
- **Data types:**
  - Timestamps: UTC `Instant` (avoid local/naive timestamps).
  - Money/precision: `BigDecimal` with explicit `precision` and `scale` (never `double`/`float`).
  - Enums: `@Enumerated(EnumType.STRING)` with explicit column length (never `ORDINAL`).
  - Booleans: standard `boolean` / `Boolean`—verify migration DDL uses portable semantics (`BOOLEAN` maps properly in both PostgreSQL and MySQL 8+/9+).
- **No vendor SQL in shared code:** Avoid `ILIKE`, `ON CONFLICT`, `ON DUPLICATE KEY UPDATE`, `JSONB`, `ARRAY`, `RETURNING`, `LIMIT ... OFFSET` quirks, or MySQL backticks in shared JPQL/native queries.
  - For case-insensitive search, use `LOWER(x) LIKE LOWER(:term)` with an appropriate index strategy (or abstract behind an outbound port if full-text/vendor indexing is needed).
  - If truly vendor-specific SQL is unavoidable, isolate it behind an outbound port with explicit adapter implementations and separate migration locations (`db/migration/mysql` and `db/migration/postgresql`).
- **Text comparisons:** Define whether case and accent differences matter for search, equality, and unique constraints. MySQL's default `utf8mb4_0900_ai_ci` collation ignores those differences. PostgreSQL deterministic collations compare strings for bytewise equality. Enforce the chosen behavior through explicit collations or a normalized comparison key, and test case and accent variants on both engines with production-equivalent settings.
- **Connections:** Keep `spring.jpa.open-in-view=false`. Consider `spring.datasource.connection-fetch=lazy` (Spring Boot 4.1+) when endpoints may return early without querying the database.

Use [database migrations](../database-migrations/SKILL.md) for mixed-version rollouts and [database performance](../database-performance/SKILL.md) for execution plans, indexes, and pool diagnostics.

## Hibernate 7 & Performance Rules
- Keep JPA entities strictly inside `adapter/out/persistence`. Map to/from pure domain objects at the persistence adapter boundary.
- Default all `@ManyToOne` / `@OneToOne` / `@OneToMany` associations to `FetchType.LAZY`. Avoid `FetchType.EAGER`.
- Prefer unidirectional associations or store cross-aggregate/cross-module references by ID only.
- Prevent N+1 queries using `JOIN FETCH`, `@EntityGraph`, or DTO/record projections.
- Place `@Transactional` on **application use-case services** (public methods), never on controllers or private/final methods. Avoid self-invocation inside the same bean (it bypasses the proxy).
- Mark query use cases `@Transactional(readOnly = true)`.
- Do not put Lombok `@Data` or `@EqualsAndHashCode` on `@Entity` classes; implement `equals()`/`hashCode()` safely (business/immutable ID semantics) and exclude lazy collections from `toString()`.
- Add `@Version` for optimistic locking on concurrently modified aggregates.
- Watch pagination with `JOIN FETCH` over collections (Hibernate warns and paginates in memory)—fetch IDs first or use projections.
