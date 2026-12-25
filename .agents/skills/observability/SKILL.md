---
name: observability
description: "Use for Micrometer observations, OpenTelemetry tracing, Actuator exposure, structured logs, service indicators, alert design, and diagnosing missing telemetry."
---

# Spring Boot observability

## Instrument an outcome

Start with one user-visible operation and its failure modes. Identify existing meters, tracing bridges, exporters, management paths, and sampling configuration. Reuse Boot instrumentation. Add a custom observation only for a missing business or integration boundary.

- **Metrics.** Count attempts, outcomes, and durations. Use bounded labels such as operation and outcome. Keep IDs, raw URLs, exception messages, and tenant names out of metric dimensions. Decide which buckets support the latency objective before enabling histograms.
- **Tracing.** Use the auto-configured `RestClient.Builder` for HTTP propagation. Check trace continuity across executors, event listeners, and brokers. Link delayed work to its producer where appropriate.
- **Logs.** Emit structured fields for service, revision, operation, outcome, and trace correlation. Redact sensitive values. Keep credentials, tokens, personal data, and request bodies out of default logs.

## Define an actionable signal

For order submission, define the eligible requests and what counts as success. Compute a ratio from summed counts over the same interval. Define the handling of invalid requests, retries, and empty traffic. Choose an agreed objective, time window, and alert owner. Pair a user-impact alert with a diagnostic view of pool saturation and downstream latency.

## Verify

Exercise one success and one controlled failure. Confirm a single measurement per operation, trace linkage, and log redaction. Test exporter unavailability and protect management endpoints with [security rules](../security-oidc-rbac/SKILL.md). Include dashboard and recovery links in the [readiness assessment](../production-readiness/SKILL.md).

[Boot observability](https://docs.spring.io/spring-boot/4.1/reference/actuator/observability.html) · [Trace propagation](https://docs.spring.io/spring-boot/4.1/reference/actuator/tracing.html)
