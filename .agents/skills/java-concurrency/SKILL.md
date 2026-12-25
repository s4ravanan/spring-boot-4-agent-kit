---
name: java-concurrency
description: "Use for parallel work, virtual threads, scheduled jobs, asynchronous execution, context propagation, cancellation, or race conditions in Java and Spring Boot."
---

# Concurrency on JDK 25

## Select an execution model

- Check the JDK, compiler release, executor beans, and workload profile. Prefer sequential code until measurements or independent blocking operations justify concurrency.
- Use one virtual thread per blocking task. Spring Boot supports `spring.threads.virtual.enabled=true` for auto-configured execution. Inspect custom executors separately. Bound CPU-heavy work using the available CPU budget.
- Limit concurrency at the scarce resource. For example, use a semaphore for outbound calls with a timed acquisition and release the permit in `finally` only after acquisition. Include queue time in the deadline. Reserve database connections for other requests.

## Protect ownership and cancellation

Keep task inputs immutable. Pass IDs and value snapshots across threads. Load managed entities inside the worker's own transaction. Never share an `EntityManager`. Pass only the required actor and tenant context. Recheck authority for delayed operations.

Use `ScopedValue.where(KEY, context).run(task)` to bind immutable context for a dynamic scope. Arrange explicit propagation across executor submissions. Check `pom.xml` before using any preview API.

Define what happens to sibling tasks on failure. Bound waits and downstream I/O, propagate cancellation, and restore the interrupt flag when translating `InterruptedException`. Close owned executors and leave container-managed executors to Spring.

## Verify under contention

Use barriers or latches with bounded waits to reproduce two callers updating the same version. Test cancellation while waiting, worker failure, permit recovery, and context isolation between tenants. Measure saturation and throughput with [JVM diagnostics](../java-performance/SKILL.md).

[Virtual threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html) · [Scoped values](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html) · [Boot task execution](https://docs.spring.io/spring-boot/4.1/reference/features/task-execution-and-scheduling.html)
