---
name: kafka-patterns
description: "Use for Spring Kafka producers, listeners, topic contracts, partition ordering, outbox delivery, consumer retries, dead-letter processing, and replay."
---

# Kafka integration with Spring Boot

## Define the delivery contract

Identify producer, consumers, topic, consumer groups, partition key, schema version, retention, and ordering requirements. Use a stable aggregate key for per-aggregate ordering. Include event identity for deduplication and an aggregate sequence where stale delivery matters. Keep broker-specific types in adapters.

## Protect business effects

1. For database writes that require a message, persist an outbox record with the business change or verify an equivalent durable [event publication mechanism](../spring-modulith-events/SKILL.md). Mark completion after broker acknowledgment. Handle a crash between acknowledgment and marking completion.
2. In the consumer, validate the payload and call an inbound port. Record processed event identity and the business effect together in one database transaction. Configure offset handling so a failed effect remains recoverable. Kafka transaction guarantees have a limited scope across external databases and HTTP calls.
3. Bound retries for transient errors. Decide whether retries may reorder events. Send unrecoverable messages to a controlled recovery path with sanitized diagnostics. Verify recovery publication succeeds before advancing past a failed record.
4. Define a replay owner and procedure. Preserve the original ID. Monitor partition lag, oldest pending event, retry exhaustion, and dead-letter volume.

## Verify

Run broker integration tests for duplicate delivery, incompatible data, restart after database commit, recovery publishing failure, and replay. Check ordering per key and compatibility with older [event contracts](../api-contract-testing/SKILL.md).

[Spring Kafka transactions and delivery semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) · [Error handling](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)
