---
name: redis-patterns
description: "Use when adding Redis-backed caches, defining key formats and expiration, investigating stale reads or cache stampedes, or reviewing Redis failure behavior."
---

# Redis caching for Spring Boot

## Define correctness before caching

Identify the source of truth, allowed staleness, invalidation owner, and behavior during a Redis outage. Document if Redis also holds sessions, coordination, or rate limits. Each use needs an explicit outage policy.

For a tenant-scoped catalog lookup, use a versioned key such as `catalog:v2:{tenantId}:product:{productId}`. Include all dimensions that change the result, such as currency and locale. Validate access before returning cached data. Avoid personal data and tokens in keys.

## Implement in the adapter

- Inspect the existing Spring Data Redis setup. Configure key and value serializers and per-cache TTLs explicitly. Cache immutable projections. Plan serializer changes for coexistence of old and new releases.
- On a miss, load through the owning port. Protect hot keys from simultaneous reloads and bound fallback load on the database. Choose expiry jitter where many entries could expire together.
- Invalidate after a successful database commit. Consider a delayed read repopulating a stale entry after eviction. Use version checks, a durable invalidation event, or bounded staleness according to the contract.
- Keep durable business uniqueness constraints in the owning store. If coordination uses a lease, define ownership, expiry, and what happens when a paused worker resumes.

## Verify

Test hit, miss, expiration, update rollback, concurrent repopulation, tenant separation, and Redis unavailability. Measure latency, hit ratio, evictions, and database load during fallback. Use [resilience guidance](../resilience-patterns/SKILL.md) to bound waits.

[Spring Data Redis cache configuration](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html)
