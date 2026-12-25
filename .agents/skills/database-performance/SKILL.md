---
name: database-performance
description: "Use to diagnose slow Hibernate queries, N+1 fetches, index choices, lock contention, pagination, JDBC batching, or HikariCP saturation across MySQL and PostgreSQL."
---

# Database performance on MySQL and PostgreSQL

## Reproduce and measure

Capture the use case, database and driver versions, representative cardinalities, query shape, parameter types, and pool wait time. Reproduce both common and skewed cases with sanitized fixtures. Separate database execution, connection waits, entity loading, and DTO mapping.

Measure the complete read at two page sizes using the [query growth check](../architecture-fitness-functions/SKILL.md). Clear the persistence context after setup. If statement count rises with every row, inspect lazy traversal before increasing the pool size.

## Compare plans

- Use a representative test database for each engine. Start with `EXPLAIN`. Execution-based analysis actually runs the statement. Use controlled fixtures and read-only queries when measuring.
- **MySQL.** Inspect the chosen key, access type, estimated rows, and extra sorting or temporary work. Check collation and type conversions that change index use.
- **PostgreSQL.** Compare estimated and actual rows, loops, buffer reads, and sort spills. Check statistics and selectivity before assuming a sequential scan is a problem.
- Example — for tenant-scoped orders sorted by creation time and ID, evaluate a composite index matching the tenant predicate and ordering. Compare read benefit with write and storage costs on both engines.

## Fix and prove

Prefer projections, targeted fetch plans, or two-step pagination for collections. Verify actual JDBC batching. Size connection pools across all replicas, rollout surge, jobs, and administrative headroom. Address long transactions before tuning timeouts.

Deliver index changes through [versioned migrations](../database-migrations/SKILL.md). Preserve [portable queries](../jpa-dual-db/SKILL.md). Compare before and after latency, statements, lock waits, and result correctness under the same workload on both engines.

[MySQL EXPLAIN](https://dev.mysql.com/doc/refman/8.4/en/explain.html) · [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
