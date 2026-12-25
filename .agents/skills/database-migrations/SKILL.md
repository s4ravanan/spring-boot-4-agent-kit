---
name: database-migrations
description: "Use when writing or reviewing Flyway migrations, Liquibase changesets, data backfills, constraints, or schema changes during rolling deployments."
---

# Safe schema evolution on MySQL and PostgreSQL

## Plan compatibility

Inspect the configured migration tool, existing version history, engine versions, table sizes, and active application versions. Follow [dual-database conventions](../jpa-dual-db/SKILL.md). Preserve applied migrations and checksums. Add a new version for corrections.

## Expand, migrate, contract

1. **Expand.** Add compatible structures first. For a column rename, introduce the new nullable column while old readers and writers continue using the original. Assess locking and rewrite costs for each engine.
2. **Migrate writes.** Deploy code that maintains both representations in one transaction. Keep the old value authoritative while older writers are active. Decide how new and old code handle partial data.
3. **Backfill.** Process bounded batches in stable key order. Persist progress, make retries safe, and protect concurrent updates with a version or conditional write. Reconcile again after retiring the last old writer.
4. **Switch reads.** Compare counts, nulls, duplicates, and business values. Enable constraints only after data satisfies them. Monitor both versions during the rollback window.
5. **Contract.** Retire old reads and writes before removing obsolete schema in a later release. Document the recovery point and a tested repair or restore path for destructive changes.

## Verify

Run clean installs and upgrades from representative previous schemas on both engines using Testcontainers. Test interrupted backfills, old and new clients, invalid legacy rows, and repeat startup. Verify migration history and final data. Account for partially applied DDL on each engine. Record recovery steps alongside the [release plan](../deployment-patterns/SKILL.md).

[Spring Boot database initialization](https://docs.spring.io/spring-boot/4.1/how-to/data-initialization.html)
