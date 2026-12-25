---
name: java-performance
description: "Use for Java 25 latency, allocation pressure, GC pauses, CPU saturation, container memory, thread contention, and Java Flight Recorder analysis."
---

# JVM performance and Java Flight Recorder

## Reproduce the symptom

Define the affected operation, percentile, workload, concurrency, data volume, warm-up, revision, and resource limits. Collect throughput, error rate, tail latency, CPU throttling, memory, and downstream waits over the same interval. Keep one reproducible baseline.

## Collect focused evidence

Use a compatible JDK in an authorized diagnostic environment. Identify the intended process before attaching. Check command availability and recording overhead, free disk space, and access controls on the output directory.

```sh
jcmd -l
jcmd <pid> help JFR.start
jcmd <pid> JFR.start name=orders settings=profile duration=60s filename=<private-path>/orders.jfr
jfr summary <private-path>/orders.jfr
```

Replace placeholders and use a unique writable destination. Run the summary after recording completes. Keep recordings and dumps outside the repository and restrict access.

- **High CPU.** Compare execution samples and container throttling. Check work per request and serialization costs.
- **Growing memory.** Compare allocation sites, post-GC live set, and resident memory. Budget heap alongside metaspace, code cache, direct memory, and thread stacks.
- **High latency with low CPU.** Correlate traces with lock waits, pool queues, remote timeouts, and [database plans](../database-performance/SKILL.md).

## Verify the change

Change one factor at a time. Repeat the baseline with comparable warm-up and load. Report before and after values, variance, resource cost, and correctness checks. Revisit [concurrency bounds](../java-concurrency/SKILL.md) before increasing worker counts.

[JDK 25 jcmd](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)
