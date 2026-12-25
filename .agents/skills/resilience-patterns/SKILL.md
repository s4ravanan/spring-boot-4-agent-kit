---
name: resilience-patterns
description: "Use when designing outbound HTTP or messaging adapters, request deadlines, retries, idempotency, bulkheads, circuit breakers, fallbacks, and dependency failure tests."
---

# Resilient outbound calls

## Budget each operation

Start with the caller's deadline and reserve time for local work and error mapping. Include queueing, connection acquisition, connect and read timeouts, backoff, and all attempts. Inspect retries already supplied by clients, gateways, and consumers. Assign one layer ownership of each retry policy.

## Classify failures

| Outcome | Adapter behavior |
| --- | --- |
| Validation or authorization rejected | Return the mapped failure immediately. |
| Rate limit or temporary outage | Honor a valid retry delay within the remaining deadline. Use bounded exponential backoff with jitter for retryable operations. |
| Timeout after sending a write | Treat the outcome as unknown. Reconcile by operation ID or reuse the same supported idempotency key. |
| Saturated dependency | Limit concurrent calls and waiting work per dependency. Fail promptly when capacity runs out. |

For repeated outages, configure a circuit breaker from observed traffic and failure rates. Limit recovery probes. Serve a stale value only when the contract permits it and its age is known. Preserve access checks during fallback.

Keep policies in the outbound adapter. Map infrastructure exceptions to explicit port outcomes. Avoid holding database locks during remote calls or backoff. For a committed write followed by a remote effect, use [durable delivery](../spring-modulith-events/SKILL.md).

## Verify

Use a controllable clock and stub dependency to simulate throttling, timeouts, partial completion, cancellation, and recovery. Assert total attempts, deadline adherence, and a single durable effect. Record latency, retries, saturation, and breaker state with [bounded metric labels](../observability/SKILL.md).
