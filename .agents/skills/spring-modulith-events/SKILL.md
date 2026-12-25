---
name: spring-modulith-events
description: "Use for cross-module events, transactional listeners, event publication registry setup, retries, duplicate processing, or event schema evolution in Spring Modulith 2.x."
---

# Reliable Spring Modulith events

## Define the boundary

- Confirm whether the caller needs an immediate decision. Use a synchronous API for that decision. Use events for facts that other modules can process after commit.
- Declare an immutable event in the owning module's exposed `api` package. Include a stable event ID, aggregate ID, occurrence time, and only the context required by consumers. Add a sequence if consumers must detect stale updates.
- Example — Orders publishes `OrderCancelled` inside the use-case transaction. Inventory handles it through `@ApplicationModuleListener` in its inbound event adapter and invokes a local port.

## Make failures recoverable

1. Inspect the aligned Modulith dependencies, async configuration, publication store, serializer, and migrations. For durable delivery, verify registry entries participate in the publisher transaction. Check schema setup on both supported databases.
2. Keep the handler idempotent. Store a unique record of the consumer and event ID in the same transaction as the business change. Handle concurrent delivery and rollbacks. Propagate failures so incomplete deliveries remain recoverable.
3. Define bounded retries, an owner for unresolved entries, a replay procedure, and a retention policy. Monitor the oldest incomplete publication. Verify that old payloads still deserialize before changing record fields or types.
4. For external effects, use a stable downstream idempotency key or a durable outbox. Coordinate external delivery with [Kafka guidance](../kafka-patterns/SKILL.md) where applicable.

## Verify

Exercise publisher rollback, committed delivery, a failed first attempt, restart and replay, duplicate delivery, and out-of-order events. Commit the publisher transaction in the test and assert the consumer's observable result with a bounded wait. Confirm one business effect after replay.

[Spring Modulith events and publication registry](https://docs.spring.io/spring-modulith/reference/2.1/events.html)
